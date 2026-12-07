# Part 11 — Monetization, Points Economy & Financial Ledger

Version: 1.0 · Date: 2026-12-05
Depends on: Part 03 (`market`, `ledger` schemas), Part 04 (top-up / business post / boost code paths), Part 07 (dashboard money screens), Part 10 (RB-11, RB-12, RB-13).
Owner: backend lead + finance role (single owner at MVP).

This part defines how money enters, moves, and leaves the system; how the points economy is priced and accounted for; how day-to-day settlement works without a payment gateway at launch; and how the books are closed each month. It is written so that a competent backend engineer and the owner can run it without a finance department.

> **Single most important rule:** the client never decides a price, a balance, or a credit. Price, cost, deduction, and crediting are server-side, inside a transaction, with an idempotency key. Every financial mutation is a double-entry posting that sums to zero. Any operation that cannot be expressed that way does not ship.

---

## 1. Model overview

Nexus sells **Nexus Points (PTS)** to business owners and spends them on business reach. Three revenue streams exist (Part 01 §business model):

| Stream | What the owner buys | Unit | Price |
|---|---|---|---|
| Points bundles | Prepaid wallet credit | PTS | 40–50 MMK per point depending on bundle |
| Post boost | Extra pinned placement, 3 days, within the business township | PTS | 50 PTS per boost |
| Page verification | One-time business verification entitlement | MMK | 10,000 MMK |

Normal (Tier 1) users never see Points, never pay, and never have a wallet. There is no user-to-user transfer, no cash-out, and no points-to-MMK conversion. Points are prepaid service credit with an expiry policy, not currency.

### 1.1 Units and separation of books

Two ledgers exist and must never be mixed:

| Book | Unit | Where | Purpose |
|---|---|---|---|
| **Points ledger** | PTS (integer) | `ledger.*` in PostgreSQL | Wallet balances, spend, refunds, breakage |
| **Cash book** | MMK | `market.*` payments + monthly export to the owner's accounting | Cash in from voucher agents / PSP, refunds out, tax |

The points ledger has **no currency column**: every amount is points. Posting MMK into `ledger.postings` is a data-integrity incident (RB-11). Cash and points meet only in reporting: bundles define the MMK-per-point rate that converts consumed points into MMK revenue at month end (§9).

### 1.2 Chart of accounts (points ledger)

| Account | Kind | Normal balance | Meaning |
|---|---|---|---|
| `business:<id>:wallet` | liability | negative (we owe the business points) | Spendable balance |
| `platform:issuance` | contra | positive | Points created (offset to wallets) |
| `platform:revenue:boost` | revenue | negative | Points consumed for boosts |
| `platform:refund` | expense | positive | Points returned to wallets |
| `platform:breakage` | revenue | negative | Expired/adjusted points |
| `platform:adjust` | clearing | either | Manual corrections (audited) |

Sign convention inherited from Part 03: each entry's postings sum to zero; a wallet balance is the sum of its postings and must never go below zero (`allow_negative=false`), while platform contra/revenue accounts may be negative.

Worked examples:

```text
Top-up 500 PTS:
  business:<id>:wallet      +500
  platform:issuance         -500        sum 0

Boost 50 PTS:
  business:<id>:wallet       -50
  platform:revenue:boost     +50        sum 0

Refund that boost:
  platform:revenue:boost     -50
  business:<id>:wallet       +50        sum 0

Expire 12 PTS (policy job):
  business:<id>:wallet       -12
  platform:breakage          +12        sum 0
```

---

## 2. Product catalog and pricing

### 2.1 Bundles

Seeded in `market.points_products` (Part 03 §014):

| SKU | Points | Price (MMK) | MMK / point | Effective boost price (50 PTS) |
|---|---|---|---|---|
| `pts_100` | 100 | 5,000 | 50.0 | 2,500 MMK |
| `pts_300` | 300 | 13,500 | 45.0 | 2,250 MMK |
| `pts_1000` | 1,000 | 40,000 | 40.0 | 2,000 MMK |

