# Part 12 — Analytics, KPIs & Growth Instrumentation

Version: 1.0 · Date: 2026-12-05
Depends on: Part 01 (product invariants, growth features), Part 04 (server event emission points), Part 07 (dashboard), Part 08 (privacy rules).
Owner: product owner + backend lead.

This part defines what is measured, how events are emitted and stored without violating the township-level privacy rule, the exact SQL for every KPI the team will quote, and the experiment framework used to change the product without guessing.

> **Privacy does not get an exception for analytics.** No post text, message text, photo content, precise location, email, or phone number is ever an analytics property. User identity is a pseudonymous UUID; aggregate reports are suppressed below a threshold of 20 distinct users. If a metric cannot be computed within these rules, the metric does not exist.

---

## 1. Measurement principles

1. **First-party, server-authoritative.** Product actions are recorded by the backend at the moment of the state change, not by the client claiming it happened. Client-side events exist only for pure UI facts the server cannot see (e.g., composer opened, onboarding step viewed), and they are schema-validated.
2. **One event = one user action or one system outcome**, named `object_action` in the past tense (`post_created`, `boost_purchased`). No generic `click` events.
3. **Event schema is a contract.** Every event and property is registered in the catalog (`docs/analytics/events.md` + the allowlist in code). Unknown events/properties are rejected in staging and dropped with a counter in production.
4. **Pseudonymous by construction.** `user_id` is an internal UUID. There is no `email`, `phone`, `custom_id`, `display_name`, `post_text`, `message_text`, `media_url`, `lat`, `lng`, `ip`, or `user_agent` in the event payload.
5. **Township, not coordinates.** Location context is `township_id` (a small FK), because the product only stores township anyway. A township with fewer than 20 active users is suppressed in reports.
6. **Metrics are defined once.** Each KPI in §6 has one canonical SQL definition; no team member recomputes it in a spreadsheet differently.
7. **Retention is explicit.** Raw events 90 days hot, 24 months cold (Parquet on R2), then deleted. Rollups (no user-level rows) kept 36 months.

---

## 2. Storage architecture

```text
app servers ──(batched, allowlisted)──▶ analytics.events (Postgres, partitioned by day)
                                              │
                         ┌────────────────────┼─────────────────────┐
                         ▼                    ▼                     ▼
                 nightly rollups         dashboard queries     monthly export
              analytics.daily_metrics   (owner dashboard)     Parquet → R2
```

Why Postgres first: at launch volumes (tens of thousands of events/day) a partitioned table with daily rollups is operationally simpler than adding an analytics stack, keeps data in one place with one backup, and enforces the privacy rules with the same grants as everything else. When daily volume or query latency outgrows it (trigger: >20M events/month or rollup build >10 min), export to ClickHouse/BigQuery behind the same event names; no client change.

### 2.1 Schema (migration 022)

```sql
-- 022_analytics.sql
begin;

create schema if not exists analytics;

-- One row per event. Partitioned by day; no text content, no PII.
create table analytics.events (
  id            bigint generated always as identity,
  occurred_at   timestamptz not null,
  name          text not null,
  user_id       uuid,                       -- null for anonymous pre-auth events
  session_id    uuid,                       -- app session (rotating, not device id)
  platform      text not null check (platform in ('android','ios','web','server')),
  app_version   text,
  props         jsonb not null default '{}'::jsonb,
  primary key (id, occurred_at)
) partition by range (occurred_at);

-- Create partitions ahead of time (job creates next 7 days nightly).
create table analytics.events_2026_12_05 partition of analytics.events
  for values from ('2026-12-05') to ('2026-12-06');

create index events_name_time_idx on analytics.events (name, occurred_at);
create index events_user_time_idx on analytics.events (user_id, occurred_at)
  where user_id is not null;

-- Daily rollups (no user-level rows; safe to keep longer).
create table analytics.daily_metrics (
  day            date not null,
  metric         text not null,
  dimension      text not null default '',   -- e.g. 'platform=android', 'township=<id>'
  value          numeric not null,
  computed_at    timestamptz not null default now(),
  primary key (day, metric, dimension)
);

-- Experiment assignments (one row per user per experiment, stable).
create table analytics.experiment_assignments (
  experiment   text not null,
  user_id      uuid not null,
  variant      text not null,
  assigned_at  timestamptz not null default now(),
  primary key (experiment, user_id)
);

-- Write access only for the app role; read for analytics role; no updates/deletes by app.
grant usage on schema analytics to nexus_app, nexus_owner;
grant insert on analytics.events to nexus_app;
grant select on all tables in schema analytics to nexus_owner;
revoke update, delete on analytics.events from nexus_app;

-- Privacy guard: reject obviously identifying property keys at the database boundary.
create or replace function analytics.reject_pii() returns trigger
language plpgsql as $$
declare k text;
begin
  for k in select jsonb_object_keys(new.props) loop
    if k ~* '^(email|phone|msisdn|lat|lng|latitude|longitude|gps|address|post_text|message|media_url|url|ip|user_agent|name|custom_id)$' then
      raise exception 'analytics: forbidden property %', k;
    end if;
  end loop;
  return new;
end $$;
create trigger events_no_pii before insert on analytics.events
  for each row execute function analytics.reject_pii();

commit;
```

