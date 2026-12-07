# Part 05 — API Contract: GraphQL, REST, Realtime

**Depends on:** 03, 04
**Feeds:** 06, 07, 13

The mobile app talks to exactly one origin: `https://api.<domain>`. GraphQL handles product data; REST handles token exchange, media upload, and health. WebSocket carries subscriptions.

---

## 1. Transport rules

| Rule | Value |
|---|---|
| Endpoint | `POST /graphql` (JSON) |
| GET /graphql | Disabled |
| WebSocket | `/graphql/ws`, `graphql-transport-ws` subprotocol |
| Auth | `Authorization: Bearer <access JWT>` |
| Content type | `application/json; charset=utf-8` |
| Max body | 1 MB (GraphQL); media bypasses via presigned upload |
| Timeout | 20 s server, 30 s client |
| Compression | gzip/brotli at Nginx |
| CORS | Mobile clients send no Origin; browser dashboard uses its own origin. No wildcard CORS |
| Versioning | Additive only. Removing/renaming a field requires a deprecation release first |
| Persisted queries | Required in production; APQ allowed in staging |
| Introspection | Disabled in production (schema exported at build) |
| Max depth | 12 |
| Max complexity | 1,000 points |
| Max page size | 50 (admin: 100) |

Every request gets `X-Request-Id` (client may supply a UUIDv7; otherwise generated). The same ID appears in logs, audit rows, and error responses.

---

## 2. Scalars and conventions

```graphql
scalar Time     # RFC 3339 UTC, e.g. "2026-12-05T04:12:31Z"
scalar UUID     # canonical lowercase UUID
scalar JSON     # only for config/flags; never for user content
scalar Upload   # unused: media uses REST presign
```

- All money-like values are **integers**: points as `Int`, MMK as `Int` (max 2.1B; if exceeded, switch to `Long`/string).
- `reachKm` is a display decimal derived from `reachTenthsKm` (integer). The mutation takes `reachTenthsKm` so pricing stays integer.
- Nullability is intentional: clients must handle `null` for deleted users/assets.

---

## 3. Schema (public)

