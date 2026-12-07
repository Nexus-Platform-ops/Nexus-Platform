# Part 04 — Backend Services (Go)

**Depends on:** 02, 03
**Feeds:** 05, 06, 07

Three binaries plus a worker, one module. This part specifies the runtime behavior that the GraphQL contract (Part 05) exposes. Code is illustrative but written to compile against the named libraries; adapt package names to the repo.

---

## 1. Service responsibilities

| Binary | Owns | Listens | Depends on |
|---|---|---|---|
| `cmd/bff` | Public GraphQL, auth REST, media REST, WebSocket subscriptions | `:8080` (public via Nginx) | social, dating, Redis |
| `cmd/social` | identity, social, market, ledger, ops | `127.0.0.1:8081` | Postgres, Redis, R2, FCM |
| `cmd/dating` | dating domain | `127.0.0.1:8082` | Postgres (`dating` schema), Redis |
| `cmd/worker` | outbox consumers, scan, push, retention, rollups, reconciliation | none | Postgres, Redis, R2, FCM |

**Internal calls** are HTTP/JSON over loopback with `X-Internal-Token` (constant-time compare) plus `X-Request-Id`. mTLS is the Phase-2 upgrade; do not expose these ports beyond `127.0.0.1`.

---

## 2. Bootstrap

```go
// cmd/bff/main.go
package main

import (
    "context"
    "errors"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"

    "nexus/internal/auth"
    "nexus/internal/client"
    "nexus/internal/config"
    "nexus/internal/graph"
    "nexus/internal/platform"
)

func main() {
    cfg := config.MustLoad()
    log := platform.NewLogger(cfg.Env, cfg.LogLevel)
    ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
    defer stop()

    social := client.NewSocial(cfg.SocialURL, cfg.InternalToken)
    dating := client.NewDating(cfg.DatingURL, cfg.InternalToken)
    tokens, err := auth.NewTokenService(cfg.JWTKeyFile, cfg.JWTIssuer, cfg.AccessTTL)
    if err != nil { log.Error("jwt init", "err", err); os.Exit(1) }

    srv := graph.NewServer(graph.Deps{
        Social: social, Dating: dating, Tokens: tokens, Log: log,
        AllowedOrigins: cfg.AllowedOrigins,
    })

    mux := platform.Router(platform.RouterDeps{
        Log: log, Ready: platform.Checker(social, dating),
        Metrics: platform.MetricsHandler(),
    })
    mux.Handle("/graphql", srv)
    mux.Handle("/graphql/ws", srv.WS())
    mux.Handle("/auth/", auth.Handler(social, tokens, cfg))
    mux.Handle("/media/", mediaHandler(cfg))

    httpSrv := &http.Server{
        Addr: cfg.HTTPAddr, Handler: mux,
        ReadHeaderTimeout: 5 * time.Second,
        ReadTimeout: 15 * time.Second,
        WriteTimeout: 30 * time.Second,
        IdleTimeout: 60 * time.Second,
    }
    go func() {
        log.Info("bff listening", "addr", cfg.HTTPAddr)
        if err := httpSrv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            log.Error("listen", "err", err); stop()
        }
    }()
    <-ctx.Done()
    shut, cancel := context.WithTimeout(context.Background(), 20*time.Second)
    defer cancel()
    _ = httpSrv.Shutdown(shut)
}
```

Every service does the same five things at boot: load config → init logger → connect Postgres/Redis → build router → serve with graceful shutdown. No global mutable singletons.

---

## 3. Middleware chain

Order matters:

```go
func Router(d RouterDeps) *chi.Mux {
    r := chi.NewRouter()
    r.Use(middleware.RealIP)                 // Cloudflare real IP
    r.Use(d.RequestID)                       // UUID, echoed in X-Request-Id
    r.Use(d.Recoverer)                       // panic → 500, logged with stack (server-side only)
    r.Use(d.AccessLog)                       // method, path, status, ms, user hash, request id
    r.Use(d.SecurityHeaders)                 // HSTS, nosniff, frame-deny on API
    r.Use(d.BodyLimit(1 << 20))              // 1 MB JSON; media uses presigned upload
    r.Use(d.Timeout(20 * time.Second))
    r.Use(d.Metrics)
    r.Use(d.RateLimit)                       // Redis sliding window, per IP then per user
    return r
}
```

`RateLimit` behavior:

| Scope | Limit | Key |
|---|---|---|
| Auth endpoints | 10/min, 60/h per IP | `rl:auth:<ip_hash>` |
| GraphQL (anonymous) | 60/min per IP | `rl:gql:ip:<hash>` |
| GraphQL (authenticated) | 300/min per user | `rl:gql:user:<id>` |
| Post create | 10/min per user | `rl:post:<id>` |
| Report create | 20/day per user | `rl:report:<id>` |
| Message send | 60/min per user | `rl:msg:<id>` |
| Media presign | 20/hour per user | `rl:media:<id>` |

Sliding window (Redis, atomic Lua):

```go
var slidingWindow = redis.NewScript(`
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
local member = ARGV[4]
redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)
if count >= limit then return 0 end
redis.call('ZADD', key, now, member)
redis.call('PEXPIRE', key, window)
return 1
`)
```

Rate-limit failure policy: **reads fail open** (serve with a warning metric), **money/auth fail closed**.

---

## 4. Authentication

### 4.1 Google ID token verification