Rules:

- Prices are stored as integer MMK; no floats anywhere in money paths.
- The bundle table is the only source of price. The mobile app renders whatever `pointsProducts { sku points priceMmk }` returns; it cannot compute a discount itself.
- Changing a price is a new row with `active_from`; existing orders keep the price captured at order creation (`points_orders.amount_mmk`, `points_orders.points`), so history never mutates.
- Minimum purchase is one bundle. No custom amounts in v1 (custom amounts invite rounding disputes and voucher fraud).

### 2.2 Reach pricing

`cost = reach_tenths_km` points, i.e. 1 point per 100 m of configured reach, equivalent to the prototype's `round(km × 10)`:

| Reach | Tenths | Cost (PTS) | Example township radius |
|---|---|---|---|
| 0.4 km | 4 | 4 | Single street / market cluster |
| 0.8 km | 8 | 8 | Neighbourhood |
| 1.5 km | 15 | 15 | Ward-level |

Reach is **business-configured**, not GPS-derived (Part 03 §township privacy). Only these three values are allowed; the server rejects anything else. The price shown in the composer (`PriceQuote`), the button label, and the deducted amount must be the same integer produced by one function:

```go
// single source of truth; no other code may compute a cost
func CostPoints(reachTenthsKm int) (int, error) {
    switch reachTenthsKm {
    case 4, 8, 15:
        return reachTenthsKm, nil
    }
    return 0, ErrInvalidReach
}
```

### 2.3 Boost and verification prices

| Item | Price | Notes |
|---|---|---|
| Boost | 50 PTS | 3 days pinned in Nearby within the business township; one active boost per post |
| Verification | 10,000 MMK | One-time, manual review, no points involved, no renewal in v1 |

Boost price lives in `ops.remote_config` key `pricing.boost_points` so it can change without an app release, but the client always reads it from `PriceQuote`. Verification price is a constant in `market` config and appears on the receipt.

### 2.4 Illustrative economics

At the 1,000-point bundle (40 MMK/pt):

- A 1.5 km post costs 15 PTS = 600 MMK.
- A 3-day boost costs 50 PTS = 2,000 MMK.
- If a 1.5 km post averages 1,500 impressions, the implied CPM is ~400 MMK — competitive for a hyperlocal audience, but this must be **measured** (Part 12) before it is used in sales material. Until measured, quote reach in kilometres, not impressions.

Infrastructure cost per business post is negligible (a row insert plus feed query); the dominant cost is moderation and support. Margin is therefore high on points and should be protected by fraud controls (§10), not by cutting the bundle price.

---

## 3. Data model additions (migration 021)

Part 03 defined `market.points_products`, `points_orders`, `businesses`, `business_verifications`, `boosts`, and the whole `ledger` schema. Monetization at launch also needs vouchers, payment events, receipts, and wallet-level views. Add them in one expand-only migration.

