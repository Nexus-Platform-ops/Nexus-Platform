# Part 07 — Super Dashboard (Admin + Business, Single Owner)

**Depends on:** 03, 05
**Feeds:** 10, 11

One console for the platform operator and the operator's own business. Two modes, one login, strict RBAC, full audit. At launch the owner holds every role; the role model exists so work can be delegated later without redesign.

---

## 1. Purpose

| Mode | Questions it answers |
|---|---|
| **Platform** | Is the system healthy? Who is abusing it? What is in the moderation queue? Which businesses are verified? Did the money reconcile? |
| **My Business** | How many points do I have? Did my post reach? Who requested verification? Which boosts are active? |

The dashboard is **not** a mobile feature. It is a separate static app at `https://admin.<domain>`, behind Cloudflare Access and app-level MFA, talking to an admin API on loopback via Nginx.

---

## 2. Stack

| Layer | Choice | Notes |
|---|---|---|
| UI | React 18 + TypeScript + Vite | Static build, no SSR |
| Routing | React Router | Nested layout, guards |
| Data | TanStack Query + `graphql-request` | Polling for metrics; cursor tables |
| Forms | React Hook Form + Zod | Shared validation schemas |
| Charts | Recharts | No heavy chart framework |
| Tables | TanStack Table | Server-side pagination, column visibility |
| Styling | CSS modules + design tokens | Custom, no component kit lock-in |
| Tests | Vitest + Playwright | Critical flows end-to-end |
| Codegen | GraphQL Code Generator | Types from `contracts/admin.graphql` |

Rationale: no SSR means no Node runtime in production; the SPA is static files served by Nginx, and every authorization decision is enforced by the admin API.

---

## 3. Hosting and access path

```
Owner browser
  → Cloudflare Access (email OTP / Google SSO, allowlist)
  → Nginx admin.<domain> (TLS, CSP, IP allowlist optional)
  → /var/www/nexus-admin (static SPA)
  → POST /admin/graphql  → Nginx proxy → 127.0.0.1:8090 (admin API)
  → Postgres (nexus_moderator for reads, service role for ledger functions)
```

Rules:

- The admin API is **not** reachable from the public internet; only Nginx on loopback proxies it.
- Cloudflare Access is the first gate; application MFA is the second.
- Optional IP allowlist for the owner's home/office; document how to update it before travel.
- `X-Robots-Tag: noindex, nofollow` and `frame-ancestors 'none'`.

---

## 4. Authentication and sessions

### 4.1 Staff login

`POST /admin/auth/login`:

```json
{ "email": "owner@nexus.mm", "password": "…", "totp": "123456" }
```

- Argon2id password verification.
- TOTP (RFC 6238, 30 s, ±1 step) required when `mfa_enabled`.
- 5 failures → 15-minute lock (`identity.staff.locked_until`).
- Success creates `ops.staff_sessions` and sets an HttpOnly cookie:

```
Set-Cookie: nexus_admin=<opaque>; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=28800
```

- Session TTL 8 h, idle timeout 30 min, absolute timeout 12 h.
- Logout revokes the row and clears the cookie.
- Re-auth (password + TOTP) is required for money actions above thresholds.

### 4.2 CSRF

- Cookie is `SameSite=Strict`.
- Every mutating request carries `X-CSRF-Token`, compared to a session-bound value (double submit).
- `Origin` must equal the dashboard origin; otherwise 403.

### 4.3 Password and TOTP storage

- Argon2id: `time=3, memory=64MB, threads=4, keyLen=32`.
- TOTP secret sealed with `NEXUS_SECRET_KEY` (AES-256-GCM), never logged.
- Recovery codes: 10 single-use codes, stored hashed; shown once at enrollment.

### 4.4 Bootstrap the first owner

```bash
# on the server, once, with the API stopped
sudo -u nexus /opt/nexus/current/bin/nexus-admin-bootstrap \
  --email owner@nexus.mm \
  --print-totp-uri
```

The command prints a TOTP provisioning URI and writes the staff row. It never prints the password; the operator sets it interactively. Run it over SSH, not through chat.

---

## 5. RBAC matrix

