# Part 01 — Product and System Architecture

**Depends on:** 00 (conventions, decision register)
**Feeds:** 03 (schema), 04 (services), 05 (contract), 06 (app), 07 (dashboard)

---

## 1. Product definition

### 1.1 One-paragraph statement

Nexus is a Myanmar-first social app where people share short, mood-tagged posts and photos with their township, discover nearby people and businesses, chat, and optionally use a separate 18+ dating surface. Businesses pay for reach: they buy **Nexus Points**, spend them on distance-priced posts that appear only in Nearby, and can verify their page and boost posts. Growth features (groups, local events, referrals) are free for everyone. Location is intentionally coarse: the system stores a **township**, never GPS coordinates.

### 1.2 Personas

| Persona | Goal | Pain today | Nexus answer |
|---|---|---|---|
| **Thiri, 24, Yangon** (core social) | Share mood/photos; see what's happening nearby | Facebook is noisy and not local; privacy worries | Township feed, mood-first composer, no precise location |
| **Ko Aung, 31, small café owner** (business) | Reach nearby customers cheaply | Facebook ads are expensive/unmeasurable; no local targeting | Points-priced Nearby posts, verification badge, boost |
| **Nang, 27, privacy-cautious** | Socialize without being tracked | Apps demand GPS/contacts | Township-only storage, explicit privacy note, block/mute |
| **U Myint, 45, low digital literacy** | Simple, readable app | Cluttered UIs, tiny text | 3-tap composer, large targets, Myanmar-first copy |
| **Su, 22, dating user** | Meet people safely | Spam, harassment, fake profiles | 18+ gate, opener limit, dormancy, report/block |
| **Owner/operator** | Run the platform and own business | Tool sprawl, no single source of truth | Super Dashboard combining admin + business |

### 1.3 Jobs to be done

1. "When I feel something, I want to post it in under 15 seconds without deciding an audience."
2. "When I open the app, I want to see what's happening in my township, not the whole country."
3. "When I run a shop, I want to pay only for reach near me and see that it worked."
4. "When I meet someone, I want a safe, bounded conversation."
5. "When I run the platform, I want one console to moderate, settle money, and see health."

---

## 2. Tier model (contract)

### 2.1 Tier state

`identity.users.tier` ∈ `free | business`. Tier is server state, independent of any device label. Business surfaces derive from `tier = business AND business.status = active`.

The prototype exposes a switch (Settings → Business Mode). In production that switch becomes **"Open business tools"**, which is only enabled if the user has an active business entity; otherwise it opens the business application flow (Part 07 / Part 11).

### 2.2 Capability matrix

| Capability | Tier 1 (free) | Tier 2 (business) |
|---|---|---|
| Composer tabs | Feeling, Photo, Nearby | Feeling, Photo, Nearby, Business |
| Business composer | Hidden, API rejects `kind=biz` | Visible |
| Points panel | None | Balance, reach selector, price preview, buy CTA |
| Post price | 0 | `round(reach_km × 10)` points |
| Business page tools | Hidden | Verify (10,000 MMK), Boost (50 points) |
| Growth (groups/events/referrals) | Yes | Yes |
| Dating (18+) | Yes | Yes |
| For You feed | Normal posts only | Normal posts only (business posts still Nearby-only) |
| Nearby feed | Normal + business posts | Same |

### 2.3 Business post lifecycle

```
draft (client only)
  → priced (client preview, server re-price on submit)
  → authorized (tier=business, business active, balance ≥ cost)
  → ledger debit + post insert  [one DB transaction]
  → outbox event post.created
  → media scan (if photo) → published | quarantined
  → visible in Nearby (township match, boost rank)
  → expires from ranking after N days (config), row retained
```

### 2.4 Points pricing (privacy-safe production mapping)

The prototype prices a post by the selected shop's distance (0.8 km → 8 points). Production cannot know a user's distance without GPS. Decision D-008 maps this to a **business-configured reach**, which preserves the price ladder and the user-facing mental model:

| Reach tier | `reach_km` | Cost (points) | Meaning |
|---|---|---|---|
| Block | 0.4 | 4 | Immediate streets (township quarter) |
| Local | 0.8 | 8 | Default; most of a township |
| Wide | 1.5 | 15 | Township + adjacent wards |
| Custom (Phase 2) | 0.5–5.0 | `round(km×10)` | Requires township distance matrix |