The trigger is a backstop, not the primary control: the application validates against the allowlist before insert (fast, with good errors), and the trigger catches mistakes.

### 2.2 Retention and partitioning job

Nightly worker job (`analytics_maintenance`):

1. Create partitions for `today + 1 … today + 7` (idempotent `create table if not exists`).
2. Detach and drop partitions older than **90 days** after exporting them to R2 as Parquet (`analytics/YYYY/MM/DD.parquet`, server-side encrypted).
3. Rebuild `analytics.daily_metrics` for the last 3 days (late events).
4. Create the monthly partial index for the current month if missing.

```sql
-- example: drop a fully exported partition
alter table analytics.events detach partition analytics.events_2026_09_01;
drop table analytics.events_2026_09_01;
```

Cold Parquet is queried only for investigations, never for dashboards. Deleting raw events does not delete rollups, so KPIs remain reproducible.

---

## 3. Event envelope and ingestion

### 3.1 Envelope

```json
{
  "name": "post_created",
  "occurred_at": "2026-12-05T09:14:22.481Z",
  "session_id": "0b2c…",
  "platform": "android",
  "app_version": "1.42.0",
  "props": { "post_kind": "photo", "has_caption": true, "township_id": "…" }
}
```

Server fills `user_id` from the authenticated context. Client-supplied `user_id`, `platform` overrides, and timestamps older than 24h or in the future are rejected.

Transport: GraphQL mutation `trackEvents(events: [AnalyticsEventInput!]!): TrackResult` (max 50 per call, gzip, 1 call per 10s per session). The server enriches, validates, and inserts in one `COPY`/batch insert. Failure is silent to the user (analytics must never break a flow); failures are counted in `nexus_analytics_dropped_total{reason}`.

### 3.2 Server emission

Every state-changing resolver/job emits its event **after commit** via the outbox, so an event is never recorded for a transaction that rolled back:

```go
// part of the same transaction that creates the post
outbox.Add(ctx, tx, "analytics", map[string]any{
    "name": "post_created",
    "user_id": userID, "platform": platform, "app_version": ver,
    "props": map[string]any{"post_kind": kind, "has_caption": caption != "", "township_id": townshipID},
})
```

The worker maps the outbox topic `analytics` to an `analytics.events` insert. This gives at-least-once delivery; the event `id` is not used for dedupe, so a rare duplicate is acceptable for product metrics (and the rollup uses `distinct user_id` where it matters). Financial truth never depends on analytics.

### 3.3 Allowlist

A single Go file is the source of truth for allowed events/properties:

```go
var eventSchema = map[string]map[string]propType{
  "post_created":       {"post_kind": Str, "has_caption": Bool, "township_id": UUID},
  "boost_purchased":    {"cost_points": Int, "reach_tenths_km": Int, "balance_after": Int},
  "voucher_redeemed":   {"points": Int, "batch_age_days": Int},
  "chat_message_sent":  {"kind": Str, "offline": Bool},
  // … full catalog in docs/analytics/events.md
}
```

CI test: every event emitted anywhere in the codebase must appear in the schema and the catalog; every catalog entry must have an owner and a description. A PR that emits an unknown event fails.

---

## 4. Event catalog (v1)

Naming: `object_action`, past tense, snake_case. `props` kept small (≤6 keys). PII column marks what must never appear.

### 4.1 Lifecycle and activation