| Capability | owner | admin | ops | finance | support |
|---|---|---|---|---|---|
| View overview/metrics | ✅ | ✅ | ✅ | ✅ | ✅ |
| View users (masked) | ✅ | ✅ | ✅ | ✅ | ✅ |
| View user PII (unmasked) | ✅ | ✅ | ⚠️ reason | ⚠️ reason | ⚠️ reason |
| Suspend/unsuspend user | ✅ | ✅ | ✅ | ❌ | ❌ |
| Remove/restore content | ✅ | ✅ | ✅ | ❌ | ❌ |
| Resolve reports | ✅ | ✅ | ✅ | ❌ | ❌ |
| View business details | ✅ | ✅ | ✅ | ✅ | ✅ |
| Approve/reject verification | ✅ | ✅ | ❌ | ✅ | ❌ |
| Fulfill points order | ✅ | ✅ | ❌ | ✅ | ❌ |
| Adjust points (≤ 10k) | ✅ | ❌ | ❌ | ✅ | ❌ |
| Adjust points (> 10k) | ✅ + approval | ❌ | ❌ | ❌ | ❌ |
| Refund order (≤ 500k MMK) | ✅ | ❌ | ❌ | ✅ | ❌ |
| Refund order (> 500k MMK) | ✅ + approval | ❌ | ❌ | ❌ | ❌ |
| Edit pricing/config | ✅ | ✅ | ❌ | ❌ | ❌ |
| Feature flags | ✅ | ✅ | ❌ | ❌ | ❌ |
| Broadcast notification | ✅ | ✅ | ❌ | ❌ | ❌ |
| View audit log | ✅ | ✅ | ✅ | ✅ | ✅ |
| Export audit log | ✅ | ✅ | ❌ | ✅ | ❌ |
| Manage staff | ✅ | ❌ | ❌ | ❌ | ❌ |
| View system health | ✅ | ✅ | ✅ | ✅ | ✅ |
| Trigger export/deletion | ✅ | ✅ | ❌ | ❌ | ❌ |

⚠️ = allowed with a mandatory reason and an audit entry; PII is masked by default and unmasking is itself audited.

**Least privilege:** the UI hides what the role cannot do, but the admin API re-checks every action. Hiding is not security.

---

## 6. Modules

### 6.1 Overview

Cards and charts:

| Widget | Definition | Source |
|---|---|---|
| DAU / WAU / MAU | distinct active users | `ops.metrics_daily` |
| New users | sign-ups completed onboarding | `identity.users` |
| Posts today | `kind <> 'biz'` / `kind='biz'` | `social.posts` |
| Chat messages | sent today | `social.messages` |
| Open reports | `status IN ('open','triaged')` | `ops.reports` |
| P1 age | oldest open P1 in minutes | `ops.reports` |
| Points sold / spent | sum of ledger entries by day | `ledger.journal_entries` |
| Revenue | orders fulfilled + verifications approved | `market.*` |
| Error rate / p95 | from Prometheus | metrics API |
| Deploy SHA + uptime | from `/readyz` + systemd | system API |

All times Asia/Yangon; the header shows the timezone explicitly. Every metric card links to its detail view.

### 6.2 Users

List columns: avatar, custom ID, display name, tier, status, township, created, last active, reports count.

Filters: status, tier, township, created range, has reports, custom ID/name search (trigram).

Detail drawer:

- Profile summary (as users see it).
- Devices and sessions with last seen; revoke session; reset device migration counter.
- Reports against and by the user.
- Moderation history.
- Business link (if any).
- Ledger summary (business only).
- Actions: suspend, unsuspend, require re-auth, schedule deletion (owner/admin), export data.

PII policy: email is not stored; the drawer shows OAuth provider + `email_hash` prefix only. IPs are hashes. No unmasking exists because the data is not retained.

### 6.3 Moderation

Queue sorted by priority then age.

Row: category, target preview, reporter, reported user's history, age, SLA timer.

Actions:

| Action | Effect |
|---|---|
| Dismiss | Report `dismissed`, reason required |
| Remove content | Target `removed`/`quarantined`; post hidden everywhere |
| Suspend user | `ops.suspend_user` (revokes sessions) |
| Ban device | Revoke device + block re-binding for 30 days |
| Escalate | Assign P1, page on-call, add legal-hold note |
| Restore | Reverse a removal with a new audit entry |

**Minor/CSAM path:** category `minor` is always P1; content is auto-quarantined on report; the UI shows a dedicated escalation panel with the legal contact and a "preserve evidence" action that creates a legal hold. Do not download or forward the content outside the controlled process (Part 08 §9).

### 6.4 Businesses

List + detail: name, owner, township, category, status, verified, reach, points balance, lifetime spend, active boosts.

Actions: approve/suspend business (with reason), change reach tier (within allowed values), view posts, view orders.

Business detail "My Business" mode reuses the same components scoped to the owner's business, with editing enabled only for safe fields (name, description, category, reach tier).

### 6.5 Verification queue

Columns: business, owner, fee, receipt ref, requested age, status.

Flow:

1. Owner receives 10,000 MMK offline (KBZPay/Wave/bank).
2. Finance records `receiptRef` and marks `paid`.
3. Ops/owner reviews the page (real business, contactable, no policy violations).
4. Approve → `businesses.verified_at`, ledger entry `verification` (MMK revenue), audit.
5. Reject → reason required, business notified.

The fee is never editable in the UI; it comes from `ops.remote_config`.

### 6.6 Points orders and top-ups

- Pending orders from `market.points_orders` (created by a business via `createPointsOrder`).
- Fulfill: match `payment_ref`, mark `paid` then `fulfilled`, write ledger entry `points_purchase`.
- Voucher path: generate a single-use code tied to an order; redeeming writes the same ledger entry.
- Refund: compensating entry `refund` (wallet debit only if the points are still available; otherwise block and escalate).
- Every screen shows the ledger entry ID for cross-checking.

### 6.7 Ledger

Read-only by default:

- Account search by owner/business/ID.
- Balance vs computed postings (reconciliation delta).
- Entry detail with postings and linked object (post/order/boost).
- Nightly reconciliation status banner: green (zero mismatches) or red with the list.

Writes only through:

- `points_order.fulfill`
- `verification.approve`
- `adjustment.create` (dual control above threshold)
- `refund.create`

No "edit balance" field exists anywhere in the UI.

### 6.8 Growth

Groups (members, reports), events (upcoming, cancelled), referrals (pending/qualified/rewarded, fraud flags).

Actions: cancel event (reason), remove group (policy violation), reject referral (fraud reason).

### 6.9 Config

- **Pricing:** points per tenth-km (fixed at 1 by D-008), boost cost, verification fee, product bundles.
- **Dating:** openers, dormancy days, enabled flag.
- **Limits:** post/message/report rates (display only; enforcement is code/config).
- **Townships:** active/inactive; adding a township is a deliberate action with an audit entry.
- **Feature flags:** enabled + rollout percentage.
- **Maintenance banner:** message + severity, shown in-app via `appConfig`.

All config changes require a reason and are audited with before/after.

### 6.10 Broadcast

Compose title/body, audience (all, township, tier, dating-enabled), schedule or send now. Limits: 1/day, 100k recipients max, no PII in payload. Delivery status from the outbox.

### 6.11 Staff

Create staff, assign role, reset MFA, disable. Owner-only. Every change audited. No staff member can delete the audit log.

### 6.12 Audit

Filters: actor, action, target, date range, request ID. Row detail shows before/after JSON and reason. Export CSV (owner/finance) with a watermark containing the exporter and timestamp; the export itself is audited.

### 6.13 System health

- `/readyz` status for BFF/social/dating.
- Outbox pending count and oldest age.
- Last backup timestamp + verification result.
- Current deploy SHA per service.
- DB size, connections, slow query count.
- Disk usage, Redis memory.
- One-click "open runbook" links (Part 10).

---

## 7. Admin API

A separate GraphQL schema at `POST /admin/graphql`, served by the admin API (port 8090, loopback only). It is not exposed to the mobile app and not included in the public persisted-query manifest.

### 7.1 Schema (excerpt, complete for launch)