The composer shows `Reach: 0.8 km → 8 Points`. The prototype's shop selector becomes a **reach selector** in production (the shop is already known from the business context). Pricing is computed server-side by `pricing.CostFor(reachKm)` with integer math:

```go
// internal/pricing/points.go
func CostForReachKm(km int) int64 {
    if km <= 0 { return 0 }
    return int64(math.Round(float64(km) * 10 / 1)) // km is in tenths? see note
}
```

> Implementation note: store `reach_tenths_km` as an integer (`8` = 0.8 km) so pricing is pure integer: `cost = reach_tenths_km` (1 tenth-km = 1 point). This is exactly the prototype rule `round(km×10)` with no floating point. The API exposes `reachKm` as a decimal string for display.

---

## 3. Business model

### 3.1 Revenue streams

| Stream | Unit | Price | Who pays | Recognition |
|---|---|---|---|---|
| Points top-up | 1 point | Bundled (e.g. 100 pts / 5,000 MMK) | Business | Deferred revenue → recognized on spend |
| Business verification | one-time | 10,000 MMK | Business | Recognized on approval |
| Post boost | per post | 50 points | Business | Recognized on activation |

Launch settlement is **manual** (D-014): owner receives KBZPay/WavePay/bank transfer, issues a voucher or credits the ledger via the dashboard with a receipt reference. PSP integration is Phase 2 (Part 11 §9).

### 3.2 Unit economics (planning model)

| Metric | Assumption | Source |
|---|---|---|
| Free MAU | 20,000 at month 6 | Plan |
| Business accounts | 1.5% of MAU = 300 | Plan |
| Paying businesses | 40% of business accounts = 120 | Plan |
| Avg monthly points spend | 1,200 points | Plan |
| Points price | 50 MMK/point | Plan |
| Monthly points revenue | 120 × 1,200 × 50 = 7.2M MMK | Derived |
| Avg verifications/month | 15 × 10,000 = 150k MMK | Plan |
| Gross margin | >85% (infra ~1.5M MMK/mo) | Derived |

These are planning numbers, not promises. Recompute monthly in Part 12.

### 3.3 Guardrails

- No charging for safety features (block/report), deletion, or data export.
- No points expiration without 30-day notice and dashboard visibility.
- No auto-renew. No stored card at launch.
- Refunds are compensating ledger entries, never edits (Part 11).

---

## 4. System context (C4 level 1)

```
                    ┌──────────────────────────┐
                    │  Myanmar users (Android) │
                    └────────────┬─────────────┘
                                 │ HTTPS (GraphQL/REST/WS)
                    ┌────────────▼─────────────┐
                    │  Cloudflare (DNS, TLS,   │
                    │  WAF, CDN, rate limits)  │
                    └────────────┬─────────────┘
                                 │
        ┌────────────────────────┼─────────────────────────┐
        │                        │                         │
┌───────▼────────┐      ┌────────▼─────────┐      ┌────────▼────────┐
│ Nginx (VPS)    │      │ Object storage   │      │ Push (FCM/APNs) │
│ TLS, routing   │      │ (R2, presigned)  │      │                 │
└───────┬────────┘      └────────┬─────────┘      └────────▲────────┘
        │                        │                         │
┌───────▼────────────────────────▼─────────────────────────┴────────┐
│                     Nexus platform (VPS)                          │
│  BFF (GraphQL)  │  social service  │  dating service  │  worker   │
│  Postgres 16 + PostGIS  │  Redis (cache, rate limit, queues)       │
└───────────────────────────────────────────────────────────────────┘
        │                                   │
┌───────▼────────┐                 ┌────────▼─────────┐
│ Google / Apple │                 │ Owner: Super     │
│ identity       │                 │ Dashboard        │
└────────────────┘                 └──────────────────┘
```

**External dependencies:** Google Identity, Apple Identity, FCM, APNs, Cloudflare, R2, payment provider (Phase 2), transactional email/SMS (Phase 2), moderation vendor (hash match/classifier).

**Trust boundaries:**

1. Mobile app ↔ Cloudflare/Nginx: untrusted input, TLS, attested device.
2. BFF ↔ domain services: loopback network, shared internal token (mTLS upgrade path).
3. Services ↔ Postgres: role-scoped DSNs, RLS for user context.
4. Worker ↔ external providers: outbound only, no inbound.
5. Dashboard ↔ admin API: staff JWT + MFA, IP allowlist/Access, separate hostname.

---