```go
// internal/auth/google.go
type GoogleVerifier struct {
    audiences map[string]struct{}
    client    *http.Client
}

func (g *GoogleVerifier) Verify(ctx context.Context, rawIDToken string) (*ExternalIdentity, error) {
    // Validate signature, issuer, expiry, and one of the configured audiences.
    var lastErr error
    for aud := range g.audiences {
        payload, err := idtoken.Validate(ctx, rawIDToken, aud)
        if err == nil {
            return googlePayload(payload)
        }
        lastErr = err
    }
    return nil, fmt.Errorf("google token invalid: %w", lastErr)
}

func googlePayload(p *idtoken.Payload) (*ExternalIdentity, error) {
    sub, _ := p.Claims["sub"].(string)
    if sub == "" { return nil, ErrInvalidToken }
    verified, _ := p.Claims["email_verified"].(bool)
    email, _ := p.Claims["email"].(string)
    return &ExternalIdentity{
        Provider: "google", Subject: sub,
        Email: email, EmailVerified: verified,
        Name: claimString(p.Claims, "name"),
        Picture: claimString(p.Claims, "picture"),
    }, nil
}
```

Rules:

- Accept the **Android client ID**, **iOS client ID**, and **web client ID** in `NEXUS_GOOGLE_CLIENT_IDS`.
- Reject if `sub` empty or `email_verified=false` when an email is present.
- Never trust client-supplied email/name; use token claims.

### 4.2 Apple identity token verification

```go
// internal/auth/apple.go
type AppleVerifier struct {
    audience string
    keys     keyfunc.JWKS
}

func NewAppleVerifier(ctx context.Context, audience string) (*AppleVerifier, error) {
    k, err := keyfunc.NewDefaultCtx(ctx, []string{"https://appleid.apple.com/auth/keys"})
    if err != nil { return nil, err }
    return &AppleVerifier{audience: audience, keys: k}, nil
}

func (a *AppleVerifier) Verify(raw, rawNonce string) (*ExternalIdentity, error) {
    claims := jwt.MapClaims{}
    tok, err := jwt.ParseWithClaims(raw, claims, a.keys.Keyfunc,
        jwt.WithIssuer("https://appleid.apple.com"),
        jwt.WithAudience(a.audience),
        jwt.WithExpirationRequired(),
    )
    if err != nil || !tok.Valid { return nil, ErrInvalidToken }

    // Apple returns the SHA-256 of the raw nonce in the 'nonce' claim.
    want := sha256Hex(rawNonce)
    got, _ := claims["nonce"].(string)
    if rawNonce != "" && !hmac.Equal([]byte(got), []byte(want)) {
        return nil, ErrNonceMismatch
    }
    sub, _ := claims["sub"].(string)
    if sub == "" { return nil, ErrInvalidToken }
    return &ExternalIdentity{Provider: "apple", Subject: sub, EmailVerified: true}, nil
}
```

The client must generate a nonce, pass its SHA-256 to Apple, and send the **raw nonce** to `/auth/apple`.

### 4.3 Sessions

Access token: Ed25519 JWT, 15 minutes.

```go
type AccessClaims struct {
    Sub  string `json:"sub"`   // user id
    Sid  string `json:"sid"`   // session id
    Did  string `json:"did"`   // device id
    Tier string `json:"tier"`  // free|business (hint only; DB is truth)
    jwt.RegisteredClaims
}
```

Refresh token: 32 random bytes, base64url, stored only as `sha256(pepper || token)`.

Rotation and reuse detection:

```go
func (s *SessionService) Refresh(ctx context.Context, raw string) (Tokens, error) {
    h := s.hash(raw)
    var sess Session
    err := s.db.QueryRow(ctx, `
        SELECT id, user_id, device_id, family_id, expires_at, revoked_at
        FROM identity.sessions WHERE refresh_hash = $1`, h).
        Scan(&sess.ID, &sess.UserID, &sess.DeviceID, &sess.FamilyID, &sess.ExpiresAt, &sess.RevokedAt)
    if errors.Is(err, pgx.ErrNoRows) {
        return Tokens{}, ErrInvalidRefresh
    }
    if err != nil { return Tokens{}, err }
    if sess.RevokedAt != nil {
        // Reuse of a rotated token: burn the whole family.
        _, _ = s.db.Exec(ctx,
            `UPDATE identity.sessions SET revoked_at = now()
             WHERE family_id = $1 AND revoked_at IS NULL`, sess.FamilyID)
        return Tokens{}, ErrRefreshReuse
    }
    if time.Now().After(sess.ExpiresAt) { return Tokens{}, ErrExpired }

    // Rotate: revoke old row, insert new row in the same family, one transaction.
    return s.rotate(ctx, sess)
}
```

Revocation:

- Logout / suspension sets `revoked_at` and writes `SETEX revoked:sid:<id> 1 <accessTTL>` in Redis.
- The BFF checks the Redis denylist only when the token is older than 60 s (cache misses are cheap; this bounds worst-case revocation to the token TTL if Redis is down).

### 4.4 Device binding

Client contract:

```json
POST /auth/google
{
  "idToken": "…",
  "device": {
    "key": "base64-32-byte-client-secret",
    "platform": "android",
    "model": "Redmi Note 12",
    "osVersion": "14",
    "appVersion": "1.4.0",
    "attestation": "play-integrity-token"
  },
  "nonce": "…"
}
```

Server:

```go
func (s *DeviceService) Bind(ctx context.Context, userID uuid.UUID, in DeviceInput) (Device, error) {
    keyHash := s.hashDeviceKey(in.Key) // sha256(pepper || key)

    var existing Device
    err := s.db.QueryRow(ctx, `
        SELECT id, user_id, revoked_at FROM identity.devices
        WHERE device_key_hash = $1 AND revoked_at IS NULL`, keyHash).
        Scan(&existing.ID, &existing.UserID, &existing.RevokedAt)
    switch {
    case errors.Is(err, pgx.ErrNoRows):
        return s.insertNew(ctx, userID, keyHash, in)
    case err != nil:
        return Device{}, err
    case existing.UserID == userID:
        _, err = s.db.Exec(ctx,
            `UPDATE identity.devices SET last_seen_at = now(), app_version = $2 WHERE id = $1`,
            existing.ID, in.AppVersion)
        return existing, err
    default:
        return s.requestMigration(ctx, userID, existing, in)
    }
}
```