```graphql
# graph/admin/admin.graphql
scalar Time
scalar UUID
scalar JSON

enum StaffRole { OWNER ADMIN OPS FINANCE SUPPORT }
enum UserStatus { PENDING ACTIVE SUSPENDED DELETED }
enum ReportStatus { OPEN TRIAGED ACTIONED DISMISSED }
enum VerificationStatus { REQUESTED PAID APPROVED REJECTED }
enum OrderStatus { PENDING PAID FULFILLED CANCELLED REFUNDED }

type AdminViewer {
  id: UUID!
  email: String!
  role: StaffRole!
  mfaEnabled: Boolean!
}

type AdminUser {
  id: UUID!
  customId: String
  displayName: String
  tier: String!
  status: UserStatus!
  township: String
  createdAt: Time!
  lastActiveAt: Time
  reportCount: Int!
  business: AdminBusiness
}

type AdminBusiness {
  id: UUID!
  name: String!
  ownerId: UUID!
  township: String!
  category: String!
  status: String!
  verified: Boolean!
  reachKm: Float!
  pointsBalance: Int!
  lifetimePointsSpent: Int!
  createdAt: Time!
}

type AdminReport {
  id: UUID!
  reporterId: UUID!
  surface: String!
  targetId: UUID!
  category: String!
  priority: Int!
  status: ReportStatus!
  details: String
  createdAt: Time!
  resolvedAt: Time
  ageMinutes: Int!
}

type AdminVerification {
  id: UUID!
  business: AdminBusiness!
  feeMmk: Int!
  status: VerificationStatus!
  receiptRef: String
  requestedAt: Time!
  reviewedAt: Time
}

type AdminOrder {
  id: UUID!
  business: AdminBusiness!
  points: Int!
  priceMmk: Int!
  status: OrderStatus!
  paymentRef: String
  createdAt: Time!
  fulfilledAt: Time
}

type LedgerEntry {
  id: UUID!
  kind: String!
  idempotencyKey: String!
  refType: String
  refId: UUID
  memo: String
  createdAt: Time!
  postings: [Posting!]!
}

type Posting {
  accountId: UUID!
  ownerLabel: String!
  amount: Int!
}

type AuditRow {
  id: UUID!
  actorType: String!
  actorId: UUID
  action: String!
  targetType: String!
  targetId: UUID
  reason: String
  requestId: String
  createdAt: Time!
  before: JSON
  after: JSON
}

type MetricPoint { date: String!, value: Float! }
type Metrics {
  dau: [MetricPoint!]!
  newUsers: [MetricPoint!]!
  posts: [MetricPoint!]!
  businessPosts: [MetricPoint!]!
  pointsSold: [MetricPoint!]!
  pointsSpent: [MetricPoint!]!
  revenueMmk: [MetricPoint!]!
  openReports: Int!
  oldestP1Minutes: Int!
}

type PageInfo { hasNextPage: Boolean!, endCursor: String }
type UserEdge { cursor: String!, node: AdminUser! }
type UserConnection { edges: [UserEdge!]!, pageInfo: PageInfo! }
type ReportEdge { cursor: String!, node: AdminReport! }
type ReportConnection { edges: [ReportEdge!]!, pageInfo: PageInfo! }
type BusinessEdge { cursor: String!, node: AdminBusiness! }
type BusinessConnection { edges: [BusinessEdge!]!, pageInfo: PageInfo! }
type OrderEdge { cursor: String!, node: AdminOrder! }
type OrderConnection { edges: [OrderEdge!]!, pageInfo: PageInfo! }
type AuditEdge { cursor: String!, node: AuditRow! }
type AuditConnection { edges: [AuditEdge!]!, pageInfo: PageInfo! }

input UserFilter { status: UserStatus, tier: String, township: String, query: String }
input ReportFilter { status: ReportStatus, priority: Int }
input DateRange { from: Time!, to: Time! }

type Query {
  adminViewer: AdminViewer!
  metrics(range: DateRange!): Metrics!
  users(filter: UserFilter, first: Int = 25, after: String): UserConnection!
  user(id: UUID!): AdminUser
  reports(filter: ReportFilter, first: Int = 25, after: String): ReportConnection!
  report(id: UUID!): AdminReport
  businesses(status: String, first: Int = 25, after: String): BusinessConnection!
  business(id: UUID!): AdminBusiness
  verifications(status: VerificationStatus, first: Int = 25): [AdminVerification!]!
  orders(status: OrderStatus, first: Int = 25, after: String): OrderConnection!
  ledger(accountId: UUID!, first: Int = 50): [LedgerEntry!]!
  audit(actorId: UUID, action: String, targetId: UUID, range: DateRange,
        first: Int = 50, after: String): AuditConnection!
  systemHealth: JSON!
  config: JSON!
  staff: [JSON!]!
}

type Mutation {
  suspendUser(userId: UUID!, reason: String!): Boolean!
  unsuspendUser(userId: UUID!, reason: String!): Boolean!
  removeContent(targetType: String!, targetId: UUID!, reason: String!): Boolean!
  restoreContent(targetType: String!, targetId: UUID!, reason: String!): Boolean!
  resolveReport(reportId: UUID!, action: String!, reason: String!): AdminReport!
  approveVerification(id: UUID!, receiptRef: String!): AdminVerification!
  rejectVerification(id: UUID!, reason: String!): AdminVerification!
  fulfillOrder(orderId: UUID!, paymentRef: String!): AdminOrder!
  refundOrder(orderId: UUID!, reason: String!): AdminOrder!
  adjustPoints(businessId: UUID!, points: Int!, reason: String!,
               idempotencyKey: UUID!, approvalId: UUID): Int!
  setReachTier(businessId: UUID!, reachTenthsKm: Int!, reason: String!): AdminBusiness!
  approveBusiness(businessId: UUID!, reason: String!): AdminBusiness!
  suspendBusiness(businessId: UUID!, reason: String!): AdminBusiness!
  updateRemoteConfig(key: String!, value: JSON!, reason: String!): JSON!
  setFeatureFlag(key: String!, enabled: Boolean!, rollout: Int!, reason: String!): JSON!
  broadcast(title: String!, body: String!, audience: JSON!, reason: String!): UUID!
  createStaff(email: String!, role: StaffRole!): JSON!
  disableStaff(staffId: UUID!, reason: String!): Boolean!
  resetStaffMfa(staffId: UUID!): JSON!
  scheduleUserDeletion(userId: UUID!, reason: String!): Boolean!
  createApproval(action: String!, payload: JSON!, reason: String!): UUID!
  approveApproval(approvalId: UUID!, reason: String!): Boolean!
}
```