## 5. Container view (C4 level 2)

### 5.1 Deployables

| Deployable | Responsibility | Scales by | Port |
|---|---|---|---|
| `nexus-bff` | Public GraphQL, auth REST, WS subscriptions, query cost limits, response shaping | Horizontal (stateless) | 8080 |
| `nexus-social` | Identity, social graph, posts, feeds, chat, growth, market, ledger, ops APIs | Horizontal | 8081 |
| `nexus-dating` | Dating profiles, likes, matches, threads, openers/dormancy | Horizontal | 8082 |
| `nexus-worker` | Outbox publisher, media scan, notifications, retention/deletion, rollups, reconciliation | Single active instance | n/a |
| Postgres | System of record | Vertical + read replica later | 5432 |
| Redis | Cache, rate limits, ephemeral queues, presence | Vertical | 6379 |
| Nginx | TLS termination, routing, static dashboard | Vertical | 443 |
| Super Dashboard SPA | Ops UI | Static | 443 (path `/admin`) |

### 5.2 Why three services (ADR-001)

**Context:** the codebase is a Go monorepo; integration tests already target `TEST_SOCIAL_URL` and `TEST_DATING_URL`, implying domain-split endpoints.

**Decision:** ship `bff`, `social`, `dating` as separate binaries from one module, plus one worker mode.

**Rationale:**

- Dating is 18+ and carries the highest safety/compliance risk; isolating it limits blast radius, rate limits, and feature-flag scope.
- Social owns identity and money, which must never be reachable through dating code paths.
- Independent restarts/deploys reduce coupling; a dating incident cannot take down login/posting.
- It matches the existing test harness contract.

**Cost:** three systemd units, internal auth, slightly more ops. Mitigation: one deploy script, one image family, one config schema.

**If the repo is currently a single binary:** keep this package boundary (`internal/social`, `internal/dating`, `internal/bff`) and split at the S4 hardening gate. Do not merge money and dating code into shared mutable state.

### 5.3 Module ownership

| Module | Owns tables | Public via |
|---|---|---|
| `identity` | users, oauth_identities, devices, sessions, settings, staff | BFF auth + user queries |
| `social` | posts, media, likes, comments, follows, blocks, chats, messages, groups, events, referrals | BFF queries/mutations |
| `dating` | dating_profiles, photos, likes, matches, threads | BFF (18+ scoped) |
| `market` | businesses, verifications, boosts, points_products, points_orders | BFF business queries; dashboard |
| `ledger` | accounts, journal_entries, postings, balances | Internal only; dashboard read + controlled writes |
| `ops` | reports, moderation_actions, audit_log, remote_config, feature_flags, outbox, idempotency_keys | Dashboard; worker |

**Cross-module rule:** no module reads another's tables directly. Calls go through the owning service's Go interface (in-process) or HTTP (cross-process). Ledger is the only module allowed to write balances.

---

## 6. Request flows

### 6.1 Sign-in

```
Flutter → Google Sign-In (native) → ID token
Flutter → POST /auth/google {idToken, device:{id, attestation}}
BFF → social.VerifyGoogle(idToken)  [JWKS, aud, iss, exp, email_verified]
social → upsert oauth_identity → user (or create pending onboarding)
social → device binding check (one phone/one account, migration policy)
social → create session (access JWT 15m + refresh 30d)
BFF → Set-Cookie? No: JSON tokens; refresh stored in secure storage
Flutter → store refresh in Keychain/Keystore; access in memory
```

### 6.2 Create a normal post

```
Flutter → mutation createPost(input) + Idempotency-Key
BFF → rate limit (user 10/min) → social.CreatePost
social → validate body/kind/township → insert post (+media link) → outbox('post.created')
social → fanout job enqueued (feed caches invalidated)
BFF → Post payload
```

### 6.3 Create a business post

```
Flutter → mutation priceBusinessPost(reachTenthsKm)  [preview]
Flutter → mutation createBusinessPost(input) + Idempotency-Key
BFF → social.CreateBusinessPost
social BEGIN
  SELECT ... FROM identity.users JOIN market.businesses FOR SHARE   -- tier + active
  cost = pricing(reach)
  SELECT balance FROM ledger.balances WHERE account=... FOR UPDATE  -- serialize
  IF balance < cost → ROLLBACK, POINTS_INSUFFICIENT
  INSERT ledger.journal_entries(kind='business_post', idem_key)
  INSERT ledger.postings(debit business wallet, credit platform revenue)
  UPDATE ledger.balances
  INSERT social.posts(kind='biz', business_id, reach_tenths_km)
  INSERT ops.outbox('post.created', ...)
COMMIT
BFF → post + newBalance
```