```graphql
# graph/schema/schema.graphql

schema {
  query: Query
  mutation: Mutation
  subscription: Subscription
}

# ---------- enums ----------
enum Tier { FREE BUSINESS }
enum PostKind { FEEL PHOTO LOC BIZ }
enum FeedTab { FOR_YOU NEARBY }
enum MediaStatus { PENDING SCANNING READY QUARANTINED }
enum BusinessStatus { DRAFT PENDING ACTIVE SUSPENDED }
enum VerificationStatus { REQUESTED PAID APPROVED REJECTED }
enum PointsOrderStatus { PENDING PAID FULFILLED CANCELLED REFUNDED }
enum BoostStatus { PENDING ACTIVE EXPIRED CANCELLED }
enum ReportSurface { POST COMMENT CHAT_MESSAGE USER BUSINESS DATING_PROFILE }
enum ReportCategory { SPAM HARASSMENT HATE NUDITY VIOLENCE SCAM MINOR SELF_HARM OTHER }
enum ReportStatus { OPEN TRIAGED ACTIONED DISMISSED }
enum DatingGender { WOMAN MAN NONBINARY }
enum DatingSeeking { WOMEN MEN EVERYONE }
enum Theme { SYSTEM LIGHT DARK }
enum DmPolicy { EVERYONE FOLLOWERS NOBODY }
enum NotificationKind { CHAT DATING_MATCH REPORT_UPDATE SYSTEM BUSINESS }
enum ChatKind { DM }

# ---------- core ----------
type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}

type Township {
  name: String!
  township: String!
  region: String!
}

type User {
  id: UUID!
  customId: String!
  displayName: String!
  avatarUrl: String
  bio: String
  township: String
  tier: Tier!
  createdAt: Time!
  isFollowing: Boolean!
  isBlocked: Boolean!
}

type UserSettings {
  theme: Theme!
  dmPolicy: DmPolicy!
  notifPush: Boolean!
  notifSounds: Boolean!
  notifDating: Boolean!
  datingEnabled: Boolean!
}

type Media {
  id: UUID!
  url: String!
  thumbUrl: String
  width: Int
  height: Int
  status: MediaStatus!
}

type Post {
  id: UUID!
  author: User!
  kind: PostKind!
  body: String!
  mood: String
  township: String!
  media: [Media!]!
  business: Business
  reachKm: Float
  pointsCost: Int
  isBoosted: Boolean!
  isLiked: Boolean!
  likeCount: Int!
  commentCount: Int!
  createdAt: Time!
}

type PostEdge { cursor: String! node: Post! }
type PostConnection { edges: [PostEdge!]! pageInfo: PageInfo! totalCount: Int }

type Comment {
  id: UUID!
  author: User!
  body: String!
  createdAt: Time!
}
type CommentEdge { cursor: String! node: Comment! }
type CommentConnection { edges: [CommentEdge!]! pageInfo: PageInfo! }

type UserEdge { cursor: String! node: User! }
type UserConnection { edges: [UserEdge!]! pageInfo: PageInfo! }

# ---------- chat ----------
type Message {
  id: UUID!
  chatId: UUID!
  sender: User!
  body: String
  media: Media
  clientMsgId: UUID!
  createdAt: Time!
}

type Chat {
  id: UUID!
  kind: ChatKind!
  members: [User!]!
  lastMessage: Message
  lastMessageAt: Time
  unreadCount: Int!
}
type ChatEdge { cursor: String! node: Chat! }
type ChatConnection { edges: [ChatEdge!]! pageInfo: PageInfo! }

type MessageEdge { cursor: String! node: Message! }
type MessageConnection { edges: [MessageEdge!]! pageInfo: PageInfo! }

# ---------- business / points ----------
type Business {
  id: UUID!
  owner: User!
  name: String!
  category: String!
  township: String!
  description: String
  avatarUrl: String
  coverUrl: String
  reachKm: Float!
  status: BusinessStatus!
  verified: Boolean!
  createdAt: Time!
}

type BusinessVerification {
  id: UUID!
  business: Business!
  feeMmk: Int!
  status: VerificationStatus!
  receiptRef: String
  requestedAt: Time!
  reviewedAt: Time
}

type PointsAccount {
  balance: Int!
  currency: String!
}

type PointsTransaction {
  id: UUID!
  kind: String!
  amount: Int!
  memo: String
  refType: String
  refId: UUID
  createdAt: Time!
}
type PointsTransactionEdge { cursor: String! node: PointsTransaction! }
type PointsTransactionConnection { edges: [PointsTransactionEdge!]! pageInfo: PageInfo! }

type PointsProduct {
  id: UUID!
  name: String!
  points: Int!
  priceMmk: Int!
}

type PointsOrder {
  id: UUID!
  points: Int!
  priceMmk: Int!
  status: PointsOrderStatus!
  paymentRef: String
  createdAt: Time!
  paidAt: Time
  fulfilledAt: Time
}
type PointsOrderEdge { cursor: String! node: PointsOrder! }
type PointsOrderConnection { edges: [PointsOrderEdge!]! pageInfo: PageInfo! }

type Boost {
  id: UUID!
  postId: UUID!
  pointsCost: Int!
  status: BoostStatus!
  startsAt: Time
  endsAt: Time
  createdAt: Time!
}
type BoostEdge { cursor: String! node: Boost! }
type BoostConnection { edges: [BoostEdge!]! pageInfo: PageInfo! }

type PriceQuote {
  reachTenthsKm: Int!
  reachKm: Float!
  costPoints: Int!
  balancePoints: Int!
  canAfford: Boolean!
}

# ---------- growth ----------
type Group {
  id: UUID!
  owner: User!
  name: String!
  description: String
  privacy: String!
  township: String!
  memberCount: Int!
  isMember: Boolean!
  createdAt: Time!
}
type GroupEdge { cursor: String! node: Group! }
type GroupConnection { edges: [GroupEdge!]! pageInfo: PageInfo! }

type Event {
  id: UUID!
  groupId: UUID
  createdBy: User!
  title: String!
  description: String
  startsAt: Time!
  township: String!
  interestedCount: Int!
  isInterested: Boolean!
}
type EventEdge { cursor: String! node: Event! }
type EventConnection { edges: [EventEdge!]! pageInfo: PageInfo! }

type ReferralInfo {
  code: String!
  inviteUrl: String!
  invitedCount: Int!
  qualifiedCount: Int!
}

# ---------- dating ----------
type DatingProfile {
  user: User!
  enabled: Boolean!
  gender: DatingGender
  seeking: DatingSeeking
  bio: String
  township: String
  photos: [Media!]!
}

type DatingMatch {
  id: UUID!
  otherUser: User!
  createdAt: Time!
  thread: DatingThread
}
type DatingMatchEdge { cursor: String! node: DatingMatch! }
type DatingMatchConnection { edges: [DatingMatchEdge!]! pageInfo: PageInfo! }

type DatingThread {
  matchId: UUID!
  otherUser: User!
  openerCount: Int!
  openersAllowed: Int!
  dormant: Boolean!
  messages(first: Int, after: String): MessageConnection!
}

type DatingCandidateEdge { cursor: String! node: DatingProfile! }
type DatingCandidateConnection { edges: [DatingCandidateEdge!]! pageInfo: PageInfo! }

# ---------- ops / notifications ----------
type Report {
  id: UUID!
  surface: ReportSurface!
  category: ReportCategory!
  status: ReportStatus!
  createdAt: Time!
  resolvedAt: Time
}
type ReportEdge { cursor: String! node: Report! }
type ReportConnection { edges: [ReportEdge!]! pageInfo: PageInfo! }

type Notification {
  id: UUID!
  kind: NotificationKind!
  title: String!
  body: String
  refType: String
  refId: UUID
  readAt: Time
  createdAt: Time!
}
type NotificationEdge { cursor: String! node: Notification! }
type NotificationConnection { edges: [NotificationEdge!]! pageInfo: PageInfo! }

type DatingConfig {
  openersBeforeReply: Int!
  dormancyDays: Int!
  enabled: Boolean!
}

type AppConfig {
  pointsPerTenthKm: Int!
  boostPoints: Int!
  verificationMmk: Int!
  dating: DatingConfig!
  townships: [Township!]!
}

type Viewer {
  user: User!
  settings: UserSettings!
  business: Business
  points: PointsAccount
  datingProfile: DatingProfile
  unreadChats: Int!
  unreadNotifications: Int!
}

# ---------- inputs ----------
input CompleteOnboardingInput {
  customId: String!
  displayName: String!
  township: String!
}
input UpdateProfileInput {
  displayName: String
  bio: String
  township: String
  avatarMediaId: UUID
}
input UpdateSettingsInput {
  theme: Theme
  dmPolicy: DmPolicy
  notifPush: Boolean
  notifSounds: Boolean
  notifDating: Boolean
}
input CreatePostInput {
  kind: PostKind!          # FEEL | PHOTO | LOC only
  body: String!
  mood: String
  mediaIds: [UUID!]
}
input CreateBusinessPostInput {
  body: String!
  reachTenthsKm: Int!
  mediaIds: [UUID!]
}
input AddCommentInput { postId: UUID!, body: String! }
input SendMessageInput { chatId: UUID!, clientMsgId: UUID!, body: String!, mediaId: UUID }
input CreateGroupInput { name: String!, description: String, privacy: String!, township: String! }
input CreateEventInput { groupId: UUID, title: String!, description: String, startsAt: Time!, township: String! }
input ReportInput {
  surface: ReportSurface!
  targetId: UUID!
  category: ReportCategory!
  details: String
}
input EnableDatingInput {
  ageConfirmed: Boolean!
  gender: DatingGender!
  seeking: DatingSeeking!
  township: String!
}
input UpdateDatingProfileInput {
  gender: DatingGender
  seeking: DatingSeeking
  bio: String
  township: String
  photoMediaIds: [UUID!]
}
input RegisterPushTokenInput {
  token: String!
  provider: String!        # fcm
  deviceId: UUID!
}

# ---------- payloads ----------
type CreatePostPayload { post: Post! }
type CreateBusinessPostPayload { post: Post! balancePoints: Int! }
type LikePostPayload { liked: Boolean! likeCount: Int! }
type SendMessagePayload { message: Message! }
type BlockPayload { blocked: Boolean! }
type CreateGroupPayload { group: Group! }
type CreateEventPayload { event: Event! }
type EventInterestPayload { interested: Boolean! interestedCount: Int! }
type LikeDatingPayload { matched: Boolean! matchId: UUID }
type RequestVerificationPayload { verification: BusinessVerification! }
type BoostPostPayload { boost: Boost! balancePoints: Int! }
type CreatePointsOrderPayload { order: PointsOrder! instructions: String! }
type DeleteAccountPayload { scheduledFor: Time! }

# ---------- query ----------
type Query {
  viewer: Viewer!
  user(id: UUID, customId: String): User
  users(township: String, query: String, first: Int = 20, after: String): UserConnection!

  feed(tab: FeedTab!, first: Int = 20, after: String): PostConnection!
  post(id: UUID!): Post
  comments(postId: UUID!, first: Int = 20, after: String): CommentConnection!

  chats(first: Int = 20, after: String): ChatConnection!
  chat(id: UUID!): Chat
  messages(chatId: UUID!, first: Int = 30, after: String): MessageConnection!

  business(id: UUID!): Business
  myBusiness: Business
  myVerification: BusinessVerification
  pointsAccount: PointsAccount
  pointsTransactions(first: Int = 20, after: String): PointsTransactionConnection!
  pointsProducts: [PointsProduct!]!
  pointsOrders(first: Int = 20, after: String): PointsOrderConnection!
  boosts(first: Int = 20, after: String): BoostConnection!

  groups(township: String, first: Int = 20, after: String): GroupConnection!
  events(township: String, upcoming: Boolean = true, first: Int = 20, after: String): EventConnection!
  referral: ReferralInfo!

  datingProfile: DatingProfile
  datingCandidates(first: Int = 20, after: String): DatingCandidateConnection!
  datingMatches(first: Int = 20, after: String): DatingMatchConnection!
  datingThread(matchId: UUID!): DatingThread

  myReports(first: Int = 20, after: String): ReportConnection!
  notifications(first: Int = 20, after: String): NotificationConnection!

  appConfig: AppConfig!
}

# ---------- mutation ----------
type Mutation {
  completeOnboarding(input: CompleteOnboardingInput!): Viewer!
  updateProfile(input: UpdateProfileInput!): Viewer!
  updateSettings(input: UpdateSettingsInput!): Viewer!
  registerPushToken(input: RegisterPushTokenInput!): Boolean!

  createPost(input: CreatePostInput!): CreatePostPayload!
  deletePost(id: UUID!): Boolean!
  likePost(postId: UUID!): LikePostPayload!
  unlikePost(postId: UUID!): LikePostPayload!
  addComment(input: AddCommentInput!): Comment!
  deleteComment(id: UUID!): Boolean!

  follow(userId: UUID!): Boolean!
  unfollow(userId: UUID!): Boolean!
  block(userId: UUID!): BlockPayload!
  unblock(userId: UUID!): BlockPayload!
  mute(userId: UUID!): Boolean!
  unmute(userId: UUID!): Boolean!

  openChat(userId: UUID!): Chat!
  sendMessage(input: SendMessageInput!): SendMessagePayload!
  markChatRead(chatId: UUID!): Boolean!
  deleteMessage(id: UUID!): Boolean!

  createGroup(input: CreateGroupInput!): CreateGroupPayload!
  joinGroup(groupId: UUID!): Group!
  leaveGroup(groupId: UUID!): Boolean!
  createEvent(input: CreateEventInput!): CreateEventPayload!
  setEventInterest(eventId: UUID!, interested: Boolean!): EventInterestPayload!
  redeemReferral(code: String!): ReferralInfo!

  priceBusinessPost(reachTenthsKm: Int!): PriceQuote!
  createBusinessPost(input: CreateBusinessPostInput!): CreateBusinessPostPayload!
  requestVerification: RequestVerificationPayload!
  boostPost(postId: UUID!): BoostPostPayload!
  createPointsOrder(productId: UUID!): CreatePointsOrderPayload!

  report(input: ReportInput!): Report!

  enableDating(input: EnableDatingInput!): DatingProfile!
  disableDating: Boolean!
  updateDatingProfile(input: UpdateDatingProfileInput!): DatingProfile!
  likeDatingUser(userId: UUID!): LikeDatingPayload!
  unmatch(matchId: UUID!): Boolean!
  sendDatingMessage(matchId: UUID!, clientMsgId: UUID!, body: String!): SendMessagePayload!

  markNotificationRead(id: UUID!): Boolean!
  markAllNotificationsRead: Boolean!

  requestAccountDeletion(reason: String): DeleteAccountPayload!
  cancelAccountDeletion: Boolean!
}

# ---------- subscriptions ----------
type Subscription {
  messageAdded(chatId: UUID!): Message!
  chatUpdated: Chat!
  mediaReady(mediaId: UUID!): Media!
  notificationAdded: Notification!
}
```