Migration policy (B1):

1. Count migrations in the last 30 days for the user. If ≥ 1, return `DEVICE_MIGRATION_LIMIT` with a support path.
2. Create `identity.device_migrations` with `cancel_deadline = now() + 24h` and status `pending`.
3. Bind the new device to the user immediately (new session), but keep the old device's sessions alive until the deadline.
4. Push + banner to the old device: "Account moved — cancel".
5. If the old device cancels: revoke the new device and its sessions, mark `cancelled`.
6. After 24 h, a worker marks `confirmed` and revokes the old device's sessions.

Attestation:

- Android: verify the Play Integrity token (`PLAY_RECOGNITION`/`DEVICE_INTEGRITY` verdict) against Google's API. If the config has no Play Integrity credentials, record `attestation='unavailable'` and apply a stricter post rate (5/min instead of 10/min).
- iOS: App Attest in Phase 2; until then record `unattested` and use the same stricter limits.
- Never block sign-in solely on attestation at launch; use it for risk scoring and abuse review.

---

## 5. Onboarding

Flow: OAuth → `users.status='pending'` → choose display name + custom ID → `onboarding_completed_at` set → `status='active'`.

```go
func (s *IdentityService) CompleteOnboarding(ctx context.Context, userID uuid.UUID, in OnboardingInput) (User, error) {
    // Normalize and validate
    id := strings.ToLower(strings.TrimSpace(in.CustomID))
    if !customIDRe.MatchString(id) { return User{}, ErrInvalidCustomID }
    if s.reserved.IsReserved(id) { return User{}, ErrCustomIDReserved }

    tx, err := s.db.Begin(ctx)
    if err != nil { return User{}, err }
    defer tx.Rollback(ctx)

    // Serialize the availability check and the write on the unique index.
    var taken bool
    err = tx.QueryRow(ctx, `SELECT EXISTS(SELECT 1 FROM identity.users WHERE custom_id = $1)`, id).Scan(&taken)
    if err != nil { return User{}, err }
    if taken { return User{}, ErrCustomIDTaken }

    var u User
    err = tx.QueryRow(ctx, `
        UPDATE identity.users
           SET custom_id = $1, display_name = $2, township = $3,
               onboarding_completed_at = now(), status = 'active'
         WHERE id = $4 AND onboarding_completed_at IS NULL
         RETURNING id, custom_id, display_name, township, tier, status`,
        id, strings.TrimSpace(in.DisplayName), in.Township, userID).
        Scan(&u.ID, &u.CustomID, &u.DisplayName, &u.Township, &u.Tier, &u.Status)
    if isUniqueViolation(err) { return User{}, ErrCustomIDTaken }
    if err != nil { return User{}, err }

    if _, err := tx.Exec(ctx,
        `INSERT INTO identity.user_settings (user_id) VALUES ($1) ON CONFLICT DO NOTHING`, userID); err != nil {
        return User{}, err
    }
    return u, tx.Commit(ctx)
}
```

Availability check endpoint is rate-limited to 20/min per IP to prevent enumeration. The UI check is advisory; the unique index is truth.

---

## 6. Feed service

### 6.1 Rank column

Add in migration `020_feed_rank.sql`:

```sql
ALTER TABLE social.posts ADD COLUMN hot_score double precision NOT NULL DEFAULT 0;
CREATE INDEX idx_posts_hot ON social.posts (hot_score DESC, created_at DESC, id DESC)
  WHERE status = 'published' AND deleted_at IS NULL;
```

The worker recomputes hourly:

```sql
UPDATE social.posts p
SET hot_score =
    (1.0 + ln(1 + p.like_count) * 1.2 + ln(1 + p.comment_count) * 1.5)
    / power(extract(epoch FROM (now() - p.created_at)) / 3600.0 + 2.0, 1.35)
WHERE p.status = 'published' AND p.deleted_at IS NULL
  AND p.created_at > now() - interval '14 days';
```

### 6.2 For You query

Township affinity is applied as two composed pages: local candidates first, then global fill, each keyset-paginated by `(hot_score, created_at, id)`.

```sql
SELECT p.id, p.author_id, p.kind, p.body, p.mood, p.township, p.created_at,
       p.like_count, p.comment_count, p.hot_score
FROM social.for_you_posts p
WHERE p.township = $1
  AND (p.hot_score, p.created_at, p.id) < ($2, $3, $4)
  AND NOT EXISTS (
    SELECT 1 FROM social.blocks b
     WHERE b.blocker_id = $5 AND b.blocked_id = p.author_id)
ORDER BY p.hot_score DESC, p.created_at DESC, p.id DESC
LIMIT $6;
```

If the local page is empty and the cursor is at the start, run the same query without the township predicate. Blocks are always filtered in both directions (`blocker = me OR blocked = me`).

**INV-04 enforcement:** the query reads `social.for_you_posts` (a view with `kind <> 'biz'`). Even a coding mistake upstream cannot leak a business post into For You.

### 6.3 Nearby query

See Part 03 §12.2. The service returns:

- up to 3 boosted business posts (`boosted: true`),
- then chronological posts from `social.nearby_posts` filtered by township,
- cursor is `(created_at, id)` only for the chronological segment; the boosted segment is not paginated.

If the viewer has no township set, return `NEARBY_TOWNSHIP_REQUIRED` and prompt onboarding/settings. Never guess a township from IP.

### 6.4 Post creation