The entire money+content operation is one transaction. Feed insertion is asynchronous but the post row is immediately visible in Nearby queries.

### 6.4 Chat message

```
Flutter → mutation sendMessage(chatId, body, clientMsgId) + Idempotency-Key
social → membership check → block check → insert message (unique chat_id, client_msg_id)
social → outbox('message.created') → BFF subscription push via Redis pub/sub
Flutter → receives via WS, or reconciles on reconnect (sync cursor)
```

### 6.5 Dashboard action (suspend user)

```
Dashboard → POST /admin/graphql, staff JWT (MFA), CSRF-safe header
admin API → role check (owner|ops) → begin tx
  → update user status
  → insert ops.audit_log(before, after, reason, request_id)
  → revoke sessions (identity.sessions)
  → outbox('user.suspended') → notifications
COMMIT
```

---

## 7. Non-functional requirements

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-01 | API availability | 99.5% monthly | Uptime probe + Prometheus |
| NFR-02 | Feed p95 | ≤ 300 ms server time | Load test + metrics |
| NFR-03 | Auth p95 | ≤ 500 ms | Metrics |
| NFR-04 | Chat delivery p95 | ≤ 2 s in-app | Synthetic probe |
| NFR-05 | Crash-free sessions | ≥ 99.5% | Play vitals / Sentry |
| NFR-06 | Cold start (mid-range Android) | ≤ 2.5 s | Macrobenchmark |
| NFR-07 | RPO | ≤ 5 min | WAL archiving |
| NFR-08 | RTO | ≤ 60 min | Restore drill |
| NFR-09 | Media upload success | ≥ 99% | Metrics |
| NFR-10 | Moderation first response | ≤ 4 h (P1), ≤ 24 h (P2) | Dashboard SLA timer |
| NFR-11 | Data deletion completion | ≤ 30 days | Job audit |
| NFR-12 | Accessibility | WCAG 2.1 AA for core flows | Manual + automated checks |
| NFR-13 | Localization | 100% of UI strings in ARB, my/en parity | CI check |
| NFR-14 | Security | No high/critical findings at launch | Pentest report |

### 7.1 Capacity assumptions (initial)

| Dimension | Launch | 12 months | Trigger to change |
|---|---|---|---|
| MAU | 20k | 200k | > 60% CPU sustained |
| DAU | 6k | 60k | > 1k req/s peak |
| Posts/day | 15k | 150k | > 5M rows/month |
| Messages/day | 100k | 1.5M | Redis/pubsub saturation |
| Media/day | 8k uploads, ~40 GB | 80k, ~400 GB | R2 cost review |
| DB size | 20 GB | 200 GB | > 70% disk |
| Peak RPS | 150 | 1,500 | p95 > target |

### 7.2 Scaling order (cheapest first)

1. Vertical VPS resize (2→4→8 vCPU).
2. Move Postgres to managed/separate host; add read replica.
3. Add BFF instances behind Nginx least-conn.
4. Move media processing to a queue-backed worker pool.
5. Partition `social.posts`, `social.messages`, `ops.audit_log` by month.
6. Extract ledger into its own service only if write contention appears.

---

## 8. Architecture decision records (ADRs)

### ADR-001 — Three deployables from one Go module

Status: Accepted (see §5.2).
Consequences: internal HTTP contracts need versioning; one module keeps types shared.

### ADR-002 — GraphQL as the only mobile API

Status: Accepted (D-003).
Consequences: persisted-query allowlist required; REST kept for auth/media/health only; schema changes require client codegen.

### ADR-003 — Township-only location

Status: Accepted (D-006).
Consequences: no map features requiring coordinates; Nearby uses string equality on `township`; business reach is declared, not measured; analytics aggregate at township or coarser, with a minimum cohort size of 20.

### ADR-004 — Double-entry points ledger

Status: Accepted (D-007).
Consequences: every point movement has two postings summing to zero; balances are a cache validated nightly; refunds are compensating entries; no `UPDATE ... SET balance = balance - x` outside the ledger transaction.

### ADR-005 — Dating as a separate service

Status: Accepted (D-005).
Consequences: duplicate auth verification code path must be shared as a library; dating data never joins social tables in a public query; separate rate limits.