---

## 4. REST endpoints

### 4.1 `POST /auth/google`

```json
// request
{
  "idToken": "eyJhbGciOi…",
  "device": {
    "key": "base64url-32-bytes",
    "platform": "android",
    "model": "Redmi Note 12",
    "osVersion": "14",
    "appVersion": "1.4.0",
    "attestation": "optional-play-integrity-token"
  }
}
```

```json
// 200
{
  "accessToken": "eyJ…",
  "refreshToken": "opaque-43-chars",
  "expiresIn": 900,
  "isNewUser": false,
  "requiresOnboarding": false,
  "deviceMigration": null
}
```

```json
// 409 device bound to another account, migration allowed
{
  "error": "DEVICE_BOUND",
  "message": "This phone is linked to another account",
  "migrationId": "0193…",
  "cancelDeadline": "2026-12-06T04:00:00Z"
}
```

```json
// 409 migration limit
{
  "error": "DEVICE_MIGRATION_LIMIT",
  "message": "Only one device migration is allowed every 30 days",
  "supportUrl": "https://nexus.mm/support"
}
```

### 4.2 `POST /auth/apple`

Same body with `identityToken` + `nonce` instead of `idToken`.

### 4.3 `POST /auth/refresh`

```json
// request
{ "refreshToken": "opaque" }
// 200
{ "accessToken": "…", "refreshToken": "rotated", "expiresIn": 900 }
// 401 on reuse/expiry
{ "error": "REFRESH_REUSE", "message": "Session revoked" }
```