```go
func (s *PostService) Create(ctx context.Context, in CreatePostInput) (Post, error) {
    if in.Kind == KindBusiness { return Post{}, ErrUseBusinessEndpoint }
    if len([]rune(in.Body)) == 0 || len([]rune(in.Body)) > 500 {
        return Post{}, ErrInvalidBody
    }
    // Media must be owned by the author and ready.
    if err := s.media.AssertReadyOwned(ctx, in.AuthorID, in.MediaIDs); err != nil {
        return Post{}, err
    }
    post := Post{ID: uuid.Must(uuid.NewV7()), AuthorID: in.AuthorID, ...}
    tx, _ := s.db.Begin(ctx)
    defer tx.Rollback(ctx)
    if _, err := tx.Exec(ctx, `
        INSERT INTO social.posts (id, author_id, kind, body, mood, township)
        VALUES ($1,$2,$3,$4,$5,$6)`,
        post.ID, post.AuthorID, in.Kind, in.Body, in.Mood, in.Township); err != nil {
        return Post{}, err
    }
    for i, mediaID := range in.MediaIDs {
        if _, err := tx.Exec(ctx,
            `INSERT INTO social.post_media (post_id, media_id, position) VALUES ($1,$2,$3)`,
            post.ID, mediaID, i); err != nil { return Post{}, err }
    }
    if err := s.outbox.Publish(ctx, tx, "post.created", post); err != nil { return Post{}, err }
    return post, tx.Commit(ctx)
}
```

Township is taken from the **user's profile** server-side, not from the request, unless the user explicitly changes it in Settings (which updates the profile first).

---

## 7. Business posts and points

### 7.1 Pricing

```go
// internal/pricing/points.go
func CostForReachTenths(reachTenths int) int64 {
    if reachTenths <= 0 || reachTenths > 50 {
        return 0 // invalid; caller rejects
    }
    return int64(reachTenths) // 1 tenth-km = 1 point
}

func ValidateReach(tenths int) error {
    switch tenths {
    case 4, 8, 15: return nil
    default: return ErrInvalidReach
    }
}
```

The server never accepts a client-supplied cost. It accepts `reachTenthsKm`, validates it against the business's configured value, and computes cost itself.

### 7.2 Create business post (transaction)

```go
func (s *BusinessService) CreatePost(ctx context.Context, in CreateBusinessPostInput, idem string) (Post, int64, error) {
    cost := pricing.CostForReachTenths(in.ReachTenthsKm)
    if cost == 0 { return Post{}, 0, apperr.Invalid("INVALID_REACH", "invalid reach") }

    tx, err := s.db.Begin(ctx)
    if err != nil { return Post{}, 0, err }
    defer tx.Rollback(ctx)

    // Idempotent replay: unique key on journal_entries.
    var existingID uuid.UUID
    err = tx.QueryRow(ctx, `
        SELECT id FROM ledger.journal_entries WHERE idempotency_key = $1`, idem).Scan(&existingID)
    if err == nil {
        // Already applied: return the existing post and current balance.
        return s.postByEntry(ctx, tx, existingID)
    }
    if !errors.Is(err, pgx.ErrNoRows) { return Post{}, 0, err }

    var biz struct {
        ID     uuid.UUID
        Owner  uuid.UUID
        Status string
        Reach  int
    }
    err = tx.QueryRow(ctx, `
        SELECT id, owner_id, status, reach_tenths_km
          FROM market.businesses WHERE owner_id = $1 FOR SHARE`, in.ActorID).
        Scan(&biz.ID, &biz.Owner, &biz.Status, &biz.Reach)
    if err != nil { return Post{}, 0, apperr.NotFound("BUSINESS_NOT_FOUND", "business not found") }
    if biz.Status != "active" { return Post{}, 0, apperr.Forbidden("BUSINESS_INACTIVE", "business is not active") }
    if biz.Reach != in.ReachTenthsKm {
        return Post{}, 0, apperr.Invalid("REACH_MISMATCH", "reach does not match business settings")
    }

    var walletID uuid.UUID
    var balance int64
    err = tx.QueryRow(ctx, `
        SELECT a.id, b.balance
          FROM ledger.accounts a
          JOIN ledger.balances b ON b.account_id = a.id
         WHERE a.owner_type = 'business' AND a.owner_id = $1
           AND a.code = 'points:wallet'
         FOR UPDATE OF b`, biz.ID).Scan(&walletID, &balance)
    if err != nil { return Post{}, 0, apperr.Internal("WALLET_MISSING", "wallet missing") }
    if balance < cost {
        return Post{}, 0, apperr.Conflict("POINTS_INSUFFICIENT", "not enough points")
    }

    var revenueID uuid.UUID
    if err := tx.QueryRow(ctx, `
        SELECT id FROM ledger.accounts
         WHERE owner_type='platform' AND code='points:revenue'`).Scan(&revenueID); err != nil {
        return Post{}, 0, err
    }

    entryID := uuid.Must(uuid.NewV7())
    if _, err := tx.Exec(ctx, `
        INSERT INTO ledger.journal_entries
          (id, kind, idempotency_key, ref_type, ref_id, memo, created_by)
        VALUES ($1,'business_post',$2,'post',$3,'business post',$4)`,
        entryID, idem, in.PostID, in.ActorID); err != nil { return Post{}, 0, err }

    if _, err := tx.Exec(ctx, `
        INSERT INTO ledger.postings (id, entry_id, account_id, amount) VALUES
          ($1,$2,$3,$4), ($5,$2,$6,$7)`,
        uuid.Must(uuid.NewV7()), entryID, walletID, -cost,
        uuid.Must(uuid.NewV7()), revenueID, cost); err != nil { return Post{}, 0, err }

    if _, err := tx.Exec(ctx,
        `UPDATE ledger.balances SET balance = balance - $1 WHERE account_id = $2`,
        cost, walletID); err != nil { return Post{}, 0, err }

    if _, err := tx.Exec(ctx, `
        INSERT INTO social.posts
          (id, author_id, kind, body, mood, township, business_id, reach_tenths_km, points_cost)
        VALUES ($1,$2,'biz',$3,NULL,$4,$5,$6,$7)`,
        in.PostID, in.ActorID, in.Body, in.Township, biz.ID, in.ReachTenthsKm, cost); err != nil {
        return Post{}, 0, err
    }
    if err := s.outbox.Publish(ctx, tx, "business_post.created", map[string]any{
        "postId": in.PostID, "businessId": biz.ID, "cost": cost,
    }); err != nil { return Post{}, 0, err }

    if err := tx.Commit(ctx); err != nil { return Post{}, 0, err }
    return s.postByID(ctx, in.PostID), balance - cost, nil
}
```