```sql
-- 021_monetization.sql   (expand-only; safe to roll back code)
begin;

-- Voucher batches: an agent buys N codes for cash; codes are credited on redemption.
create table market.voucher_batches (
  id              uuid primary key default gen_random_uuid(),
  batch_code      text not null unique,              -- human reference, e.g. VB-2026-12-001
  points_per_code integer not null check (points_per_code > 0),
  code_count      integer not null check (code_count between 1 and 10000),
  unit_price_mmk  integer not null check (unit_price_mmk > 0),
  total_mmk       integer generated always as (code_count * unit_price_mmk) stored,
  agent_name      text not null,
  sold_at         timestamptz,                        -- cash received from the agent
  sold_by_staff   uuid references identity.staff(id),
  expires_at      timestamptz not null,
  created_at      timestamptz not null default now()
);

create table market.vouchers (
  id           uuid primary key default gen_random_uuid(),
  batch_id     uuid not null references market.voucher_batches(id),
  code_hash    bytea not null unique,                 -- sha256 of normalized code
  code_last4   text not null,                         -- for support lookup only
  points       integer not null check (points > 0),
  status       text not null default 'active'
               check (status in ('active','redeemed','void','expired')),
  redeemed_by  uuid references identity.users(id),
  redeemed_at  timestamptz,
  expires_at   timestamptz not null,
  created_at   timestamptz not null default now(),
  check ((status = 'redeemed') = (redeemed_at is not null))
);
create index vouchers_batch_idx on market.vouchers (batch_id);

-- Payment events: one row per provider webhook / manual settlement, for audit + replay safety.
create table market.payment_events (
  id             uuid primary key default gen_random_uuid(),
  order_id       uuid references market.points_orders(id),
  provider       text not null check (provider in ('manual','kpay','wavepay','2c2p','stripe')),
  provider_event text,                                -- provider's event id (unique per provider)
  kind           text not null check (kind in ('paid','failed','refunded','chargeback')),
  amount_mmk     integer not null,
  raw_ref        text,                                -- provider reference, never card data
  received_at    timestamptz not null default now(),
  unique (provider, provider_event)
);

-- Receipts: immutable, sequential per fiscal year, for businesses.
create table market.receipts (
  id            uuid primary key default gen_random_uuid(),
  fiscal_year   integer not null,
  seq           bigint not null,
  order_id      uuid references market.points_orders(id),
  verification_id uuid references market.business_verifications(id),
  business_id   uuid not null references market.businesses(id),
  description   text not null,
  amount_mmk    integer not null check (amount_mmk > 0),
  issued_at     timestamptz not null default now(),
  unique (fiscal_year, seq),
  check ((order_id is null) <> (verification_id is null))
);

-- Wallet convenience view (balances cache is authoritative-fast; postings are truth).
create or replace view market.business_wallets as
select b.id as business_id, b.owner_user_id, b.name,
       coalesce(bal.balance, 0) as balance
from market.businesses b
left join ledger.accounts a
       on a.owner_type = 'business' and a.owner_id = b.id and a.kind = 'wallet'
left join ledger.balances bal on bal.account_id = a.id;

-- Guard: vouchers cannot be deleted, only voided.
create or replace function market.guard_voucher_delete() returns trigger
language plpgsql as $$
begin
  raise exception 'vouchers are immutable; set status=void instead';
end $$;
create trigger vouchers_no_delete before delete on market.vouchers
  for each row execute function market.guard_voucher_delete();

commit;
```

Notes:

- `code_hash` is `sha256` of the normalized code (uppercase, dashes stripped). The plaintext code exists only in the generated PDF/CSV handed to the agent and is never stored.
- `payment_events.provider_event` is unique per provider, which makes webhook processing idempotent at the database level (double insert = `ON CONFLICT DO NOTHING`).
- Receipt sequence allocation is in §9.4; never guess a number client-side.

---

## 4. Manual voucher top-up (launch path)

At launch there is no PSP integration (Part 01 decision D-005: manual settlement). Business owners buy points by:

1. Tapping **Contact Nexus to buy Points** in the composer (a deep link to the owner's Viber/Telegram/phone, plus the SKU list).
2. Paying cash or a local wallet transfer to the owner.
3. Receiving a **voucher code** from the owner or an agent.
4. Redeeming the code in-app under **Business → Points → Redeem code**.

### 4.1 Batch generation (owner-run, offline)

A small CLI in the backend repo (`cmd/vouchers`) generates a batch, prints a CSV/PDF, and inserts hashed rows. It must run inside a transaction and be idempotent on `batch_code`.

```bash
# Owner-run. Generates 200 codes of 300 PTS each, expiring in 12 months.
./nexus vouchers create \
  --batch VB-2026-12-001 \
  --points 300 --count 200 \
  --unit-price-mmk 13500 \
  --agent "Golden Goal Retail" \
  --expires 2027-12-31 \
  --out /root/vouchers/VB-2026-12-001.csv
```

Implementation sketch (Go), showing the security-critical parts:

```go
// imports: crypto/rand, math/big
const codeAlphabet = "0123456789ABCDEFGHJKMNPQRSTVWXYZ" // Crockford base32, 32 symbols

func newCode() (string, error) { // 16 symbols = 80 bits of entropy
    out := make([]byte, 0, 19) // "NX-" + 16 symbols + 3 dashes
    out = append(out, 'N', 'X', '-')
    for i := 0; i < 16; i++ {
        if i > 0 && i%4 == 0 {
            out = append(out, '-')
        }
        // crypto/rand.Int is uniform over [0,32); no modulo bias exists here.
        n, err := rand.Int(rand.Reader, big.NewInt(int64(len(codeAlphabet))))
        if err != nil {
            return "", err
        }
        out = append(out, codeAlphabet[n.Int64()])
    }
    return string(out), nil
}

func hashCode(raw string) []byte {
    n := strings.ToUpper(strings.ReplaceAll(strings.TrimSpace(raw), "-", ""))
    sum := sha256.Sum256([]byte("nexus-voucher:v1:" + n)) // domain-separated
    return sum[:]
}
```

Insert loop uses `INSERT … ON CONFLICT (code_hash) DO NOTHING`, retries on collision (probability ≈ 0 at 80 bits), and writes `code_last4`. The CSV columns: `code,points,expires_at,batch_code`.

**Handling the CSV:** it is the only copy of the plaintext codes. Store it in the owner's password manager / encrypted drive, hand a printed sheet to the agent, and delete the temp file after delivery (`shred -u`). Treat it as cash.

### 4.2 Redemption (server transaction)

GraphQL mutation `redeemVoucher(code: String!): RedeemVoucherPayload`. Properties: authenticated, rate-limited (5 attempts / 10 min per user, 20 / hour per device), single-use, idempotent per voucher.

```sql
-- inside one transaction, after normalizing + hashing $1
select v.id, v.points, v.status, v.expires_at, b.id as batch_id
from market.vouchers v join market.voucher_batches b on b.id = v.batch_id
where v.code_hash = $1
for update of v;

-- reject if: not found (generic error), status <> 'active', expires_at < now(),
-- or the user's business is suspended.

insert into ledger.journal_entries (id, idempotency_key, kind, memo, created_at)
values (gen_random_uuid(), 'voucher:'||$voucher_id, 'topup', 'voucher redemption', now())
returning id;
-- postings:
--   business wallet +points
--   platform:issuance -points

update market.vouchers
set status='redeemed', redeemed_by=$user_id, redeemed_at=now()
where id=$voucher_id;

insert into ops.audit_log(actor_type, actor_id, action, subject_type, subject_id, detail)
values ('user', $user_id, 'voucher.redeem', 'voucher', $voucher_id,
        jsonb_build_object('points', $points, 'batch', $batch_id));
```

Error semantics (Part 05 error codes): unknown, used, expired, and void all return the **same** user-facing message ("This code is not valid or has already been used.") with different audit detail. Distinguishing them to the caller helps code-spraying attackers.

### 4.3 Agent settlement

Each batch has `unit_price_mmk × code_count` as `total_mmk`. When the agent pays:

1. Owner records `sold_at` and `sold_by_staff` (dashboard → Business → Vouchers → *Mark batch sold*).
2. Cash is received outside the system (bank transfer or cash); the dashboard shows an expected-vs-received line per batch.
3. Unredeemed vouchers remain a **voucher liability** until they expire. At expiry, a job flips `active → expired`; no points were ever issued, so no ledger entry is needed — only the liability report changes.

Agent risk: a batch is only marked sold when cash is confirmed. Never issue a replacement batch for "lost" codes without voiding the old batch first (both actions audited).

### 4.4 Voucher lifecycle

```text
created(active) ──redeem──▶ redeemed
      │
      ├──expire (job at expires_at)──▶ expired
      └──void (owner, with reason)───▶ void
```

No transition out of `redeemed`. A mistaken redemption is corrected by a compensating wallet adjustment (§8), never by un-redeeming.

---

## 5. PSP integration path (post-launch)

When volume justifies a gateway (KPay / WavePay / 2C2P / Stripe), the manual path stays as fallback. The integration is a provider adapter behind one interface; nothing above the adapter changes.

### 5.1 Domain flow

```text
createTopUp(sku) ─▶ order(pending) ─▶ provider intent ─▶ user pays
                                             │
                     webhook(verified) ──────┴─▶ payment_event(paid)
                                             │
                              fulfill(order) ─┴─▶ ledger posting (idempotent)
                                             │
                              receipt + push + order(paid)
```

### 5.2 Adapter interface

```go
type PaymentProvider interface {
    Name() string
    // CreateIntent returns a redirect URL (or app deep link) and the provider reference.
    CreateIntent(ctx context.Context, o Order) (redirectURL, providerRef string, err error)
    // VerifyWebhook authenticates the request (signature/HMAC/mTLS) and returns a typed event.
    // It must return an error for any request it cannot authenticate; never trust unsigned input.
    VerifyWebhook(r *http.Request, body []byte) (Event, error)
    Refund(ctx context.Context, providerRef string, amountMMK int, reason string) (RefundResult, error)
}

type Event struct {
    ProviderEventID string // idempotency key
    Kind            string // paid | failed | refunded | chargeback
    ProviderRef     string
    AmountMMK       int
    Raw             []byte // stored as raw_ref, never contains card data
}
```

### 5.3 Webhook handler requirements

1. Read the raw body **before** JSON parsing; verify the signature over the exact bytes.
2. Look up the order by `providerRef`; if unknown, return 200 and alert (do not 500 — providers retry storms).
3. Insert `market.payment_events` with `ON CONFLICT (provider, provider_event) DO NOTHING`; if the insert affected 0 rows, acknowledge and stop (already processed).
4. Fulfil in the same transaction as the event insert: order → `paid`, ledger posting with key `order:<id>`, receipt, outbox event for push. If the ledger posting already exists (key conflict), treat as success.
5. Respond 2xx only after commit. On failure, respond 5xx so the provider retries; the event row and fulfilment must be atomic to avoid "paid but not credited".

### 5.4 Settlement reconciliation

Providers send a daily settlement file. The reconciliation job compares:

```sql
-- orders marked paid with no matching provider event today
select o.id, o.amount_mmk
from market.points_orders o
where o.status = 'paid' and o.paid_at::date = current_date
  and not exists (select 1 from market.payment_events e
                  where e.order_id = o.id and e.kind = 'paid');

-- provider events with no order
select e.id, e.provider, e.provider_event, e.amount_mmk
from market.payment_events e
where e.order_id is null and e.received_at::date = current_date;
```

Any non-empty result is a ticket, not an automatic fix. Mismatches are resolved manually with an audit trail (RB-12).

---

## 6. Boost purchase

Boost is a points spend plus a placement entitlement.

**Rules**

- One active boost per post; buying a second extends from the current expiry (stacking allowed up to 30 days total).
- Boost applies only within the business's township; it pins the post in Nearby (Part 03 view ordering), never in For You.
- Boost on a removed/quarantined post is refunded automatically (policy, §8).
- Price read from remote config, captured on the boost row.

**Transaction**

```sql
begin;
-- lock the wallet and the business
select id from market.businesses where id=$biz for update;
select account_id, balance from ledger.balances
 where account_id=$wallet for update;            -- or lock via account row

-- guard: balance >= $cost
insert into ledger.journal_entries (id, idempotency_key, kind, memo)
values (gen_random_uuid(), 'boost:'||$boost_id, 'spend', 'post boost')
returning id;
-- postings: wallet -cost, platform:revenue:boost +cost

insert into market.boosts (id, post_id, business_id, township_id,
                           starts_at, ends_at, cost_points, status, created_at)
values ($boost_id, $post_id, $biz, $township, now(),
        now() + interval '3 days', $cost, 'active', now());
commit;
```

Idempotency key is generated client-side per purchase attempt (Part 05) and stored on the mutation; a duplicate submit returns the original boost.

**Expiry:** a job flips `active → expired` at `ends_at`; feed queries filter on `status='active' and ends_at > now()`, so expiry is correct even if the job is late.

**Refund on moderation removal:** the moderation action inserts an outbox event `boost.refund`; the worker posts the compensating entry once (`boost-refund:<boost_id>`), so a double action cannot double-refund.

---

## 7. Business verification

Verification is MMK revenue, not points.

**Flow**

1. Business submits: legal/trade name, township, category, contact phone, and 1–3 evidence images (business registration, signage photo, or utility bill). Stored in R2 under a private prefix; access only via short-lived signed URLs in the dashboard.
2. Owner reviews in the dashboard (Part 07 → Verification). Decision: approve / reject with reason / request more info.
3. On approval: `market.businesses.verified_at = now()`, `market.business_verifications` row with `decided_by`, `decided_at`, `payment_ref`, `amount_mmk = 10000`, and a receipt (§9.4). A `VERIFIED` badge appears on the business page and posts.
4. Payment is collected by the same manual channels as points (cash / transfer) and recorded with a reference. Verification is not blocked on payment receipt for trusted businesses, but the badge is only granted once payment is recorded (config: `verification.require_payment = true`).

**Rejection / revocation:** rejection is not charged if payment was not taken; if already paid, issue a cash refund (owner-run) and record it in `payment_events(kind='refunded')`. Revocation (fraud found later) removes the badge; fees are not refunded unless the fraud was ours.

**Evidence retention:** verification images are retained while the business is active plus 12 months, then purged, except where a legal hold applies.

---

## 8. Refunds, adjustments, and expirations

### 8.1 Policy matrix

| Case | Refund | Mechanism |
|---|---|---|
| Boost not delivered (post removed/quarantined by us) | Full 50 PTS | Automatic compensating entry |
| Boost not delivered (business deleted the post) | None | — |
| Duplicate charge (same post, two entries) | One charge | RB-13: hide duplicate + adjust |
| Voucher already used by someone else (fraud) | Case-by-case | Owner decision, points adjustment if we are at fault |
| Verification rejected before payment | No charge | — |
| Verification paid then rejected | Cash refund | `payment_events(refunded)` + owner transfer |
| Goodwill | Up to owner's discretion | `ops.adjust_points` with reason + dual control above threshold |

### 8.2 Adjustments

All manual point changes go through one SECURITY DEFINER function (Part 07 §`ops.adjust_points`) which enforces: actor is staff, reason is non-empty, amount is non-zero, a compensating entry is written, and an audit row is created. Above a threshold (default 500 PTS or 50,000 MMK equivalent), a second staff approval is required via `ops.approvals` (dual control). At single-owner MVP the owner is both approver and operator for amounts under the threshold, and the audit trail is the control.

Never `UPDATE ledger.balances` directly. A direct balance edit is an incident (RB-11).

### 8.3 Expiration and breakage

Points expire **24 months after the last wallet activity** (activity = top-up, spend, or refund). Policy is in `ops.remote_config` and shown in the points panel. A monthly job:

```sql
-- find wallets idle > 24 months with positive balance
select a.id, b.balance
from ledger.accounts a join ledger.balances b on b.account_id = a.id
where a.owner_type='business' and a.kind='wallet' and b.balance > 0
  and not exists (select 1 from ledger.postings p
                  where p.account_id=a.id and p.created_at > now()-interval '24 months');
```

For each, post `wallet -balance`, `platform:breakage +balance` with key `expire:<account>:<yyyy-mm>`, and notify the business 30 days before. Expiry is not applied to wallets with an open support ticket or legal hold.

---

## 9. Accounting, receipts, and month-end close

### 9.1 What revenue is recognized when

| Event | Cash book (MMK) | Points ledger (PTS) | Revenue recognized |
|---|---|---|---|
| Voucher batch sold to agent | +cash | none | none (voucher liability) |
| Voucher redeemed | none | +wallet | none (points liability) |
| Points spent (boost/post) | none | wallet → revenue account | **yes**, at consumption |
| Points expired | none | wallet → breakage | yes (breakage) |
| Verification paid | +cash | none | yes, on approval |
| Refund | −cash or −wallet | compensating entry | reversal |

Revenue is recognized **on consumption**, not on sale. Cash received for unredeemed vouchers or unspent points is a liability (deferred revenue), which is the correct treatment and also the honest one: the business has not yet received the service.

### 9.2 Translating points revenue to MMK

Points are sold at different rates, so a consumed point has no single MMK value. Use the **weighted average selling price (WASP)** of points issued in the trailing 12 months:

```sql
-- WASP: total MMK received for points / total points issued, trailing 12 months
with issued as (
  select sum(o.points) pts, sum(o.amount_mmk) mmk
  from market.points_orders o
  where o.status='paid' and o.paid_at >= now()-interval '12 months'
)
select round(mmk::numeric / nullif(pts,0), 2) as mmk_per_point from issued;
```

Month-end revenue = points consumed × WASP, split by `platform:revenue:boost` and other revenue accounts. Publish the WASP and the calculation in the monthly close file so the number is reproducible.

### 9.3 Daily and monthly reconciliation

Daily (automated, alert on failure):

```sql
-- 1. every entry balances (must be empty)
select je.id from ledger.journal_entries je
join ledger.postings p on p.entry_id=je.id
group by je.id having sum(p.amount) <> 0;

-- 2. wallet cache matches postings (must be empty)
with calc as (select account_id, sum(amount) s from ledger.postings group by 1)
select b.account_id, b.balance, c.s
from ledger.balances b join calc c using (account_id)
where b.balance <> c.s;

-- 3. paid orders without fulfilment (ticket)
select o.id from market.points_orders o
where o.status='paid'
  and not exists (select 1 from ledger.journal_entries je
                  where je.idempotency_key = 'order:'||o.id);

-- 4. redeemed vouchers without a ledger entry (ticket)
select v.id from market.vouchers v
where v.status='redeemed'
  and not exists (select 1 from ledger.journal_entries je
                  where je.idempotency_key = 'voucher:'||v.id);
```

Monthly close (first business day, ~2 hours):

1. Run the four checks above; resolve every row before closing.
2. Export the ledger summary by account kind:

```sql
select a.kind, a.owner_type, sum(p.amount) total
from ledger.postings p join ledger.accounts a on a.id=p.account_id
where p.created_at >= date_trunc('month', now()-interval '1 month')
  and p.created_at <  date_trunc('month', now())
group by 1,2 order by 1,2;
```

3. Compute WASP (§9.2); multiply consumed points by WASP; reconcile against cash received minus change in liabilities:

```text
cash_in(month) = vouchers_sold + verifications_paid + psp_paid
Δpoints_liability = points_issued − points_consumed − points_expired
Δvoucher_liability = vouchers_sold − vouchers_redeemed − vouchers_expired
revenue_check = points_consumed×WASP + verifications + breakage×WASP
cash_basis_check = cash_in − Δpoints_liability×WASP − Δvoucher_liability×WASP
```

The two should agree within rounding; a gap is a reconciliation ticket, not an adjustment.

4. Freeze the month: no backdated adjustments after close except with a dated note in the next month's file.
5. Archive `docs/finance/2026-12-close.md` with: cash in by channel, points issued/consumed/expired, WASP, revenue by stream, liability balances, refunds, top 10 businesses by spend, exceptions.

### 9.4 Receipts

Receipts are generated automatically for paid points orders and verification fees.

Numbering: `NX-<fiscal_year>-<seq>`, sequence per fiscal year, allocated inside the payment transaction with `select nextval('market.receipt_seq_2026')` (create one sequence per year, or a single sequence and format with the year). The receipt row is immutable; a voided receipt gets a `voided_at` and a replacement number, never a deleted row.

Receipt content: Nexus business name and address, receipt number, date, business name and township, description ("Nexus Points — 300 PTS" or "Business verification"), amount MMK, payment channel, and a note that the document is a payment receipt, not a tax invoice unless the tax registration is in place. **Tax treatment (commercial tax, withholding) must be confirmed by a local accountant before publishing receipts at scale; this guide does not provide tax advice.**

---

## 10. Fraud and abuse controls

| Risk | Control |
|---|---|
| Voucher code brute force | 80-bit codes, hashed at rest, 5 attempts/10 min/user, generic error, alert at 20 failed attempts/hour/device |
| Voucher resale/laundering | Codes are single-use and tied to a business wallet; unusual redemption velocity (e.g., 10 batches to one new business in a day) triggers review |
| Agent fraud (sells codes, doesn't pay) | Batch marked sold only on confirmed cash; dashboard expected-vs-received; new agents start with small batches |
| Refund abuse | Refunds only via adjustments with reason + audit; repeated refunds on one business flagged |
| Boost double-spend race | `FOR UPDATE` on wallet + idempotency key; invariant test hammers concurrent spends (Part 03 tests) |
| Chargebacks (PSP era) | Webhook `chargeback` freezes the wallet (negative balance not allowed → freeze spend), support ticket, evidence pack |
| Promo/abuse of verification | Evidence images reviewed; badge revoked on fraud; fee refund policy per §8 |
| Staff misuse | Dual control above threshold; every adjustment audited; monthly review of adjustments by owner |

Additional invariants enforced in code and tested in CI:

1. `sum(postings) = 0` per entry (DB constraint trigger, deferred).
2. Wallet balance never negative (trigger + `allow_negative=false`).
3. Every money mutation carries an idempotency key; replay returns the same result.
4. Client-submitted prices are ignored; server recomputes.
5. Business posts never appear in For You (feed view + insert-time guard).

---

## 11. Metrics for the money side

Emitted as counters/gauges (Part 09) and surfaced in the dashboard (Part 07):

| Metric | Definition | Why |
|---|---|---|
| `points_sold_total` | Sum of points issued (paid orders) | Top of funnel |
| `points_consumed_total` | Points spent | Actual usage |
| `points_liability` | Sum of positive wallet balances | Balance-sheet exposure |
| `voucher_liability_mmk` | Unsold batch value + unredeemed codes | Cash risk |
| `boost_attach_rate` | Boosts / business posts | Monetization depth |
| `business_arpu` | MMK per paying business per month | Health |
| `topup_conversion` | Paid orders / composer "Contact Nexus" taps | Funnel |
| `refund_rate` | Refunds / charges | Quality |
| `breakage_rate` | Expired / issued | Policy check |

Review monthly with the close; a rising liability with flat consumption means businesses are buying but not spending — investigate reach or pricing, not sales.

---

## 12. Runbook cross-references

| Situation | Runbook |
|---|---|
| Ledger imbalance / cache drift | RB-11 |
| Paid order not credited | RB-12 |
| Duplicate post / double charge | RB-13 |
| Voucher batch dispute | §4.3 + audit; void batch and reissue only after cash reconciliation |
| PSP webhook storm / signature failures | §5.3; check provider status page, do not disable verification |
| Suspected agent fraud | Freeze batch (`status='void'` on unredeemed codes), preserve audit, owner decision |

---

## 13. Definition of done

1. Migration 021 applied; voucher, receipt, payment-event tables exist; immutability triggers tested.
2. Voucher CLI generates a batch, redeems end-to-end, and rejects reuse/expiry/void with the same user-facing error.
3. A concurrent double-spend test (two boosts at once, one wallet balance) results in exactly one success and one clean failure.
4. Reconciliation queries return empty on a seeded dataset that includes a deliberate duplicate and a deliberate miss; the checks catch both.
5. A month-end close has been executed once on staging data, producing `docs/finance/<month>-close.md` with WASP and liability balances.
6. Receipts render correctly with sequential numbers and are immutable.
7. Dashboard shows wallet, orders, batches, adjustments, and the four reconciliation checks, with RB-11/12/13 linked.

Evidence: `docs/production-guide/evidence/monetization.md` with the test run IDs, the close file path, and the migration version.