### 7.2 Authorization middleware

```go
func RequireRole(roles ...string) func(http.Handler) http.Handler {
    allowed := map[string]struct{}{}
    for _, r := range roles { allowed[r] = struct{}{} }
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            s := StaffFromContext(r.Context())
            if s == nil { http.Error(w, "unauthenticated", 401); return }
            if _, ok := allowed[s.Role]; !ok {
                http.Error(w, "forbidden", 403)
                auditDenied(r.Context(), s, r)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

Every resolver also validates the specific resource relationship (e.g., finance can refund only orders with a matching payment reference).

### 7.3 Dual control (approvals)

```sql
CREATE TABLE ops.approvals (
  id           uuid PRIMARY KEY,
  action       text NOT NULL,
  payload      jsonb NOT NULL,
  reason       text NOT NULL,
  requested_by uuid NOT NULL REFERENCES identity.staff(id),
  approved_by  uuid REFERENCES identity.staff(id),
  status       text NOT NULL DEFAULT 'pending'
                 CHECK (status IN ('pending','approved','rejected','expired')),
  created_at   timestamptz NOT NULL DEFAULT now(),
  approved_at  timestamptz,
  expires_at   timestamptz NOT NULL DEFAULT now() + interval '24 hours',
  CONSTRAINT ck_approval_distinct CHECK (approved_by IS NULL OR approved_by <> requested_by)
);
```

Actions above thresholds require:

1. Requester submits `createApproval` with the payload and reason.
2. A second staff member (at launch, the owner with a second credential + explicit confirmation) approves.
3. The action mutation takes `approvalId`; the server verifies the payload hash matches and the approval is fresh.

At single-owner scale, "second person" is replaced by a **second factor + typed confirmation + 24 h delay** for the highest-risk actions (manual ledger debit, mass deletion). Document this in the UI so it is not mistaken for a bug.

---

## 8. Money functions

`ops.adjust_points` (SECURITY DEFINER) is the only manual point movement:

```sql
CREATE FUNCTION ops.adjust_points(
  p_actor uuid, p_business uuid, p_points bigint,
  p_reason text, p_idem text, p_request_id text
) RETURNS bigint
LANGUAGE plpgsql SECURITY DEFINER
SET search_path = ledger, market, identity, ops, pg_temp AS $$
DECLARE
  v_wallet uuid; v_balance bigint; v_entry uuid; v_platform uuid; v_role text;