### 4.4 `POST /auth/logout`

```json
{ "refreshToken": "opaque", "allDevices": false }
```

Revokes the session (or all for the user), adds the access `sid` to the Redis denylist, returns `204`.

### 4.5 `GET /auth/jwks.json`

Public Ed25519 keys:

```json
{
  "keys": [{
    "kty": "OKP", "crv": "Ed25519", "use": "sig", "alg": "EdDSA",
    "kid": "2026-12", "x": "base64url-public-key"
  }]
}
```

### 4.6 `POST /auth/device/cancel-migration`

Called from the **old** device within the 24 h window:

```json
{ "migrationId": "0193…" }
```

Returns `204`; revokes the new device and sessions.

### 4.7 `POST /media/presign`

```json
// request
{ "contentType": "image/jpeg", "bytes": 842211, "sha256": "base64url" }
// 200
{
  "mediaId": "0193…",
  "uploadUrl": "https://<bucket>.r2.cloudflarestorage.com/…&X-Amz-Signature=…",
  "headers": { "Content-Type": "image/jpeg" },
  "expiresIn": 600
}
```

Limits: JPEG/PNG/WebP, 10 MB, 20 presigns/hour/user.

### 4.8 `POST /media/complete`

```json
{ "mediaId": "0193…" }
// 200
{ "id": "0193…", "status": "SCANNING" }
// 422 if the object is missing or mismatched
```