Why this shape:

- `FOR UPDATE OF b` serializes concurrent spends from the same wallet; different wallets do not block each other.
- The unique `idempotency_key` makes retries safe; the retry path returns the same post.
- The deferred trigger rejects an unbalanced entry even if a future refactor breaks the two-posting invariant.
- The DB guard `social.guard_business_post` re-checks ownership, status, and reach.

### 7.3 Boost

Same transaction pattern with `kind='boost'`, amount 50 (from `ops.remote_config` at read time), then:

```sql
UPDATE market.boosts SET status='active', starts_at=now(), ends_at=now()+interval '24 hours'
WHERE id=$1;
UPDATE social.posts SET boost_until = now() + interval '24 hours' WHERE id=$2;
```

Only one active boost per post (partial unique index). A boost on a post that is not the business's own fails.

### 7.4 Top-up (manual, dashboard)

The dashboard calls an admin operation; the backend writes:

1. `market.points_orders` → `paid` → `fulfilled` with `payment_ref`.
2. Ledger entry `points_purchase`: wallet `+points`, platform `points:revenue` `-points` (conservation).
3. Audit log with receipt reference.

No client-facing mutation can create points.

---

## 8. Chat

### 8.1 Start a conversation

```go
func (s *ChatService) Open(ctx context.Context, me, other uuid.UUID) (Chat, error) {
    if me == other { return Chat{}, apperr.Invalid("CHAT_SELF", "cannot chat with yourself") }
    if blocked, err := s.blocks.Either(ctx, me, other); err != nil {
        return Chat{}, err
    } else if blocked {
        return Chat{}, apperr.Forbidden("BLOCKED", "cannot start this chat")
    }
    // Reuse an existing DM between the pair.
    var chat Chat
    err := s.db.QueryRow(ctx, `
        SELECT c.id FROM social.chats c
        JOIN social.chat_members m1 ON m1.chat_id = c.id AND m1.user_id = $1
        JOIN social.chat_members m2 ON m2.chat_id = c.id AND m2.user_id = $2
        WHERE c.kind = 'dm'
        LIMIT 1`, me, other).Scan(&chat.ID)
    if err == nil { return chat, nil }
    if !errors.Is(err, pgx.ErrNoRows) { return Chat{}, err }

    tx, _ := s.db.Begin(ctx)
    defer tx.Rollback(ctx)
    chat.ID = uuid.Must(uuid.NewV7())
    if _, err := tx.Exec(ctx, `INSERT INTO social.chats (id) VALUES ($1)`, chat.ID); err != nil { return Chat{}, err }
    if _, err := tx.Exec(ctx,
        `INSERT INTO social.chat_members (chat_id, user_id) VALUES ($1,$2),($1,$3)`,
        chat.ID, me, other); err != nil { return Chat{}, err }
    return chat, tx.Commit(ctx)
}
```

### 8.2 Send message (idempotent)

```go
func (s *ChatService) Send(ctx context.Context, in SendMessageInput) (Message, error) {
    if !s.member(ctx, in.ChatID, in.SenderID) {
        return Message{}, apperr.Forbidden("NOT_MEMBER", "not a chat member")
    }
    msg := Message{ID: uuid.Must(uuid.NewV7()), ChatID: in.ChatID,
        SenderID: in.SenderID, ClientMsgID: in.ClientMsgID, Body: in.Body}

    tx, _ := s.db.Begin(ctx)
    defer tx.Rollback(ctx)
    _, err := tx.Exec(ctx, `
        INSERT INTO social.messages (id, chat_id, sender_id, client_msg_id, body)
        VALUES ($1,$2,$3,$4,$5)
        ON CONFLICT (chat_id, client_msg_id) DO NOTHING`,
        msg.ID, msg.ChatID, msg.SenderID, msg.ClientMsgID, msg.Body)
    if err != nil { return Message{}, err }

    // If it conflicted, return the existing row (client retry).
    if err := tx.QueryRow(ctx, `
        SELECT id, body, created_at FROM social.messages
         WHERE chat_id=$1 AND client_msg_id=$2`,
        msg.ChatID, msg.ClientMsgID).Scan(&msg.ID, &msg.Body, &msg.CreatedAt); err != nil {
        return Message{}, err
    }
    if _, err := tx.Exec(ctx,
        `UPDATE social.chats SET last_message_at = now() WHERE id=$1`, msg.ChatID); err != nil {
        return Message{}, err
    }
    if err := s.outbox.Publish(ctx, tx, "message.created", msg); err != nil { return Message{}, err }
    return msg, tx.Commit(ctx)
}
```

### 8.3 Realtime

- BFF subscribes to Redis channels `chat:<chatId>`; the social service publishes after commit via the outbox consumer (not inline), so a rollback cannot emit a ghost message.
- Presence: `SET presence:<userId> 1 EX 45` on WS connect/heartbeat; push only when absent.
- Reconnect: client calls `messages(chatId, after: lastSeenCursor)`; server returns ordered page. Client dedupes by `id` and `clientMsgId`.

---

## 9. Media pipeline

### 9.1 Presign