| Event | When | Properties | Notes |
|---|---|---|---|
| `app_opened` | Cold start | `cold_start` | Client |
| `welcome_viewed` | Welcome screen shown | — | Client |
| `auth_started` | Provider tap | `provider` (google/apple) | Client |
| `auth_completed` | Server exchange success | `provider`, `is_new_user` | Server |
| `auth_failed` | Server exchange failure | `provider`, `reason_code` | Server; reason code only, no message |
| `onboarding_started` | Onboarding screen | — | Client |
| `onboarding_id_check` | ID availability result | `result` (available/taken/error), `attempt_no` | Client; no ID value |
| `onboarding_completed` | Account created | `duration_ms` bucket? no — `seconds_bucket` | Server |
| `home_viewed` | Home shown | `feed_tab` | Client |

### 4.2 Content

| Event | When | Properties |
|---|---|---|
| `composer_opened` | Composer sheet | `entry_point` (fab/prompt/profile), `tier` |
| `post_created` | Normal post committed | `post_kind` (feel/photo/loc), `has_caption`, `township_id` |
| `post_failed` | Commit error | `post_kind`, `error_code` |
| `post_liked` | Like committed | `surface` (for_you/nearby/profile) |
| `post_commented` | Comment committed | `surface` |
| `post_shared` | Share sheet opened | — |
| `post_reported` | Report submitted | `reason_code`, `surface` |
| `post_hidden` | Hide/mute | `action` (hide/mute/block) |

### 4.3 Business and money

| Event | When | Properties |
|---|---|---|
| `business_mode_toggled` | Settings switch | `enabled` |
| `business_composer_opened` | Business tab | `reach_tenths_km` |
| `price_quote_viewed` | Quote rendered | `reach_tenths_km`, `cost_points` |
| `business_post_created` | Post committed | `reach_tenths_km`, `cost_points`, `balance_after` |
| `business_post_failed` | Insufficient points / error | `error_code`, `balance`, `cost` |
| `boost_purchased` | Boost committed | `cost_points`, `balance_after` |
| `topup_cta_tapped` | "Contact Nexus" tap | `sku` (or `none`) |
| `voucher_redeemed` | Redemption success | `points`, `batch_age_days` |
| `voucher_redeem_failed` | Redemption failure | `reason_code` (generic) |
| `verification_submitted` | Evidence submitted | — |
| `verification_decided` | Owner decision | `decision`, `hours_to_decide` |
| `business_page_viewed` | Page opened | `is_verified` |

### 4.4 Chat

| Event | When | Properties |
|---|---|---|
| `chat_opened` | Thread opened | `entry` (inbox/profile) |
| `chat_message_sent` | Message committed | `kind` (text/photo), `offline` |
| `chat_message_failed` | Send failure | `error_code`, `offline` |
| `chat_message_received` | Delivered to client | — (client) |

### 4.5 Growth

| Event | When | Properties |
|---|---|---|
| `invite_shared` | Invite link copied/shared | `channel` (unknown allowed) |
| `referral_signup` | New user with referral code | — (server resolves code→referrer, both UUIDs not stored together in props) |
| `group_created` | Group created | `privacy` |
| `event_interest_toggled` | Interested on/off | `enabled` |
| `nearby_viewed` | Nearby tab | `township_id` |
| `discover_viewed` | Discover tab | `tab` |

### 4.6 Dating (18+ only)

| Event | When | Properties |
|---|---|---|
| `dating_enabled` | Dating turned on | — |
| `dating_like_sent` | Like | — |
| `dating_match_created` | Match | — |
| `dating_opener_sent` | First message | `opener_no` (1–3) |

Dating events are readable only by the owner role and are excluded from any cross-product funnel. No dating event may join to a social event in a report without a documented purpose and the owner's approval.

### 4.7 System and safety

| Event | When | Properties |
|---|---|---|
| `report_created` | Any report | `category`, `priority`, `surface` |
| `moderation_action` | Action taken | `action`, `category`, `hours_to_action` |
| `app_error` | Unhandled client error | `error_code`, `screen` (allowlisted) |
| `push_received` | Client received | `kind` (chat/match/system) |
| `offline_mode_entered` | Connectivity lost | — |

"Surface" and "screen" values are enums from a fixed list; never free text.

---

## 5. KPI tree