### 4.9 `GET /media/{id}`

```json
{ "id": "0193…", "status": "READY", "url": "https://cdn.nexus.mm/d/…" }
```

### 4.10 Health and metrics

| Path | Auth | Purpose |
|---|---|---|
| `GET /healthz` | none, internal only | Process alive |
| `GET /readyz` | none, internal only | DB + Redis reachable |
| `GET /metrics` | internal token | Prometheus |

Nginx blocks `/healthz` and `/metrics` from the public interface (loopback only).

---

## 5. Cursor pagination

Cursors are opaque base64url of a JSON array. Clients never parse them.

```go
type Cursor struct {
    Hot   float64    `json:"h,omitempty"`
    TS    time.Time  `json:"t"`
    ID    uuid.UUID  `json:"i"`
}

func EncodeCursor(c Cursor) string {
    b, _ := json.Marshal(c)
    return base64.RawURLEncoding.EncodeToString(b)
}
```

Rules:

- Sort key is always deterministic and includes `id` as the tiebreaker.
- `first` default 20, max 50; values outside are clamped, not rejected.
- `hasNextPage` is computed by fetching `first+1` rows.
- Offset pagination is forbidden on public endpoints.

---

## 6. Idempotency

Header on every mutating request that creates value or moves points:

```
Idempotency-Key: 0193f2c4-7a11-7c2e-9d55-1a2b3c4d5e6f
```