BEGIN
  IF p_points = 0 THEN RAISE EXCEPTION 'zero adjustment'; END IF;
  IF length(trim(p_reason)) < 10 THEN RAISE EXCEPTION 'reason too short'; END IF;

  SELECT role INTO v_role FROM identity.staff WHERE id = p_actor AND status = 'active';
  IF v_role NOT IN ('owner','finance') THEN RAISE EXCEPTION 'not authorized'; END IF;

  SELECT a.id INTO v_wallet
    FROM ledger.accounts a
   WHERE a.owner_type='business' AND a.owner_id=p_business AND a.code='points:wallet'
   FOR UPDATE;
  SELECT id INTO v_platform FROM ledger.accounts
   WHERE owner_type='platform' AND code='points:revenue';
  SELECT balance INTO v_balance FROM ledger.balances WHERE account_id=v_wallet FOR UPDATE;

  IF v_balance + p_points < 0 THEN RAISE EXCEPTION 'insufficient balance'; END IF;

  v_entry := gen_random_uuid();
  INSERT INTO ledger.journal_entries (id, kind, idempotency_key, ref_type, ref_id, memo, created_by)
  VALUES (v_entry, 'adjustment', p_idem, 'business', p_business, p_reason, p_actor);
  INSERT INTO ledger.postings (id, entry_id, account_id, amount) VALUES
    (gen_random_uuid(), v_entry, v_wallet, p_points),
    (gen_random_uuid(), v_entry, v_platform, -p_points);
  UPDATE ledger.balances SET balance = balance + p_points WHERE account_id = v_wallet;

  INSERT INTO ops.audit_log
    (id, actor_type, actor_id, action, target_type, target_id, after, reason, request_id)
  VALUES (gen_random_uuid(),'staff',p_actor,'points.adjust','business',p_business,
          jsonb_build_object('points',p_points,'entry',v_entry), p_reason, p_request_id);

  RETURN v_balance + p_points;