```go
func (s *MediaService) Presign(ctx context.Context, userID uuid.UUID, in PresignInput) (PresignResult, error) {
    if !allowedMIME[in.ContentType] { return PresignResult{}, apperr.Invalid("MIME", "unsupported type") }
    if in.Bytes <= 0 || in.Bytes > 10<<20 { return PresignResult{}, apperr.Invalid("SIZE", "max 10 MB") }

    id := uuid.Must(uuid.NewV7())
    key := fmt.Sprintf("u/%s/%s/%s", userID, id, extFor(in.ContentType))
    put, err := s.s3.PresignPutObject(ctx, &s3.PutObjectInput{
        Bucket: aws.String(s.bucket), Key: aws.String(key),
        ContentType: aws.String(in.ContentType), ContentLength: aws.Int64(in.Bytes),
    }, 10*time.Minute)
    if err != nil { return PresignResult{}, err }

    if _, err := s.db.Exec(ctx, `
        INSERT INTO social.media_assets (id, owner_id, r2_key, mime, bytes, sha256, status)
        VALUES ($1,$2,$3,$4,$5,$6,'pending')`,
        id, userID, key, in.ContentType, in.Bytes, in.SHA256); err != nil {
        return PresignResult{}, err
    }
    return PresignResult{MediaID: id, UploadURL: put.URL, Headers: put.SignedHeader}, nil
}
```

### 9.2 Complete

Client calls `POST /media/complete {mediaId}` after upload. Server:

1. `HEAD` the object; verify size ≤ declared and content-type matches.
2. Set status `scanning`, publish `media.scan`.
3. Return `{status:"scanning"}`; the client polls or receives `mediaReady` subscription.

### 9.3 Scan and strip metadata

Worker downloads, computes SHA-256, checks the vendor hash list, runs the classifier, re-encodes:

```go
func processImage(ctx context.Context, src io.Reader, mime string) ([]byte, error) {
    img, _, err := image.Decode(src)
    if err != nil { return nil, err }
    // Re-encoding drops EXIF (including GPS) by construction.
    var buf bytes.Buffer
    switch mime {
    case "image/jpeg":
        err = jpeg.Encode(&buf, img, &jpeg.Options{Quality: 82})
    case "image/png":
        err = png.Encode(&buf, img)
    default:
        return nil, ErrUnsupported
    }
    return buf.Bytes(), err
}
```

- On match/quarantine: status `quarantined`, post `status='quarantined'`, report auto-created with priority 1, owner notified.
- On clean: upload derivative to `derivatives/<key>`, set `ready`, store dimensions.
- Serving: API returns the CDN URL for the derivative; originals are never public.

**Hard rule:** uploaded bytes are never served from the API domain. Only the CDN base with signed or public-read derivative keys is returned.

---

## 10. Growth

- `createGroup`: name, privacy, township (from profile), owner membership inserted in the same tx, `member_count` maintained by trigger.
- `createEvent`: title, starts_at (future, ≤ 1 year), township; optional group membership required if group-scoped.
- `toggleEventInterest`: `INSERT ... ON CONFLICT DO NOTHING` / `DELETE`; returns new state. Rate limit 60/hour.
- `referralCode`: generated lazily on first share (`lower(base32(6))`), unique, owner-only.
- `redeemReferral`: called once after onboarding with a code; rejects self, existing invited user, and codes older than 90 days; status `qualified` when the invited user completes onboarding, `rewarded` after the anti-fraud window (7 days). Rewards at launch are non-monetary (badge/points promo disabled) to avoid abuse; see Part 11.

---

## 11. Dating

### 11.1 Enable (18+ gate)

```go
func (s *DatingService) Enable(ctx context.Context, userID uuid.UUID, in EnableDatingInput) error {
    if !in.AgeConfirmed {
        return apperr.Invalid("AGE_REQUIRED", "dating is 18+ only")
    }
    _, err := s.db.Exec(ctx, `
        INSERT INTO dating.profiles (user_id, enabled, age_confirmed_at, age_method, gender, seeking, township)
        VALUES ($1, true, now(), 'self_declared', $2, $3, $4)
        ON CONFLICT (user_id) DO UPDATE
          SET enabled = true, age_confirmed_at = now(), age_method = 'self_declared',
              gender = EXCLUDED.gender, seeking = EXCLUDED.seeking, township = EXCLUDED.township`,
        userID, in.Gender, in.Seeking, in.Township)
    return err
}
```

The DB check `ck_dating_age` makes it impossible to enable without a timestamp, even through a future code path.

### 11.2 Likes and matches

```go
func (s *DatingService) Like(ctx context.Context, from, to uuid.UUID) (LikeResult, error) {
    if from == to { return LikeResult{}, apperr.Invalid("SELF", "invalid target") }
    tx, _ := s.db.Begin(ctx)
    defer tx.Rollback(ctx)
    if _, err := tx.Exec(ctx,
        `INSERT INTO dating.likes (from_user_id, to_user_id) VALUES ($1,$2)
         ON CONFLICT DO NOTHING`, from, to); err != nil { return LikeResult{}, err }

    var reciprocal bool
    if err := tx.QueryRow(ctx,
        `SELECT EXISTS(SELECT 1 FROM dating.likes WHERE from_user_id=$2 AND to_user_id=$1)`,
        from, to).Scan(&reciprocal); err != nil { return LikeResult{}, err }
    if !reciprocal { return LikeResult{Matched: false}, tx.Commit(ctx) }

    a, b := orderPair(from, to)
    var matchID uuid.UUID
    err := tx.QueryRow(ctx, `
        INSERT INTO dating.matches (id, user_a, user_b) VALUES ($1,$2,$3)
        ON CONFLICT (user_a, user_b) DO UPDATE SET state = 'active'
        RETURNING id`, uuid.Must(uuid.NewV7()), a, b).Scan(&matchID)
    if err != nil { return LikeResult{}, err }
    if _, err := tx.Exec(ctx,
        `INSERT INTO dating.threads (match_id) VALUES ($1) ON CONFLICT DO NOTHING`, matchID); err != nil {
        return LikeResult{}, err
    }
    if err := s.outbox.Publish(ctx, tx, "dating.matched", map[string]any{
        "matchId": matchID, "users": []uuid.UUID{a, b},
    }); err != nil { return LikeResult{}, err }
    return LikeResult{Matched: true, MatchID: &matchID}, tx.Commit(ctx)
}
```