Behavior:

1. Hash the canonical request body + operation + actor.
2. `INSERT INTO ops.idempotency_keys ... ON CONFLICT (key) DO NOTHING`.
3. If inserted → execute, store response JSON + status, return.
4. If conflict and request hash matches → return the stored response (`Idempotent-Replay: true`).
5. If conflict and hash differs → `409 IDEMPOTENCY_CONFLICT`.
6. Keys expire after 24 h.

Required for: `createPost`, `createBusinessPost`, `boostPost`, `sendMessage`, `sendDatingMessage`, `createPointsOrder`, `requestVerification`, `requestAccountDeletion`.

---

## 7. Errors

GraphQL error shape:

```json
{
  "data": null,
  "errors": [{
    "message": "Not enough points",
    "path": ["createBusinessPost"],
    "extensions": {
      "code": "POINTS_INSUFFICIENT",
      "retryable": false,
      "requestId": "0193…"
    }
  }]
}
```

REST error shape:

```json
{ "error": "RATE_LIMITED", "message": "Too many requests", "retryAfter": 42, "requestId": "0193…" }
```

| Code | gRPC-ish class | Client action |
|---|---|---|
| `UNAUTHENTICATED` | auth | Refresh, then re-login |
| `FORBIDDEN` | authz | Show message; do not retry |
| `NOT_FOUND` | missing | Remove local entity |
| `VALIDATION` | input | Field-level error |
| `RATE_LIMITED` | throttle | Backoff with `retryAfter` |
| `POINTS_INSUFFICIENT` | conflict | Open buy-points sheet |
| `REACH_MISMATCH` | input | Refresh business settings |
| `BUSINESS_INACTIVE` | authz | Show business state |
| `OPENERS_EXHAUSTED` | conflict | Show opener limit copy |
| `AGE_REQUIRED` | authz | Open 18+ gate |
| `DEVICE_MIGRATION_LIMIT` | conflict | Show support path |
| `IDEMPOTENCY_CONFLICT` | conflict | Generate a new key only for a new action |
| `MEDIA_NOT_READY` | conflict | Wait for `mediaReady` |
| `QUARANTINED` | authz | Show moderation notice |
| `INTERNAL` | server | Retry once, then report |

Client-side localization maps `code` → Myanmar string; `message` is a developer fallback.

---

## 8. Subscriptions

Protocol: `graphql-transport-ws`.

```json
// connection_init
{ "type": "connection_init", "payload": { "authorization": "Bearer <access>" } }
// connection_ack
{ "type": "connection_ack" }
// subscribe
{ "id": "1", "type": "subscribe",
  "payload": { "query": "subscription($id: UUID!){ messageAdded(chatId:$id){ id body createdAt } }",
               "variables": { "id": "0193…" } } }
```

Rules:

- Auth at `connection_init`; expired tokens close the socket with `4401`.
- Server validates membership per `chatId` before subscribing.
- Max 20 subscriptions per connection; max 5 connections per user.
- Heartbeat every 30 s; idle connections close after 90 s.
- Redis pub/sub is the fan-out bus; the BFF holds no chat state.

---

## 9. Persisted queries

Production accepts only allowlisted operation hashes.

Build step:

```bash
# apps/mobile
dart run graphql_codegen
# emits build/graphql_manifest.json (sha256 -> operation text)

# backend
go run ./cmd/bff --print-persisted > contracts/persisted.json
```

Enforcement:

```go
if cfg.Env == "production" {
    if !manifest.Has(sha256(body.Query)) {
        return apperr.Forbidden("PERSISTED_QUERY_REQUIRED", "query not allowlisted")
    }
}
```

The allowlist ships with each app release. Additive ops require a manifest update in the same deploy; the old app keeps working because its hashes remain.

---

## 10. Rate limits (API-visible)