END $$;
```

Rules:

- Idempotency key unique on `ledger.journal_entries`; re-submitting returns the same entry via the caller's pre-check.
- The deferred balanced-entry trigger still applies.
- The UI never exposes this function directly; the admin API wraps it with approval checks.

---

## 9. UI specification

### 9.1 Layout

```
┌──────────────────────────────────────────────────────────────┐
│ Nexus Ops   [PROD]                     search   owner ▾      │
├────────────┬─────────────────────────────────────────────────┤
│ Monitor    │  Page title                         actions     │
│ People     │  filters / tabs                                 │
│ Content    │  ┌───────────────────────────────────────────┐  │
│ Business   │  │ table or detail                            │  │
│ Money      │  │                                           │  │
│ Growth     │  └───────────────────────────────────────────┘  │
│ System     │                                                 │
└────────────┴─────────────────────────────────────────────────┘
```

- Environment badge is mandatory and color-coded (PROD red, STG amber, DEV gray). It cannot be hidden.
- Global search: custom ID, business name, order ID, report ID.
- Every destructive action uses a modal with: what will happen, affected count, reason field (min 10 chars), and a typed confirmation for irreversible actions.

### 9.2 Tables

- Server-side pagination; page size 25/50/100.
- Sticky header, column visibility, saved filters.
- Row click opens a side drawer (no full navigation loss).
- Empty state explains the filter that produced zero rows.
- Export buttons are disabled with a tooltip when the role lacks permission.

### 9.3 Visual rules

- No Material icon set for brand marks; custom logo and a consistent outline icon set.
- Density: 36 px rows, 13 px body, 14 px table headers.
- Light theme default; dark theme for night shifts.
- Color is never the only signal (status includes text + icon).
- Loading: skeletons, not spinners, for tables; spinners only for buttons.

### 9.4 Accessibility

- Keyboard: every action reachable; focus visible; Esc closes drawers.
- Forms: labels, error text, `aria-describedby`.
- Contrast AA.
- No color-only SLA indicators.

---

## 10. Audit requirements

Every write produces an `ops.audit_log` row in the same transaction:

| Field | Requirement |
|---|---|
| actor | staff id + role |
| action | stable string (`report.resolve`, `points.adjust`) |
| target | type + id |
| before/after | JSON diff for mutable fields |
| reason | required for every staff write |
| request_id | from the HTTP request |
| ip_hash | hashed client IP |
| created_at | UTC |

Reads that expose sensitive data (user export, PII unmask, audit export) also create an audit row with `action='read.sensitive'`.

Audit rows are immutable (DB trigger). Only the worker archives them to R2 after 24 months.

---

## 11. Deployment

Build:

```bash
cd apps/dashboard
npm ci
npm run codegen
npm run build            # dist/
```

Publish (agent-run or owner-run):

```bash
SHA=$(git rev-parse --short HEAD)
sudo mkdir -p /var/www/nexus-admin/releases/$SHA
sudo rsync -a --delete apps/dashboard/dist/ /var/www/nexus-admin/releases/$SHA/
sudo ln -sfn /var/www/nexus-admin/releases/$SHA /var/www/nexus-admin/current
sudo nginx -t && sudo systemctl reload nginx
```

Nginx:

```nginx
server {
    listen 443 ssl http2;
    server_name admin.nexus.mm;

    root /var/www/nexus-admin/current;
    index index.html;

    add_header X-Robots-Tag "noindex, nofollow" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer" always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https://cdn.nexus.mm; connect-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'self'" always;

    location /admin/graphql {
        proxy_pass http://127.0.0.1:8090/graphql;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Request-Id $request_id;
        client_max_body_size 2m;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Cloudflare:

- Access application for `admin.<domain>` with an allowlist policy (owner email, optional staff emails).
- WAF managed rules on; rate limit `/admin/auth/login` to 10/min per IP.

---

## 12. Testing

| Test | Tool | Gate |
|---|---|---|
| Component render + role-based visibility | Vitest + Testing Library | PR |
| Admin API authZ matrix (each role × each mutation) | Go integration | PR |
| Critical flows: login+MFA, suspend user, resolve report, fulfill order, adjust points | Playwright | Release |
| Audit completeness: every mutation writes exactly one row | Integration | PR |
| Dual-control: adjustment above threshold without approval fails | Integration | PR |
| CSP/no-inline-script violations | Playwright + console assertion | Release |

AuthZ test example:

```go
func TestFinanceCannotSuspendUser(t *testing.T) {
    s := loginAs(t, "finance")
    res := s.post("/admin/graphql", `mutation{ suspendUser(userId:"…", reason:"test") }`)
    require.Contains(t, res.Body, "FORBIDDEN")
}
```

---

## 13. Dashboard definition of done

- [ ] Cloudflare Access + MFA enforced; no anonymous route.
- [ ] Every mutation re-checks role server-side and writes one audit row.
- [ ] Money can only move through the ledger functions; no editable balance.
- [ ] Dual control (or second-factor + delay) for high-risk actions.
- [ ] Reconciliation banner is green before any payout decision.
- [ ] PII is masked by default; unmasking is audited.
- [ ] Tables paginate server-side; exports are audited and watermarked.
- [ ] Environment badge visible on every page.
- [ ] Playwright critical flows pass against staging.
- [ ] Runbooks linked from the health page.

---

**Next:** [08-SECURITY-PRIVACY.md](08-SECURITY-PRIVACY.md)