### ADR-006 — Manual settlement first

Status: Accepted (D-014, proposed).
Consequences: ops burden and reconciliation discipline; voucher codes must be single-use and audited; PSP migration keeps the same ledger entry types.

### ADR-007 — Blue/green on a single VPS

Status: Proposed (D-016).
Consequences: two app ports, Nginx upstream switch, DB migrations must be backward-compatible for one release; no true host redundancy.

### ADR-008 — Super Dashboard as static SPA

Status: Accepted (D-015).
Consequences: no server-side rendering; admin API must enforce all authZ; static assets can be CDN-cached; CSP is strict.

---

## 9. Delivery sequencing

The guide maps to Roadmap v3 stages S0–S8; the gate IDs G0–G8 are defined in Part 13. External gates are non-negotiable.

| Gate | Theme | Exit evidence |
|---|---|---|
| G0 | Foundations | Repo, CI, environments, DB roles, backup/restore drill |
| G1 | Identity | Google/Apple sign-in, onboarding, device binding, sessions |
| G2 | Social core | Posts, media, For You, Nearby, comments/likes, reports |
| G3 | Chat | Conversations, offline queue, push, block/mute |
| G4 | Business | Tier, points ledger, business posts, verification, boost |
| G5 | Growth | Groups, events, referrals |
| G6 | Dating | 18+ gate, profiles, likes, matches, openers/dormancy |
| G7 | Hardening | Pentest remediation, load test, DR drill, accessibility/localization |
| G8 | Launch | Store approval, staged rollout, on-call, runbooks signed off |

Dating (G6) may ship behind a flag after G8 if moderation staffing (external gate) is not ready. Social launch is not blocked by dating.

---

## 10. Environment topology

### 10.1 Local

- Windows host with Docker Desktop, Postgres container on 5434, Redis in WSL, Go 1.27 local, Flutter local, Android SDK.
- One command brings up DB + Redis; API/BFF run as native processes for fast reload.
- Details in Part 02.

### 10.2 CI

- GitHub Actions ubuntu-24.04; services: `postgis/postgis:16-3.4`, `redis:7`.
- Fresh database per run (no state masking); migrations from zero.
- `-race` for all Go tests; Flutter analyze/test/build; golden tests on Linux only.

### 10.3 Staging

- Same VPS family, separate database `nexus_staging`, separate R2 bucket, separate FCM project or sender ID.
- Cloudflare Access in front of dashboard and staging API.
- Seeded synthetic data; no production dumps.

### 10.4 Production

- `149.28.136.202`, Ubuntu 24.04, Nginx, systemd units, Postgres 16/PostGIS, Redis 7, R2, Cloudflare.
- Only release-manager deploys; all changes through CI-built artifacts.

---

## 11. Failure domains and degradation

| Failure | User impact | Degradation strategy |
|---|---|---|
| Redis down | Rate limits and presence fail | Fail-open for reads, fail-closed for money mutations; in-process LRU fallback for hot feeds |
| Postgres primary down | Full outage | Restore/failover runbook; static maintenance page via Nginx |
| R2 down | Media fails, text works | Client retries; placeholder images; posting text allowed |
| FCM down | No push | In-app polling on resume; chat still works in foreground |
| Dating service down | Dating tab errors | Feature flag hides tab; social unaffected |
| Ledger inconsistency | Business posting blocked | Reconciliation job; freeze business posts, keep social live |
| Deploy bad binary | Errors/latency | Blue/green switch back in < 60 s |

**Money rule:** if the ledger or its dependencies are unhealthy, business posting and top-ups are disabled (fail closed). Social posting stays available.

---

## 12. What "production grade" means here

A production-grade Nexus has, at minimum:

1. A schema with constraints that make invalid states unrepresentable (no negative balances, no biz post without business, no dating without 18+ record).
2. Auth that is revocable, device-bound, and resistant to replay.
3. Money that reconciles to zero every night and can be audited per point.
4. Privacy that matches the product promise even under a database dump.
5. Deploys that can be reversed in under a minute.
6. Backups that have been restored in a drill, not just scheduled.
7. Moderation that can remove content and suspend an account within the SLA.
8. Evidence for every gate, stored with the commit that earned it.

Everything that follows exists to satisfy those eight statements.

---

**Next:** [02-DEVELOPMENT.md](02-DEVELOPMENT.md)