```text
NORTH STAR: Weekly Active Posters (WAP) — distinct users who create ≥1 post in 7 days
│
├── Acquisition        signups/day, signup→onboarding completion, cost per install (if paid)
├── Activation         % new users who post or like within 24h; % who open Discover
├── Retention          D1 / D7 / D30 returning users; WAU/MAU ratio
├── Engagement         posts/user/week, likes/post, comments/post, chats started
├── Monetization       paying businesses, boost attach rate, points consumed, business ARPU
├── Virality           invites sent, referral signup share, K-factor
├── Safety             reports per 1k DAU, P1 time to action, repeat-offender rate
└── Quality            crash-free sessions, API error rate, p95 latency, chat freshness
```

WAP is chosen over DAU because Nexus is a posting product for local businesses and community; opening the app without contributing is a weak signal, and WAU smooths weekday/weekend patterns in a market with variable connectivity.

---

## 6. Canonical metric definitions (SQL)

Run against `analytics.events` (hot) or the rollups. All times UTC; "day" means `date_trunc('day', occurred_at at time zone 'UTC')` unless stated. User counts are `count(distinct user_id)`; anonymous events have null `user_id` and are excluded from user metrics.

### 6.1 DAU / WAU / WAP

```sql
-- DAU for a given day
select count(distinct user_id) as dau
from analytics.events
where occurred_at >= date '2026-12-04' and occurred_at < date '2026-12-05'
  and user_id is not null;

-- WAP: posted at least once in a rolling 7-day window
select count(distinct user_id) as wap
from analytics.events
where name = 'post_created'
  and occurred_at >= now() - interval '7 days';
```

### 6.2 Activation (24h)

```sql
-- new users (onboarding_completed) who posted or liked within 24h
with new_users as (
  select user_id, min(occurred_at) as t0
  from analytics.events
  where name = 'onboarding_completed' and occurred_at >= date '2026-11-01'
  group by user_id
),
activated as (
  select distinct n.user_id
  from new_users n
  join analytics.events e
    on e.user_id = n.user_id
   and e.name in ('post_created','post_liked')
   and e.occurred_at between n.t0 and n.t0 + interval '24 hours'
)
select (select count(*) from activated)::numeric
     / nullif((select count(*) from new_users),0) as activation_24h;
```

### 6.3 Retention cohorts

```sql
-- D1 / D7 / D30 retention by weekly signup cohort
with cohorts as (
  select user_id, date_trunc('week', min(occurred_at))::date as cohort_week
  from analytics.events
  where name = 'onboarding_completed'
  group by user_id
),
activity as (
  select distinct user_id, occurred_at::date as day
  from analytics.events where user_id is not null
)
select c.cohort_week,
       count(distinct c.user_id) as cohort_size,
       count(distinct a1.user_id) as d1,
       count(distinct a7.user_id) as d7,
       count(distinct a30.user_id) as d30
from cohorts c
left join activity a1 on a1.user_id = c.user_id and a1.day = c.cohort_week + 1
left join activity a7 on a7.user_id = c.user_id and a7.day = c.cohort_week + 7
left join activity a30 on a30.user_id = c.user_id and a30.day = c.cohort_week + 30
where c.cohort_week >= date '2026-10-01'
group by 1 order by 1;
```

(For production use, weekly cohorts are computed on the week-start date and retention on exactly +7/+30 days; document any deviation in the close note.)

### 6.4 Funnel: business monetization

```sql
-- per business owner cohort: mode on → composer → quote → post → top-up → repeat
with steps as (
  select user_id, name, min(occurred_at) as t
  from analytics.events
  where name in ('business_mode_toggled','business_composer_opened',
                 'price_quote_viewed','business_post_created',
                 'voucher_redeemed','topup_cta_tapped')
  group by user_id, name
)
select
  count(*) filter (where exists (select 1 from steps s2 where s2.user_id=s.user_id and s2.name='business_mode_toggled')) as step1,
  count(*) filter (where exists (select 1 from steps s2 where s2.user_id=s.user_id and s2.name='business_composer_opened')) as step2,
  count(*) filter (where exists (select 1 from steps s2 where s2.user_id=s.user_id and s2.name='price_quote_viewed')) as step3,
  count(*) filter (where exists (select 1 from steps s2 where s2.user_id=s.user_id and s2.name='business_post_created')) as step4
from (select distinct user_id from steps) s;
```

### 6.5 Chat freshness

Realtime metrics come from Prometheus (§Part 09), not analytics:

```promql
histogram_quantile(0.95,
  sum by (le) (rate(nexus_chat_delivery_seconds_bucket[10m])))
```

### 6.6 Safety and quality