### 11.3 Openers and dormancy

- Config: `dating.openers_before_reply` (default 3), `dating.dormancy_days` (default 7).
- On each message, if the sender has not received a reply yet, increment `threads.opener_count`; reject the message when it reaches the limit with `OPENERS_EXHAUSTED`.
- A reply resets the opener allowance (sender changes).
- Hourly job:

```sql
UPDATE dating.threads t
SET dormant_at = now()
FROM dating.matches m
WHERE m.id = t.match_id AND m.state = 'active' AND t.dormant_at IS NULL
  AND coalesce(t.last_message_at, t.created_at) < now() - ($1 || ' days')::interval;
```

Dormant threads are read-only until either user reopens (one reopen per thread, audit logged). This is a product rule; implement it server-side, not in the client.

---

## 12. Moderation and ops

### 12.1 Report intake

```go
func (s *OpsService) Report(ctx context.Context, in ReportInput) (Report, error) {
    if in.Category == "minor" { in.Priority = 1 }
    r := Report{ID: uuid.Must(uuid.NewV7()), ...}
    _, err := s.db.Exec(ctx, `
        INSERT INTO ops.reports (id, reporter_id, surface, target_id, category, priority, details)
        VALUES ($1,$2,$3,$4,$5,$6,$7)`,
        r.ID, r.ReporterID, r.Surface, r.TargetID, r.Category, r.Priority, r.Details)
    if err != nil { return Report{}, err }
    _ = s.outbox.Publish(ctx, s.db, "report.created", r)
    return r, nil
}
```

Auto-actions for `minor`, `nudity` on business, and repeat-offender reports:

- Set target `status='quarantined'` immediately (content hidden).
- Create the queue item at priority 1.
- Page the on-call channel (Part 10).

### 12.2 Audit helper

Every staff mutation goes through one function:

```go
func (s *OpsService) Record(ctx context.Context, tx pgx.Tx, e AuditEntry) error {
    if e.ActorType == "staff" && e.Reason == "" {
        return errors.New("staff audit requires a reason")
    }
    _, err := tx.Exec(ctx, `
        INSERT INTO ops.audit_log
          (id, actor_type, actor_id, action, target_type, target_id,
           before, after, reason, request_id, ip_hash)
        VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11)`,
        uuid.Must(uuid.NewV7()), e.ActorType, e.ActorID, e.Action, e.TargetType,
        e.TargetID, e.Before, e.After, e.Reason, e.RequestID, e.IPHash)
    return err
}
```

No direct `UPDATE identity.users SET status=...` from the dashboard code path. Use `ops.suspend_user`, `ops.unsuspend_user`, or a service function that writes the audit row in the same transaction.

### 12.3 Remote config

Loaded at startup and refreshed every 30 s via a Redis-cached read of `ops.remote_config`. Values are typed accessors (`int`, `bool`, `duration`), never raw maps at call sites. Invalid config fails the refresh and keeps the last known good value.

---

## 13. Outbox and worker

### 13.1 Publish

```go
func (p *Outbox) Publish(ctx context.Context, tx pgx.Tx, topic string, payload any) error {
    b, err := json.Marshal(payload)
    if err != nil { return err }
    _, err = tx.Exec(ctx, `
        INSERT INTO ops.outbox (id, topic, payload) VALUES ($1,$2,$3)`,
        uuid.Must(uuid.NewV7()), topic, b)
    return err
}
```

### 13.2 Consume

```sql
-- claim a batch
WITH claimed AS (
  SELECT id FROM ops.outbox
   WHERE processed_at IS NULL AND attempts < 10
   ORDER BY created_at
   FOR UPDATE SKIP LOCKED
   LIMIT 50
)
UPDATE ops.outbox o SET attempts = o.attempts + 1
FROM claimed c WHERE o.id = c.id
RETURNING o.id, o.topic, o.payload, o.attempts;
```

After successful handling: `processed_at = now()`. On error: `last_error` set; backoff is exponential by `attempts`; at 10 attempts the row is parked and an alert fires.

### 13.3 Jobs

| Topic | Consumer action |
|---|---|
| `post.created` | Invalidate feed cache; notify followers (batched) |
| `business_post.created` | Same + dashboard metric |
| `message.created` | Publish to Redis channel; push if recipient absent |
| `report.created` | Auto-triage; page on P1 |
| `media.scan` | Download, hash-match, classify, re-encode, set status |
| `dating.matched` | Push both users; create thread |
| `user.suspended` | Revoke sessions; remove from feeds |
| `points.purchased` | Receipt notification; dashboard refresh |

Scheduled jobs (cron in worker):

| Job | Interval | Guard |
|---|---|---|
| `outbox.publish` | 1 s | single instance via Redis lock |
| `feed.recompute` | 10 min | advisory lock |
| `dating.dormancy` | 1 h | idempotent UPDATE |
| `retention` | 1 h | dry-run mode in staging |
| `ledger.reconcile` | daily 03:00 | alert on any mismatch |
| `backup.verify` | daily 04:00 | checks latest backup metadata |
| `referrals.qualify` | 1 h | 7-day anti-fraud window |
| `device_migrations.resolve` | 5 min | expire pending after deadline |

Distributed lock:

```go
func (w *Worker) WithLock(ctx context.Context, name string, ttl time.Duration, fn func(context.Context) error) error {
    ok, err := w.redis.SetNX(ctx, "lock:"+name, w.id, ttl).Result()
    if err != nil || !ok { return err }
    defer w.redis.Del(ctx, "lock:"+name)
    return fn(ctx)
}
```

---

## 14. Notifications

- FCM HTTP v1 with a service account; APNs over HTTP/2 (Phase 2 for iOS).
- Device tokens live on `identity.devices.push_token`; invalid tokens are nulled on `UNREGISTERED`.
- Payloads carry **no message content** by default (privacy on lock screens): `{"type":"chat","chatId":"…","title":"New message"}`. The client fetches content after auth.
- Deduplicate by `(user, type, ref_id)` within 5 minutes using Redis `SETNX`.
- Respect `user_settings.notif_*` and quiet hours (22:00–07:00 Asia/Yangon) for non-safety notifications.

---

## 15. Error model

```go
// internal/platform/apperr
type Error struct {
    Code       string
    Message    string
    HTTPStatus int
    Retryable  bool
}

func (e *Error) Error() string { return e.Code + ": " + e.Message }
```

GraphQL mapping (Part 05 §7):

```json
{
  "errors": [{
    "message": "Not enough points",
    "path": ["createBusinessPost"],
    "extensions": { "code": "POINTS_INSUFFICIENT", "retryable": false }
  }]
}
```

Rules:

- Client-visible messages are short, translated on the client by `code`.
- Never include SQL, table names, internal hostnames, or stack traces.
- Log the full error server-side with `request_id`; return only the ID.

Stable codes (excerpt):

| Code | HTTP | Meaning |
|---|---|---|
| `UNAUTHENTICATED` | 401 | Missing/invalid access token |
| `FORBIDDEN` | 403 | Authenticated but not allowed |
| `NOT_FOUND` | 404 | Resource absent or hidden |
| `VALIDATION` | 400 | Input invalid |
| `RATE_LIMITED` | 429 | Slow down |
| `POINTS_INSUFFICIENT` | 409 | Wallet below cost |
| `BUSINESS_INACTIVE` | 403 | Business not active |
| `REACH_MISMATCH` | 400 | Client reach ≠ business reach |
| `OPENERS_EXHAUSTED` | 409 | Dating opener limit reached |
| `DEVICE_MIGRATION_LIMIT` | 409 | 1 migration / 30 days |
| `AGE_REQUIRED` | 403 | Dating without 18+ confirmation |
| `IDEMPOTENCY_CONFLICT` | 409 | Same key, different request body |

---

## 16. Observability

### 16.1 Logs

JSON to stdout, collected by journald:

```json
{"ts":"2026-12-05T04:12:31.512Z","level":"info","svc":"social","msg":"post created",
 "request_id":"01J…","user":"u_9f2c","route":"CreatePost","dur_ms":18,"post":"p_1a…"}
```

- `user` is a short hash, never an ID in plaintext alongside content.
- No tokens, bodies, emails, or coordinates (there are none).
- Errors log `err` and `stack` server-side only.

### 16.2 Metrics (Prometheus)

| Metric | Type | Labels |
|---|---|---|
| `http_requests_total` | counter | svc, route, status |
| `http_request_duration_seconds` | histogram | svc, route |
| `graphql_operations_total` | counter | operation, status |
| `db_pool_in_use` | gauge | svc |
| `outbox_pending` | gauge | topic |
| `outbox_oldest_age_seconds` | gauge | — |
| `ledger_reconcile_mismatches` | gauge | — |
| `media_scan_failures_total` | counter | reason |
| `push_sent_total` | counter | provider, status |
| `ws_connections` | gauge | — |

### 16.3 Tracing

OpenTelemetry with W3C `traceparent`; sample 5% in production, 100% in staging. Spans: HTTP → service → SQL (`db.statement` redacted to operation name) → Redis → S3.

---

## 17. Testing strategy (backend)

| Level | Scope | Tooling | Gate |
|---|---|---|---|
| Unit | pricing, validation, token parsing, ranking math | `go test` | Every PR |
| Integration | real Postgres + Redis, handlers | `-tags=integration` | Every PR |
| Race | full suite | `go test -race` | CI |
| Schema invariants | Part 03 §17 | SQL tests | Every migration |
| Contract | GraphQL schema compatibility | gqlgen + test | Every PR |
| Load | feed/auth/post | k6 | G7 |
| Security | authz matrix, injection, upload | manual + scanner | G7 |

AuthZ matrix test (excerpt):

```go
func TestBusinessPostRequiresActiveBusiness(t *testing.T) {
    for _, tc := range []struct{ name string; bizStatus string; want string }{
        {"active", "active", ""},
        {"draft", "draft", "BUSINESS_INACTIVE"},
        {"suspended", "suspended", "BUSINESS_INACTIVE"},
    } {
        t.Run(tc.name, func(t *testing.T) {
            // seed business with tc.bizStatus, call CreateBusinessPost, assert code
        })
    }
}
```

---

## 18. Backend security checklist

- [ ] All SQL uses parameters; no string concatenation for values.
- [ ] Every mutation re-derives the actor from the token, never from input.
- [ ] Business ownership checked in the service **and** the DB trigger.
- [ ] Money paths use idempotency + row locks + deferred balance trigger.
- [ ] Upload URLs are content-type and size constrained; completion re-verifies.
- [ ] Internal endpoints require the internal token and bind to loopback.
- [ ] JWT verification pins issuer and audience; keys are rotatable by `kid`.
- [ ] Refresh reuse burns the family.
- [ ] Rate limits cover auth, posting, reporting, messaging, presign.
- [ ] Error messages never leak internals.
- [ ] Logs contain no secrets or content bodies.
- [ ] `govulncheck` clean at release.

---

**Next:** [05-API-CONTRACT.md](05-API-CONTRACT.md)