| Operation | Limit | Key | On exceed |
|---|---|---|---|
| `auth/*` | 10/min | IP hash | 429 + exponential client backoff |
| Any GraphQL | 300/min | user | 429 |
| `createPost` | 10/min | user | 429 |
| `sendMessage` | 60/min | user | 429 |
| `report` | 20/day | user | 429 |
| `createBusinessPost` | 20/hour | user | 429 |
| `boostPost` | 10/day | user | 429 |
| `likeDatingUser` | 100/day | user | 429 |
| `media/presign` | 20/hour | user | 429 |
| `completeOnboarding` | 5/hour | user | 429 |
| `setTownship` | 3/day | user | 429 |

Limits are server config, not client assumptions. Clients must implement `retryAfter`.

---

## 11. Client operations (codegen inputs)

`apps/mobile/lib/graphql/ops/feed.graphql`:

```graphql
query Feed($tab: FeedTab!, $first: Int!, $after: String) {
  feed(tab: $tab, first: $first, after: $after) {
    edges {
      cursor
      node {
        id kind body mood township createdAt likeCount commentCount isLiked isBoosted
        author { id customId displayName avatarUrl }
        media { id url thumbUrl width height status }
        business { id name verified avatarUrl }
        reachKm pointsCost
      }
    }
    pageInfo { hasNextPage endCursor }
  }
}
```

`createBusinessPost.graphql`:

```graphql
mutation CreateBusinessPost($input: CreateBusinessPostInput!) {
  createBusinessPost(input: $input) {
    balancePoints
    post { id kind body township createdAt pointsCost }
  }
}
```

`sendMessage.graphql`:

```graphql
mutation SendMessage($input: SendMessageInput!) {
  sendMessage(input: $input) {
    message { id chatId body createdAt clientMsgId sender { id displayName } }
  }
}
```

Every operation used by the app must exist in this directory; nothing is hand-built at call sites.

---

## 12. gqlgen configuration (excerpt)

```yaml
# backend/graph/gqlgen.yml
schema:
  - graph/schema/*.graphql
exec:
  filename: internal/gen/generated.go
  package: gen
model:
  filename: internal/gen/models_gen.go
  package: gen
resolver:
  layout: follow-schema
  dir: graph/resolver
  package: resolver
  filename_template: "{name}.resolvers.go"
models:
  UUID:
    model: nexus/internal/graph.UUID
  Time:
    model: time.Time
  JSON:
    model: nexus/internal/graph.JSON
omit_slice_element_pointers: true
federation: false
```

Additional hardening in `NewServer`:

```go
srv := handler.NewDefaultServer(gen.NewExecutableSchema(cfg))
srv.AddTransport(&transport.Websocket{...})
srv.Use(extension.FixedComplexityLimit(1000))
srv.Use(extension.DepthLimit(12))
srv.SetRecoverFunc(func(ctx context.Context, err any) error {
    log.Error("graphql panic", "err", err, "request_id", platform.RequestID(ctx))
    return apperr.Internal("INTERNAL", "internal error")
})
```

---

## 13. Compatibility policy

- **Additive changes** (new field, new enum value with a default, new optional input) ship anytime.
- **Deprecations** use `@deprecated(reason: "...")` for at least one store release (≥ 30 days).
- **Removals** require: no client usage for 30 days (checked via operation allowlist), a release note, and a schema version bump.
- Enum additions: clients must treat unknown enum values as `UNKNOWN` and not crash.
- Input object changes: new fields must have defaults or be nullable.
- Contract tests run on every PR: the previous release's persisted operations must still validate against the new schema.

---

## 14. API acceptance checklist

- [ ] Schema compiles and `gqlgen` output is committed.
- [ ] Every mutation that can create value requires an idempotency key.
- [ ] Every list follows cursor pagination and caps `first`.
- [ ] Every field resolves without N+1 (DataLoader for author/media/business).
- [ ] Every error path returns a stable code.
- [ ] Introspection is off in production; persisted-query allowlist enforced.
- [ ] WebSocket auth and per-room membership checks are tested.
- [ ] Contract test against the last released app manifest is green.
- [ ] Rate limits are configured and covered by a test.
- [ ] `appConfig` exposes every client-tunable constant the UI needs.

---

**Next:** [06-FLUTTER-APP.md](06-FLUTTER-APP.md)