```sql
-- reports per 1k DAU
select (select count(*) from analytics.events
        where name='report_created' and occurred_at >= current_date - 1)::numeric * 1000
     / nullif((select count(distinct user_id) from analytics.events
               where occurred_at >= current_date - 1 and occurred_at < current_date), 0);
```

`P1 time-to-action` is computed from `ops.reports` / `ops.moderation_actions` (authoritative), not analytics:

```sql
select percentile_cont(0.9) within group (order by extract(epoch from (m.created_at - r.created_at))/60)
from ops.reports r join ops.moderation_actions m on m.report_id = r.id
where r.priority = 'P1' and r.created_at >= now() - interval '30 days';
```

### 6.7 Township report with k-anonymity

```sql
-- active users per township, suppressed below 20
select township_id, count(distinct user_id) as users
from analytics.events
where name in ('home_viewed','nearby_viewed') and occurred_at >= now() - interval '7 days'
group by 1
having count(distinct user_id) >= 20
order by 2 desc;
```

Any report exposed in the dashboard must apply this `having` clause; a township with <20 users is aggregated into "Other".

---

## 7. Rollups

Nightly job computes `analytics.daily_metrics` for the last 3 days. Dimensions are constrained to a small set to keep the table small: `platform`, `tier`, `township_id` (only when ≥20 users), `app_version_major`.

| Metric name | Definition |
|---|---|
| `dau` | distinct users with any event |
| `wau` | distinct users, rolling 7d (computed at day boundary) |
| `new_users` | onboarding_completed |
| `activation_24h` | ratio (§6.2) |
| `posts` | post_created count |
| `posts_per_poster` | posts / distinct posters |
| `likes` | post_liked count |
| `comments` | post_commented count |
| `chats_started` | distinct chat id with first message |
| `messages_sent` | chat_message_sent |
| `reports` | report_created |
| `p1_reports` | report_created where priority=P1 |
| `business_posts` | business_post_created |
| `boost_purchase_rate` | boosts / business_posts |
| `points_consumed` | sum(cost_points) over business_post_created + boost_purchased |
| `paying_businesses` | distinct business wallets with ≥1 consumption |

The dashboard reads only rollups for charts and falls back to hot events for the last 24h.

---

## 8. Dashboards

### 8.1 Product health (daily)

Four tiles plus a trend: DAU, WAP, D1/D7 retention (latest cohort), posts per poster; trend lines for 30 days; error rate and p95 from Prometheus overlaid. No vanity totals that cannot be acted on.

### 8.2 Business funnel (weekly)

The §6.4 funnel rendered as a horizontal bar with conversion percentages between steps; below it, the top 10 businesses by points consumed (names visible to the owner only) and the boost attach rate trend.

### 8.3 Safety (daily)

Reports per 1k DAU, P1 count, P90 time-to-action, open reports by priority, repeat offenders (users with ≥3 upheld reports in 30 days). This dashboard is owner-only and excluded from the general analytics export.

### 8.4 Growth (weekly)

Signups by source (organic/invite), invite→signup conversion, referral share of new users, K-factor estimate:

```text
K = invites_sent_per_user × invite_acceptance_rate
```

Group creation and event interest counts, noting both are small at launch and should be read as directional.

### 8.5 Quality (continuous)

Crash-free sessions by version, API 5xx ratio, p95 latency, chat p95 delivery, media success. These are alert-backed (§Part 10), and the dashboard exists for context during incidents, not for discovery.

---

## 9. Experimentation

### 9.1 When to experiment

Only when a change is (a) reversible, (b) plausibly affects a metric in the KPI tree, and (c) large enough to detect. Copy changes, bug fixes, and safety changes ship directly — never A/B test safety. Monetization and ranking changes are always tested.

### 9.2 Assignment

Experiments are defined in `analytics.experiments` (name, variants, start/end, owner, primary metric, guardrails) and exposed through `ops.feature_flags`. Assignment is deterministic and sticky:

```go
func Assign(experiment string, userID uuid.UUID) string {
    h := fnv.New64a()
    h.Write([]byte(experiment))
    h.Write(userID[:])
    // 90/10 split for most experiments; configurable weights per experiment
    if h.Sum64()%100 < 10 { return "treatment" }
    return "control"
}
```

The assignment is persisted on first exposure and served in `AppConfig`; the client never computes it. Staff accounts are always `control` and excluded from analysis by flag.

### 9.3 Analysis rules

- Primary metric declared before launch; secondary metrics are exploratory.
- Guardrails: crash-free sessions, report rate, p95 latency, unsubscribe/delete rate. A guardrail breach stops the experiment regardless of the primary metric.
- Minimum runtime 7 days (full weekly cycle) and minimum sample: use a two-proportion test at α=0.05, power 0.8; the required n is computed and recorded in the experiment file before launch. Do not peek-and-stop; check once at the planned horizon.
- Report effect with confidence interval; "no significant difference" is a valid, useful result.
- After the decision, the variant is either shipped to 100% (and the flag removed within one release) or reverted. Flags left on forever are debt and are audited monthly.

### 9.4 Experiment log

`docs/analytics/experiments/EXP-YYYYMM-<slug>.md`:

```markdown
# EXP-2026-12-01 — Bundle price display (per-point vs total)
- Hypothesis: showing MMK/point increases 1,000-pt bundle selection.
- Variants: control (total price), treatment (total + per-point).
- Primary: share of orders ≥300 PTS. Guardrails: refund rate, topup_cta taps.
- Required n: 1,900 exposures per arm. Runtime: 14 days.
- Result: +6.1% (95% CI 1.2–11.0). Guardrails flat. Ship treatment.
- Follow-up: remove flag in v1.44.
```

---

## 10. Growth loops and instrumentation

| Loop | Mechanism | Events | Success metric |
|---|---|---|---|
| Invite | Profile → Share invite link; code attributes signup | `invite_shared`, `referral_signup` | invite acceptance rate ≥ 15%; K ≥ 0.2 |
| Content | Local posts create reasons to return | `post_created`, `home_viewed` | WAP/WAU ≥ 25% |
| Business | Verified businesses post for reach; reach drives word of mouth | `business_post_created`, `business_page_viewed` | paying businesses month 2 retention ≥ 60% |
| Groups/events | Township-scoped groups pull members back on event days | `group_created`, `event_interest_toggled` | event-day DAU uplift ≥ 15% in that township |

Referral attribution is server-side: the code maps to the referrer UUID, and the new user row stores `referred_by` once. Do not put the referrer UUID into analytics props; the join is done in controlled SQL for the growth report only.

---

## 11. Governance

**Catalog:** `docs/analytics/events.md` lists every event: name, description, owner, properties with types, when emitted, and PII status. It is generated/validated against the Go allowlist in CI; drift fails the build.

**Change process:** adding an event requires a PR touching the allowlist and catalog; renaming is forbidden (add new, deprecate old with an end date and a dashboard migration); removing requires the owner's sign-off and a 30-day deprecation window with a counter.

**Access:** `nexus_owner` reads analytics; `nexus_app` inserts only; staff dashboard roles see aggregated views per RBAC (Part 07). Raw event export is owner-only and logged.

**Privacy review:** any new property is reviewed against the forbidden-key list and the township rule before merge. Quarterly, run a query for suspicious keys and remove any event that collects more than it needs.

**QA:** a CI test seeds a fixed event fixture and asserts each canonical KPI SQL returns the expected number. Dashboard queries are versioned in `docs/analytics/queries/` so a number can always be traced to the SQL that produced it.

---

## 12. What we deliberately do not measure

- Individual user behavior for advertising or resale. There is no third-party ad SDK and no data sale.
- Message or post content, even "anonymized". Content analysis is limited to moderation (Part 08), under different access controls.
- Precise location at any granularity. Township only, and suppressed below 20 users.
- Dating activity joined to social identity in any report.
- Cross-app tracking or device fingerprinting beyond the fraud controls already defined in Part 08.

---

## 13. Definition of done

1. Migration 022 applied; partitions exist for the next 7 days; PII trigger tested with a forbidden key.
2. Every event in §4 is emitted at least once in staging and visible in `analytics.events` with the documented properties.
3. All §6 KPI queries run and return non-null on seeded data; results match a hand-computed fixture in CI.
4. Nightly rollup job produces `daily_metrics` for 3 consecutive days without gaps; dashboard charts read from it.
5. The experiment framework assigns deterministically, persists assignments, and serves the variant via `AppConfig`.
6. A sample experiment file exists and the analysis procedure (sample size, guardrails, stop rules) is documented.
7. Retention job exports and drops a test partition; cold file exists in R2 and the hot row count drops.

Evidence: `docs/production-guide/evidence/analytics.md` with the fixture test run, the rollup dates, and the migration version.
