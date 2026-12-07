# Part 03 — Database: Schema of Record, Roles, RLS, Migrations, Retention

**Depends on:** 00, 01
**Feeds:** 04, 05, 07, 11

PostgreSQL 16 + PostGIS 3.4. This part is the **canonical schema**. It is written as forward-only migrations starting at `012` because `identity.schema_version = 11` is already applied.

---

## 1. Principles

1. **Constraints over conventions.** If an invalid state is representable, it will eventually exist.
2. **No floats for money.** Points and MMK are `bigint`. No `numeric` scale ambiguity, no `double precision`.
3. **UTC only.** `timestamptz` everywhere; Yangon offset is a presentation concern.
4. **No coordinates.** No `latitude`, `longitude`, `geography`, or `geometry` columns on user/business/content tables.
5. **The ledger is append-only.** Balances are a cache; postings are truth.
6. **Soft delete only where recovery matters** (posts, messages, users). Everything else is hard-deleted by retention.
7. **Expand/contract migrations.** Old code must run against the new schema for one release.
8. **RLS is defense in depth**, not the primary authZ model. The API still checks every permission.

---

## 2. Roles and connection topology

`backend/deploy/init-roles.sql` (cluster-level, idempotent, run once per cluster):

```sql
-- deploy/init-roles.sql
-- Roles are cluster-wide. Passwords come from the environment at provisioning time.
DO $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'nexus_owner') THEN
    CREATE ROLE nexus_owner LOGIN PASSWORD :'owner_password';
  END IF;
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'nexus_app') THEN
    CREATE ROLE nexus_app LOGIN PASSWORD :'app_password' NOBYPASSRLS;
  END IF;
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'nexus_moderator') THEN
    CREATE ROLE nexus_moderator LOGIN PASSWORD :'moderator_password' BYPASSRLS;
  END IF;
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'nexus_social') THEN
    CREATE ROLE nexus_social LOGIN PASSWORD :'social_password';
  END IF;
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'nexus_dating') THEN
    CREATE ROLE nexus_dating LOGIN PASSWORD :'dating_password';
  END IF;
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'nexus_backup') THEN
    CREATE ROLE nexus_backup LOGIN PASSWORD :'backup_password' REPLICATION;
  END IF;
END $$;

GRANT pg_read_all_data TO nexus_backup;
GRANT pg_monitor TO nexus_backup;
```

| Role | Used by | Rights |
|---|---|---|
| `nexus_owner` | `cmd/migrate` only | Owns schemas/tables; DDL. **Never** used by a running service |
| `nexus_app` | `social`, `bff`, `worker` runtime | DML on app schemas, RLS enforced |
| `nexus_moderator` | Super Dashboard admin API | Read across schemas, moderation functions only; `BYPASSRLS` |
| `nexus_social` | Integration tests, social service test harness | Domain DML (test env only) |
| `nexus_dating` | Integration tests, dating service test harness | Domain DML (test env only) |
| `nexus_backup` | pgBackRest | Read-all + replication |

**Rules:**

- Production services never connect as `nexus_owner`.
- `nexus_moderator` is only reachable from the dashboard backend on loopback; it is not exposed to the mobile API.
- Test roles get distinct passwords and exist only in test/staging clusters.

---

## 3. Migration order and versioning

| File | Schema | Contents |
|---|---|---|
| `012_ops_foundation.sql` | `ops`, `app` | townships, audit, reports, moderation, config, outbox, idempotency, job_runs |
| `013_identity.sql` | `identity` | users, oauth identities, devices, migrations, sessions, settings, staff, deletions |
| `014_market.sql` | `market` | businesses, verifications, products, orders, boosts |
| `015_ledger.sql` | `ledger` | accounts, journal entries, postings, balances |
| `016_social.sql` | `social` | posts, media, engagement, chats, groups, events, referrals |
| `017_dating.sql` | `dating` | profiles, photos, likes, matches, threads |
| `018_functions_triggers.sql` | all | updated_at, counters, guards, ledger checks, audit immutability |
| `019_rls_grants.sql` | all | RLS enable/policies, grants, default privileges |

Each file ends with:

```sql
UPDATE identity.schema_version
SET version = 12, applied_at = now(), description = 'ops foundation'
WHERE version = 11;
```

(The runner also records `(version, checksum, applied_at)` in `identity.schema_migrations`.)

---

## 4. `012_ops_foundation.sql`

```sql
BEGIN;

CREATE SCHEMA IF NOT EXISTS app;
CREATE SCHEMA IF NOT EXISTS ops;

-- Reference data: the only allowed location values.
CREATE TABLE ops.townships (
  name        text PRIMARY KEY,                  -- display + FK value, e.g. 'Kamayut, Yangon'
  township    text NOT NULL,
  region      text NOT NULL,
  active      boolean NOT NULL DEFAULT true,
  created_at  timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT ck_townships_name_len CHECK (char_length(name) BETWEEN 3 AND 80)
);
CREATE INDEX idx_townships_region ON ops.townships (region) WHERE active;

INSERT INTO ops.townships (name, township, region) VALUES
  ('Kamayut, Yangon',      'Kamayut',      'Yangon'),
  ('Sanchaung, Yangon',    'Sanchaung',    'Yangon'),
  ('Hlaing, Yangon',       'Hlaing',       'Yangon'),
  ('Mayangone, Yangon',    'Mayangone',    'Yangon'),
  ('Yankin, Yangon',       'Yankin',       'Yangon'),
  ('Thingangyun, Yangon',  'Thingangyun',  'Yangon'),
  ('Mandalay, Mandalay',   'Mandalay',     'Mandalay'),
  ('Chanayethazan, Mandalay','Chanayethazan','Mandalay');

-- Append-only audit. Every admin/system mutation writes here.
CREATE TABLE ops.audit_log (
  id           uuid PRIMARY KEY,
  actor_type   text NOT NULL CHECK (actor_type IN ('staff','user','system')),
  actor_id     uuid,
  action       text NOT NULL,                    -- e.g. 'user.suspend', 'points.adjust'
  target_type  text NOT NULL,
  target_id    uuid,
  before       jsonb,
  after        jsonb,
  reason       text,
  request_id   text,
  ip_hash      bytea,
  created_at   timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT ck_audit_reason CHECK (actor_type <> 'staff' OR reason IS NOT NULL)
);
CREATE INDEX idx_audit_created       ON ops.audit_log (created_at DESC);
CREATE INDEX idx_audit_actor         ON ops.audit_log (actor_id, created_at DESC);
CREATE INDEX idx_audit_target        ON ops.audit_log (target_type, target_id, created_at DESC);

-- Reports: user-facing moderation intake.
CREATE TABLE ops.reports (
  id              uuid PRIMARY KEY,
  reporter_id     uuid NOT NULL,
  surface         text NOT NULL CHECK (surface IN
                    ('post','comment','chat_message','user','business','dating_profile')),
  target_id       uuid NOT NULL,
  category        text NOT NULL CHECK (category IN
                    ('spam','harassment','hate','nudity','violence','scam','minor','self_harm','other')),
  priority        smallint NOT NULL DEFAULT 2 CHECK (priority BETWEEN 1 AND 3),
  status          text NOT NULL DEFAULT 'open'
                    CHECK (status IN ('open','triaged','actioned','dismissed')),
  details         text CHECK (details IS NULL OR char_length(details) <= 1000),
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  resolved_at     timestamptz,
  resolved_by     uuid,
  resolution_note text,
  CONSTRAINT ck_reports_resolution CHECK (
    (status IN ('actioned','dismissed')) = (resolved_at IS NOT NULL)
  )
);
CREATE INDEX idx_reports_queue ON ops.reports (status, priority, created_at)
  WHERE status IN ('open','triaged');

CREATE TABLE ops.moderation_actions (
  id          uuid PRIMARY KEY,
  report_id   uuid REFERENCES ops.reports(id),
  actor_id    uuid NOT NULL,
  target_type text NOT NULL,
  target_id   uuid NOT NULL,
  action      text NOT NULL CHECK (action IN
                ('warn','remove_content','suspend_user','ban_device','restore','dismiss','escalate')),
  reason      text NOT NULL,
  metadata    jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_mod_actions_target ON ops.moderation_actions (target_type, target_id, created_at DESC);

-- Remote configuration (dating openers/dormancy, pricing display, limits).
CREATE TABLE ops.remote_config (
  key         text PRIMARY KEY,
  value       jsonb NOT NULL,
  description text,
  updated_by  uuid,
  updated_at  timestamptz NOT NULL DEFAULT now()
);
INSERT INTO ops.remote_config (key, value, description) VALUES
  ('dating.openers_before_reply', '3',   'Openers allowed before a reply is required'),
  ('dating.dormancy_days',        '7',   'Days without a reply before a chat rests'),
  ('pricing.points_per_tenth_km', '1',   '1 tenth-km = 1 point'),
  ('pricing.boost_points',        '50',  'Boost cost in points'),
  ('pricing.verification_mmk',    '10000', 'Verification fee in MMK'),
  ('feed.nearby_max_age_days',    '14',  'Nearby feed window'),
  ('limits.post_per_minute',      '10',  'Per-user post rate limit');

CREATE TABLE ops.feature_flags (
  key        text PRIMARY KEY,
  enabled    boolean NOT NULL DEFAULT false,
  rollout    smallint NOT NULL DEFAULT 0 CHECK (rollout BETWEEN 0 AND 100),
  audience   jsonb NOT NULL DEFAULT '{}'::jsonb,
  updated_at timestamptz NOT NULL DEFAULT now()
);
INSERT INTO ops.feature_flags (key, enabled, rollout) VALUES
  ('dating.enabled', false, 0),
  ('business.posting', true, 100),
  ('growth.events', true, 100);

-- Transactional outbox: written in the same tx as the state change.
CREATE TABLE ops.outbox (
  id            uuid PRIMARY KEY,
  topic         text NOT NULL,
  payload       jsonb NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now(),
  processed_at  timestamptz,
  attempts      integer NOT NULL DEFAULT 0,
  last_error    text
);
CREATE INDEX idx_outbox_pending ON ops.outbox (created_at) WHERE processed_at IS NULL;

-- Idempotency for mutating HTTP/GraphQL calls (24h retention).
CREATE TABLE ops.idempotency_keys (
  key          text PRIMARY KEY,
  actor_id     uuid,
  operation    text NOT NULL,
  request_hash bytea NOT NULL,
  response     jsonb,
  status_code  integer,
  created_at   timestamptz NOT NULL DEFAULT now(),
  expires_at   timestamptz NOT NULL
);
CREATE INDEX idx_idem_expiry ON ops.idempotency_keys (expires_at);

CREATE TABLE ops.job_runs (
  id          uuid PRIMARY KEY,
  job         text NOT NULL,
  started_at  timestamptz NOT NULL DEFAULT now(),
  finished_at timestamptz,
  status      text NOT NULL DEFAULT 'running' CHECK (status IN ('running','ok','failed')),
  detail      text
);
CREATE INDEX idx_job_runs_job ON ops.job_runs (job, started_at DESC);

CREATE TABLE ops.legal_holds (
  id          uuid PRIMARY KEY,
  user_id     uuid NOT NULL,
  reason      text NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now(),
  released_at timestamptz
);
CREATE INDEX idx_legal_holds_user ON ops.legal_holds (user_id) WHERE released_at IS NULL;

UPDATE identity.schema_version
SET version = 12, applied_at = now(), description = 'ops foundation'
WHERE version = 11;

COMMIT;
```

---

## 5. `013_identity.sql`

```sql
BEGIN;

CREATE EXTENSION IF NOT EXISTS citext;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TABLE identity.users (
  id                    uuid PRIMARY KEY,
  tier                  text NOT NULL DEFAULT 'free' CHECK (tier IN ('free','business')),
  status                text NOT NULL DEFAULT 'pending'
                          CHECK (status IN ('pending','active','suspended','deleted')),
  custom_id             citext,
  display_name          text,
  avatar_key            text,
  bio                   text,
  township              text REFERENCES ops.townships(name),
  locale                text NOT NULL DEFAULT 'my' CHECK (locale IN ('my','en')),
  country               char(2) NOT NULL DEFAULT 'MM',
  onboarding_completed_at timestamptz,
  last_active_at        timestamptz,
  created_at            timestamptz NOT NULL DEFAULT now(),
  updated_at            timestamptz NOT NULL DEFAULT now(),
  deleted_at            timestamptz,
  CONSTRAINT ck_users_custom_id CHECK (
    custom_id IS NULL OR custom_id ~ '^[a-z0-9]{4,16}$'
  ),
  CONSTRAINT ck_users_display_name CHECK (
    display_name IS NULL OR char_length(display_name) BETWEEN 2 AND 30
  ),
  CONSTRAINT ck_users_bio CHECK (bio IS NULL OR char_length(bio) <= 160),
  CONSTRAINT ck_users_onboarding CHECK (
    onboarding_completed_at IS NULL OR (custom_id IS NOT NULL AND display_name IS NOT NULL)
  )
);
CREATE UNIQUE INDEX uq_users_custom_id ON identity.users (custom_id) WHERE custom_id IS NOT NULL;
CREATE INDEX idx_users_status       ON identity.users (status) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_township     ON identity.users (township) WHERE status = 'active';
CREATE INDEX idx_users_display_trgm ON identity.users USING gin (display_name gin_trgm_ops);
CREATE INDEX idx_users_custom_trgm  ON identity.users USING gin (custom_id gin_trgm_ops);

CREATE TABLE identity.oauth_identities (
  id             uuid PRIMARY KEY,
  user_id        uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  provider       text NOT NULL CHECK (provider IN ('google','apple')),
  subject        text NOT NULL,
  email_hash     bytea,                 -- HMAC-SHA256(email, server pepper); never plaintext
  email_verified boolean NOT NULL DEFAULT false,
  created_at     timestamptz NOT NULL DEFAULT now(),
  last_login_at  timestamptz,
  CONSTRAINT uq_oauth_provider_subject UNIQUE (provider, subject)
);
CREATE INDEX idx_oauth_user ON identity.oauth_identities (user_id);

-- One phone ↔ one account. device_key_hash is SHA-256(client device key + pepper).
CREATE TABLE identity.devices (
  id              uuid PRIMARY KEY,
  user_id         uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  device_key_hash bytea NOT NULL,
  platform        text NOT NULL CHECK (platform IN ('android','ios')),
  model           text,
  os_version      text,
  app_version     text,
  push_token      text,
  push_provider   text CHECK (push_provider IS NULL OR push_provider IN ('fcm','apns')),
  bound_at        timestamptz NOT NULL DEFAULT now(),
  last_seen_at    timestamptz,
  revoked_at      timestamptz
);
CREATE UNIQUE INDEX uq_devices_key_active
  ON identity.devices (device_key_hash) WHERE revoked_at IS NULL;
CREATE UNIQUE INDEX uq_devices_user_key
  ON identity.devices (user_id, device_key_hash);
CREATE INDEX idx_devices_user ON identity.devices (user_id) WHERE revoked_at IS NULL;

CREATE TABLE identity.device_migrations (
  id              uuid PRIMARY KEY,
  user_id         uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  from_device_id  uuid REFERENCES identity.devices(id),
  to_device_id    uuid REFERENCES identity.devices(id),
  status          text NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending','confirmed','cancelled','expired')),
  cancel_deadline timestamptz NOT NULL,
  ip_hash         bytea,
  created_at      timestamptz NOT NULL DEFAULT now(),
  resolved_at     timestamptz
);
CREATE INDEX idx_migrations_user ON identity.device_migrations (user_id, created_at DESC);

CREATE TABLE identity.sessions (
  id           uuid PRIMARY KEY,
  user_id      uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  device_id    uuid NOT NULL REFERENCES identity.devices(id) ON DELETE CASCADE,
  family_id    uuid NOT NULL,                 -- refresh-token rotation family
  refresh_hash bytea NOT NULL,
  issued_at    timestamptz NOT NULL DEFAULT now(),
  expires_at   timestamptz NOT NULL,
  last_used_at timestamptz,
  revoked_at   timestamptz,
  ip_hash      bytea,
  ua_hash      bytea,
  CONSTRAINT uq_sessions_refresh UNIQUE (refresh_hash)
);
CREATE INDEX idx_sessions_user   ON identity.sessions (user_id) WHERE revoked_at IS NULL;
CREATE INDEX idx_sessions_family ON identity.sessions (family_id);
CREATE INDEX idx_sessions_expiry ON identity.sessions (expires_at);

CREATE TABLE identity.user_settings (
  user_id        uuid PRIMARY KEY REFERENCES identity.users(id) ON DELETE CASCADE,
  theme          text NOT NULL DEFAULT 'system' CHECK (theme IN ('system','light','dark')),
  dm_policy      text NOT NULL DEFAULT 'everyone' CHECK (dm_policy IN ('everyone','followers','nobody')),
  notif_push     boolean NOT NULL DEFAULT true,
  notif_sounds   boolean NOT NULL DEFAULT false,
  notif_dating   boolean NOT NULL DEFAULT true,
  dating_enabled boolean NOT NULL DEFAULT false,
  updated_at     timestamptz NOT NULL DEFAULT now()
);

-- Reserved / blocked custom IDs (brand, staff, system).
CREATE TABLE identity.reserved_ids (
  id     citext PRIMARY KEY,
  reason text NOT NULL
);
INSERT INTO identity.reserved_ids (id, reason) VALUES
  ('admin','system'),('nexus','brand'),('support','staff'),('help','staff'),
  ('moderator','staff'),('official','brand'),('myanmar','brand'),('test','system');

-- Staff accounts for the Super Dashboard. Password + TOTP; WebAuthn in Phase 2.
CREATE TABLE identity.staff (
  id                 uuid PRIMARY KEY,
  email              citext NOT NULL UNIQUE,
  password_hash      text NOT NULL,            -- argon2id
  role               text NOT NULL CHECK (role IN ('owner','admin','ops','finance','support')),
  status             text NOT NULL DEFAULT 'active' CHECK (status IN ('active','disabled')),
  totp_secret_enc    bytea,                    -- sealed with NEXUS_SECRET_KEY
  mfa_enabled        boolean NOT NULL DEFAULT false,
  failed_logins      integer NOT NULL DEFAULT 0,
  locked_until       timestamptz,
  created_at         timestamptz NOT NULL DEFAULT now(),
  last_login_at      timestamptz
);

CREATE TABLE identity.account_deletions (
  id           uuid PRIMARY KEY,
  user_id      uuid NOT NULL UNIQUE REFERENCES identity.users(id) ON DELETE CASCADE,
  requested_at timestamptz NOT NULL DEFAULT now(),
  scheduled_for timestamptz NOT NULL,
  status       text NOT NULL DEFAULT 'pending'
                 CHECK (status IN ('pending','cancelled','completed')),
  completed_at timestamptz,
  reason       text,
  CONSTRAINT ck_deletion_schedule CHECK (scheduled_for >= requested_at)
);
CREATE INDEX idx_deletions_due ON identity.account_deletions (scheduled_for)
  WHERE status = 'pending';

UPDATE identity.schema_version
SET version = 13, applied_at = now(), description = 'identity core'
WHERE version = 12;

COMMIT;
```

---

## 6. `014_market.sql`

```sql
BEGIN;

CREATE TABLE market.businesses (
  id                 uuid PRIMARY KEY,
  owner_id           uuid NOT NULL REFERENCES identity.users(id),
  name               text NOT NULL,
  category           text NOT NULL,
  township           text NOT NULL REFERENCES ops.townships(name),
  description        text,
  avatar_key         text,
  cover_key          text,
  reach_tenths_km    integer NOT NULL DEFAULT 8
                       CHECK (reach_tenths_km BETWEEN 1 AND 50),
  status             text NOT NULL DEFAULT 'draft'
                       CHECK (status IN ('draft','pending','active','suspended')),
  verified_at        timestamptz,
  created_at         timestamptz NOT NULL DEFAULT now(),
  updated_at         timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT uq_business_owner UNIQUE (owner_id),
  CONSTRAINT ck_business_name CHECK (char_length(name) BETWEEN 2 AND 60),
  CONSTRAINT ck_business_desc CHECK (description IS NULL OR char_length(description) <= 500)
);
CREATE INDEX idx_businesses_township ON market.businesses (township) WHERE status = 'active';

CREATE TABLE market.business_verifications (
  id           uuid PRIMARY KEY,
  business_id  uuid NOT NULL REFERENCES market.businesses(id) ON DELETE CASCADE,
  fee_mmk      bigint NOT NULL CHECK (fee_mmk > 0),
  status       text NOT NULL DEFAULT 'requested'
                 CHECK (status IN ('requested','paid','approved','rejected')),
  receipt_ref  text,
  notes        text,
  requested_at timestamptz NOT NULL DEFAULT now(),
  reviewed_by  uuid REFERENCES identity.staff(id),
  reviewed_at  timestamptz,
  CONSTRAINT ck_verification_review CHECK (
    (status IN ('approved','rejected')) = (reviewed_at IS NOT NULL)
  )
);
CREATE INDEX idx_verifications_queue ON market.business_verifications (status, requested_at)
  WHERE status IN ('requested','paid');
CREATE UNIQUE INDEX uq_verification_open ON market.business_verifications (business_id)
  WHERE status IN ('requested','paid');

CREATE TABLE market.points_products (
  id          uuid PRIMARY KEY,
  name        text NOT NULL,
  points      bigint NOT NULL CHECK (points > 0),
  price_mmk   bigint NOT NULL CHECK (price_mmk > 0),
  active      boolean NOT NULL DEFAULT true,
  created_at  timestamptz NOT NULL DEFAULT now()
);
INSERT INTO market.points_products (id, name, points, price_mmk) VALUES
  (gen_random_uuid(), 'Starter', 100, 5000),
  (gen_random_uuid(), 'Local',   300, 13500),
  (gen_random_uuid(), 'Growth',  1000, 40000);

CREATE TABLE market.points_orders (
  id               uuid PRIMARY KEY,
  business_id      uuid NOT NULL REFERENCES market.businesses(id),
  product_id       uuid REFERENCES market.points_products(id),
  points           bigint NOT NULL CHECK (points > 0),
  price_mmk        bigint NOT NULL CHECK (price_mmk > 0),
  status           text NOT NULL DEFAULT 'pending'
                     CHECK (status IN ('pending','paid','fulfilled','cancelled','refunded')),
  payment_method   text NOT NULL DEFAULT 'manual'
                     CHECK (payment_method IN ('manual','psp')),
  payment_ref      text,                      -- bank/KBZPay/Wave transaction id
  voucher_code     citext,                    -- single-use voucher path
  created_by_staff uuid REFERENCES identity.staff(id),
  created_at       timestamptz NOT NULL DEFAULT now(),
  paid_at          timestamptz,
  fulfilled_at     timestamptz,
  notes            text,
  CONSTRAINT uq_order_payment_ref UNIQUE (payment_ref),
  CONSTRAINT uq_order_voucher     UNIQUE (voucher_code),
  CONSTRAINT ck_order_fulfilled   CHECK (
    (status IN ('fulfilled','refunded')) = (fulfilled_at IS NOT NULL)
  )
);
CREATE INDEX idx_orders_business ON market.points_orders (business_id, created_at DESC);
CREATE INDEX idx_orders_status   ON market.points_orders (status, created_at)
  WHERE status IN ('pending','paid');

CREATE TABLE market.boosts (
  id           uuid PRIMARY KEY,
  post_id      uuid NOT NULL,                 -- FK added in 016 after social.posts exists
  business_id  uuid NOT NULL REFERENCES market.businesses(id),
  points_cost  bigint NOT NULL CHECK (points_cost > 0),
  status       text NOT NULL DEFAULT 'pending'
                 CHECK (status IN ('pending','active','expired','cancelled')),
  starts_at    timestamptz,
  ends_at      timestamptz,
  created_at   timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT ck_boost_window CHECK (ends_at IS NULL OR starts_at IS NULL OR ends_at > starts_at)
);
CREATE INDEX idx_boosts_active ON market.boosts (status, ends_at) WHERE status = 'active';
CREATE UNIQUE INDEX uq_boost_active_post ON market.boosts (post_id) WHERE status = 'active';

UPDATE identity.schema_version
SET version = 14, applied_at = now(), description = 'market and business'
WHERE version = 13;

COMMIT;
```

---

## 7. `015_ledger.sql`

Double-entry with signed amounts. **Every entry's postings sum to zero.** Wallet balances may not go negative. Platform accounts accumulate positive balances (conservation model, documented explicitly).

```sql
BEGIN;

CREATE TABLE ledger.accounts (
  id          uuid PRIMARY KEY,
  owner_type  text NOT NULL CHECK (owner_type IN ('platform','business','user')),
  owner_id    uuid,                            -- NULL for platform accounts
  code        text NOT NULL,                   -- 'points:wallet', 'points:revenue', 'mmk:clearing'
  currency    text NOT NULL CHECK (currency IN ('PTS','MMK')),
  created_at  timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT ck_account_owner CHECK (
    (owner_type = 'platform') = (owner_id IS NULL)
  ),
  CONSTRAINT uq_account UNIQUE (owner_type, owner_id, code, currency)
);
CREATE INDEX idx_accounts_owner ON ledger.accounts (owner_type, owner_id);

INSERT INTO ledger.accounts (id, owner_type, owner_id, code, currency) VALUES
  (gen_random_uuid(), 'platform', NULL, 'points:revenue',   'PTS'),
  (gen_random_uuid(), 'platform', NULL, 'points:refunds',   'PTS'),
  (gen_random_uuid(), 'platform', NULL, 'mmk:clearing',     'MMK'),
  (gen_random_uuid(), 'platform', NULL, 'mmk:revenue',      'MMK');

CREATE TABLE ledger.journal_entries (
  id              uuid PRIMARY KEY,
  kind            text NOT NULL CHECK (kind IN
                    ('points_purchase','business_post','boost','verification',
                     'refund','adjustment','migration_opening')),
  idempotency_key text NOT NULL,
  ref_type        text,
  ref_id          uuid,
  memo            text,
  created_by      uuid,
  created_at      timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT uq_ledger_idem UNIQUE (idempotency_key)
);
CREATE INDEX idx_entries_ref ON ledger.journal_entries (ref_type, ref_id);

CREATE TABLE ledger.postings (
  id         uuid PRIMARY KEY,
  entry_id   uuid NOT NULL REFERENCES ledger.journal_entries(id),
  account_id uuid NOT NULL REFERENCES ledger.accounts(id),
  amount     bigint NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT ck_posting_nonzero CHECK (amount <> 0)
);
CREATE INDEX idx_postings_account ON ledger.postings (account_id, created_at);
CREATE INDEX idx_postings_entry   ON ledger.postings (entry_id);

CREATE TABLE ledger.balances (
  account_id     uuid PRIMARY KEY REFERENCES ledger.accounts(id),
  balance        bigint NOT NULL DEFAULT 0,
  allow_negative boolean NOT NULL DEFAULT false,
  updated_at     timestamptz NOT NULL DEFAULT now()
);

UPDATE identity.schema_version
SET version = 15, applied_at = now(), description = 'points ledger'
WHERE version = 14;

COMMIT;
```

**Sign convention (must be documented in code):**

| Operation | Wallet posting | Counter posting |
|---|---|---|
| Buy 100 points | `+100` | platform `points:revenue` `-100` |
| Spend 8 points | `-8` | platform `points:revenue` `+8` |
| Refund 8 points | `+8` | platform `points:revenue` `-8` |

Wallet balance = sum of its postings and is constrained ≥ 0. Global sum of all postings is 0.

---

## 8. `016_social.sql`

```sql
BEGIN;

CREATE TABLE social.media_assets (
  id          uuid PRIMARY KEY,
  owner_id    uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  r2_key      text NOT NULL UNIQUE,
  mime        text NOT NULL CHECK (mime IN ('image/jpeg','image/png','image/webp')),
  bytes       integer NOT NULL CHECK (bytes BETWEEN 1 AND 10485760),
  width       integer,
  height      integer,
  sha256      bytea NOT NULL,
  status      text NOT NULL DEFAULT 'pending'
                CHECK (status IN ('pending','scanning','ready','quarantined','deleted')),
  created_at  timestamptz NOT NULL DEFAULT now(),
  scanned_at  timestamptz
);
CREATE INDEX idx_media_owner  ON social.media_assets (owner_id, created_at DESC);
CREATE INDEX idx_media_status ON social.media_assets (status) WHERE status IN ('pending','scanning');

CREATE TABLE social.posts (
  id               uuid PRIMARY KEY,
  author_id        uuid NOT NULL REFERENCES identity.users(id),
  kind             text NOT NULL CHECK (kind IN ('feel','photo','loc','biz')),
  body             text NOT NULL,
  mood             text,
  township         text NOT NULL REFERENCES ops.townships(name),
  business_id      uuid REFERENCES market.businesses(id),
  reach_tenths_km  integer,
  points_cost      bigint,
  boost_until      timestamptz,
  status           text NOT NULL DEFAULT 'published'
                     CHECK (status IN ('published','quarantined','removed','deleted')),
  like_count       integer NOT NULL DEFAULT 0 CHECK (like_count >= 0),
  comment_count    integer NOT NULL DEFAULT 0 CHECK (comment_count >= 0),
  created_at       timestamptz NOT NULL DEFAULT now(),
  updated_at       timestamptz NOT NULL DEFAULT now(),
  deleted_at       timestamptz,
  CONSTRAINT ck_posts_body       CHECK (char_length(body) BETWEEN 1 AND 500),
  CONSTRAINT ck_posts_mood       CHECK (mood IS NULL OR mood IN
                    ('Grateful','Hopeful','Missing home','Tired','Proud')),
  CONSTRAINT ck_posts_biz_link   CHECK ((kind = 'biz') = (business_id IS NOT NULL)),
  CONSTRAINT ck_posts_biz_price  CHECK (
    kind <> 'biz' OR (reach_tenths_km IS NOT NULL AND points_cost IS NOT NULL
                      AND reach_tenths_km > 0 AND points_cost >= 0)
  ),
  CONSTRAINT ck_posts_nonbiz     CHECK (
    kind = 'biz' OR (reach_tenths_km IS NULL AND points_cost IS NULL)
  )
);
CREATE INDEX idx_posts_township_created ON social.posts (township, created_at DESC, id DESC)
  WHERE status = 'published' AND deleted_at IS NULL;
CREATE INDEX idx_posts_author_created ON social.posts (author_id, created_at DESC)
  WHERE deleted_at IS NULL;
CREATE INDEX idx_posts_business       ON social.posts (business_id, created_at DESC)
  WHERE kind = 'biz' AND status = 'published';
CREATE INDEX idx_posts_body_trgm      ON social.posts USING gin (body gin_trgm_ops);

-- For You can never contain business posts. The API reads this view.
CREATE VIEW social.for_you_posts WITH (security_invoker = true) AS
  SELECT * FROM social.posts
  WHERE kind <> 'biz' AND status = 'published' AND deleted_at IS NULL;

CREATE VIEW social.nearby_posts WITH (security_invoker = true) AS
  SELECT * FROM social.posts
  WHERE status = 'published' AND deleted_at IS NULL;

CREATE TABLE social.post_media (
  post_id   uuid NOT NULL REFERENCES social.posts(id) ON DELETE CASCADE,
  media_id  uuid NOT NULL REFERENCES social.media_assets(id),
  position  smallint NOT NULL DEFAULT 0 CHECK (position BETWEEN 0 AND 3),
  PRIMARY KEY (post_id, media_id),
  CONSTRAINT uq_post_media_position UNIQUE (post_id, position)
);

CREATE TABLE social.post_likes (
  post_id    uuid NOT NULL REFERENCES social.posts(id) ON DELETE CASCADE,
  user_id    uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (post_id, user_id)
);

CREATE TABLE social.comments (
  id         uuid PRIMARY KEY,
  post_id    uuid NOT NULL REFERENCES social.posts(id) ON DELETE CASCADE,
  author_id  uuid NOT NULL REFERENCES identity.users(id),
  body       text NOT NULL CHECK (char_length(body) BETWEEN 1 AND 300),
  created_at timestamptz NOT NULL DEFAULT now(),
  deleted_at timestamptz
);
CREATE INDEX idx_comments_post ON social.comments (post_id, created_at) WHERE deleted_at IS NULL;

CREATE TABLE social.follows (
  follower_id uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  followee_id uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  created_at  timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (follower_id, followee_id),
  CONSTRAINT ck_follows_not_self CHECK (follower_id <> followee_id)
);
CREATE INDEX idx_follows_followee ON social.follows (followee_id);

CREATE TABLE social.blocks (
  blocker_id uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  blocked_id uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (blocker_id, blocked_id),
  CONSTRAINT ck_blocks_not_self CHECK (blocker_id <> blocked_id)
);
CREATE INDEX idx_blocks_blocked ON social.blocks (blocked_id);

CREATE TABLE social.mutes (
  muter_id   uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  muted_id   uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (muter_id, muted_id),
  CONSTRAINT ck_mutes_not_self CHECK (muter_id <> muted_id)
);

CREATE TABLE social.chats (
  id              uuid PRIMARY KEY,
  kind            text NOT NULL DEFAULT 'dm' CHECK (kind IN ('dm')),
  created_at      timestamptz NOT NULL DEFAULT now(),
  last_message_at timestamptz
);

CREATE TABLE social.chat_members (
  chat_id      uuid NOT NULL REFERENCES social.chats(id) ON DELETE CASCADE,
  user_id      uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  last_read_at timestamptz,
  muted_until  timestamptz,
  joined_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (chat_id, user_id)
);
CREATE INDEX idx_chat_members_user ON social.chat_members (user_id);

CREATE TABLE social.messages (
  id            uuid PRIMARY KEY,
  chat_id       uuid NOT NULL REFERENCES social.chats(id) ON DELETE CASCADE,
  sender_id     uuid NOT NULL REFERENCES identity.users(id),
  client_msg_id uuid NOT NULL,
  body          text CHECK (body IS NULL OR char_length(body) BETWEEN 1 AND 2000),
  media_id      uuid REFERENCES social.media_assets(id),
  created_at    timestamptz NOT NULL DEFAULT now(),
  deleted_at    timestamptz,
  CONSTRAINT ck_messages_content CHECK (body IS NOT NULL OR media_id IS NOT NULL),
  CONSTRAINT uq_messages_client UNIQUE (chat_id, client_msg_id)
);
CREATE INDEX idx_messages_chat ON social.messages (chat_id, created_at DESC, id DESC);

CREATE TABLE social.groups (
  id           uuid PRIMARY KEY,
  owner_id     uuid NOT NULL REFERENCES identity.users(id),
  name         text NOT NULL CHECK (char_length(name) BETWEEN 2 AND 60),
  description  text CHECK (description IS NULL OR char_length(description) <= 300),
  privacy      text NOT NULL DEFAULT 'public' CHECK (privacy IN ('public','private')),
  township     text NOT NULL REFERENCES ops.townships(name),
  member_count integer NOT NULL DEFAULT 0 CHECK (member_count >= 0),
  created_at   timestamptz NOT NULL DEFAULT now(),
  deleted_at   timestamptz
);
CREATE INDEX idx_groups_township ON social.groups (township, created_at DESC)
  WHERE deleted_at IS NULL;

CREATE TABLE social.group_members (
  group_id  uuid NOT NULL REFERENCES social.groups(id) ON DELETE CASCADE,
  user_id   uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  role      text NOT NULL DEFAULT 'member' CHECK (role IN ('owner','member')),
  joined_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (group_id, user_id)
);
CREATE INDEX idx_group_members_user ON social.group_members (user_id);

CREATE TABLE social.events (
  id          uuid PRIMARY KEY,
  group_id    uuid REFERENCES social.groups(id) ON DELETE SET NULL,
  created_by  uuid NOT NULL REFERENCES identity.users(id),
  title       text NOT NULL CHECK (char_length(title) BETWEEN 2 AND 80),
  description text CHECK (description IS NULL OR char_length(description) <= 500),
  starts_at   timestamptz NOT NULL,
  township    text NOT NULL REFERENCES ops.townships(name),
  created_at  timestamptz NOT NULL DEFAULT now(),
  cancelled_at timestamptz
);
CREATE INDEX idx_events_township ON social.events (township, starts_at)
  WHERE cancelled_at IS NULL;

CREATE TABLE social.event_interest (
  event_id   uuid NOT NULL REFERENCES social.events(id) ON DELETE CASCADE,
  user_id    uuid NOT NULL REFERENCES identity.users(id) ON DELETE CASCADE,
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (event_id, user_id)
);

CREATE TABLE social.referral_codes (
  code       citext PRIMARY KEY,
  owner_id   uuid NOT NULL UNIQUE REFERENCES identity.users(id) ON DELETE CASCADE,
  active     boolean NOT NULL DEFAULT true,
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT ck_referral_code CHECK (code ~ '^[a-z0-9]{6,12}$')
);

CREATE TABLE social.referrals (
  id              uuid PRIMARY KEY,
  code            citext NOT NULL REFERENCES social.referral_codes(code),
  referrer_id     uuid NOT NULL REFERENCES identity.users(id),
  invited_user_id uuid NOT NULL UNIQUE REFERENCES identity.users(id),
  status          text NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending','qualified','rewarded','rejected')),
  created_at      timestamptz NOT NULL DEFAULT now(),
  qualified_at    timestamptz,
  rewarded_at     timestamptz,
  CONSTRAINT ck_referral_not_self CHECK (referrer_id <> invited_user_id)
);
CREATE INDEX idx_referrals_referrer ON social.referrals (referrer_id, created_at DESC);

ALTER TABLE market.boosts
  ADD CONSTRAINT fk_boost_post FOREIGN KEY (post_id) REFERENCES social.posts(id) ON DELETE CASCADE;

UPDATE identity.schema_version
SET version = 16, applied_at = now(), description = 'social core'
WHERE version = 15;

COMMIT;
```

---

## 9. `017_dating.sql`

```sql
BEGIN;

CREATE TABLE dating.profiles (
  user_id         uuid PRIMARY KEY REFERENCES identity.users(id) ON DELETE CASCADE,
  enabled         boolean NOT NULL DEFAULT false,
  age_confirmed_at timestamptz,
  age_method      text CHECK (age_method IN ('self_declared','verified')),
  gender          text CHECK (gender IN ('woman','man','nonbinary')),
  seeking         text CHECK (seeking IN ('women','men','everyone')),
  bio             text CHECK (bio IS NULL OR char_length(bio) <= 160),
  township        text REFERENCES ops.townships(name),
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT ck_dating_age CHECK (NOT enabled OR age_confirmed_at IS NOT NULL),
  CONSTRAINT ck_dating_details CHECK (
    NOT enabled OR (gender IS NOT NULL AND seeking IS NOT NULL AND township IS NOT NULL)
  )
);
CREATE INDEX idx_dating_discover ON dating.profiles (township, created_at)
  WHERE enabled;

CREATE TABLE dating.photos (
  id         uuid PRIMARY KEY,
  user_id    uuid NOT NULL REFERENCES dating.profiles(user_id) ON DELETE CASCADE,
  media_id   uuid NOT NULL REFERENCES social.media_assets(id),
  position   smallint NOT NULL CHECK (position BETWEEN 0 AND 5),
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT uq_dating_photo_pos UNIQUE (user_id, position)
);

CREATE TABLE dating.likes (
  from_user_id uuid NOT NULL REFERENCES dating.profiles(user_id) ON DELETE CASCADE,
  to_user_id   uuid NOT NULL REFERENCES dating.profiles(user_id) ON DELETE CASCADE,
  created_at   timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (from_user_id, to_user_id),
  CONSTRAINT ck_dating_like_self CHECK (from_user_id <> to_user_id)
);
CREATE INDEX idx_dating_likes_to ON dating.likes (to_user_id);

CREATE TABLE dating.matches (
  id         uuid PRIMARY KEY,
  user_a     uuid NOT NULL REFERENCES dating.profiles(user_id) ON DELETE CASCADE,
  user_b     uuid NOT NULL REFERENCES dating.profiles(user_id) ON DELETE CASCADE,
  state      text NOT NULL DEFAULT 'active' CHECK (state IN ('active','unmatched')),
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT ck_match_order CHECK (user_a < user_b),
  CONSTRAINT uq_match_pair UNIQUE (user_a, user_b)
);

CREATE TABLE dating.threads (
  match_id        uuid PRIMARY KEY REFERENCES dating.matches(id) ON DELETE CASCADE,
  opener_count    integer NOT NULL DEFAULT 0 CHECK (opener_count >= 0),
  last_message_at timestamptz,
  dormant_at      timestamptz,
  created_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_dating_threads_dormant ON dating.threads (dormant_at)
  WHERE dormant_at IS NULL;

UPDATE identity.schema_version
SET version = 17, applied_at = now(), description = 'dating'
WHERE version = 16;

COMMIT;
```

---

## 10. `018_functions_triggers.sql`

```sql
BEGIN;

-- ---------- generic updated_at ----------
CREATE FUNCTION app.touch_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END $$;

CREATE TRIGGER trg_users_touch       BEFORE UPDATE ON identity.users
  FOR EACH ROW EXECUTE FUNCTION app.touch_updated_at();
CREATE TRIGGER trg_settings_touch    BEFORE UPDATE ON identity.user_settings
  FOR EACH ROW EXECUTE FUNCTION app.touch_updated_at();
CREATE TRIGGER trg_business_touch    BEFORE UPDATE ON market.businesses
  FOR EACH ROW EXECUTE FUNCTION app.touch_updated_at();
CREATE TRIGGER trg_posts_touch       BEFORE UPDATE ON social.posts
  FOR EACH ROW EXECUTE FUNCTION app.touch_updated_at();
CREATE TRIGGER trg_reports_touch     BEFORE UPDATE ON ops.reports
  FOR EACH ROW EXECUTE FUNCTION app.touch_updated_at();
CREATE TRIGGER trg_dating_touch      BEFORE UPDATE ON dating.profiles
  FOR EACH ROW EXECUTE FUNCTION app.touch_updated_at();

-- ---------- business post integrity ----------
CREATE FUNCTION social.guard_business_post() RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE b record;
BEGIN
  IF NEW.kind <> 'biz' THEN
    RETURN NEW;
  END IF;
  SELECT owner_id, status, reach_tenths_km
    INTO b
    FROM market.businesses
   WHERE id = NEW.business_id;
  IF NOT FOUND THEN
    RAISE EXCEPTION 'business % not found', NEW.business_id;
  END IF;
  IF b.owner_id <> NEW.author_id THEN
    RAISE EXCEPTION 'business % is not owned by author %', NEW.business_id, NEW.author_id;
  END IF;
  IF b.status <> 'active' THEN
    RAISE EXCEPTION 'business % is not active (%)', NEW.business_id, b.status;
  END IF;
  IF NEW.reach_tenths_km <> b.reach_tenths_km THEN
    RAISE EXCEPTION 'reach % does not match business reach %',
      NEW.reach_tenths_km, b.reach_tenths_km;
  END IF;
  RETURN NEW;
END $$;

CREATE TRIGGER trg_posts_business_guard
  BEFORE INSERT OR UPDATE OF kind, business_id, author_id, reach_tenths_km ON social.posts
  FOR EACH ROW EXECUTE FUNCTION social.guard_business_post();

-- ---------- engagement counters ----------
CREATE FUNCTION social.on_like_insert() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE social.posts SET like_count = like_count + 1 WHERE id = NEW.post_id;
  RETURN NULL;
END $$;
CREATE FUNCTION social.on_like_delete() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE social.posts SET like_count = greatest(like_count - 1, 0) WHERE id = OLD.post_id;
  RETURN NULL;
END $$;
CREATE TRIGGER trg_like_ins AFTER INSERT ON social.post_likes
  FOR EACH ROW EXECUTE FUNCTION social.on_like_insert();
CREATE TRIGGER trg_like_del AFTER DELETE ON social.post_likes
  FOR EACH ROW EXECUTE FUNCTION social.on_like_delete();

CREATE FUNCTION social.on_comment_change() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE social.posts SET comment_count = comment_count + 1 WHERE id = NEW.post_id;
  ELSIF TG_OP = 'DELETE' THEN
    UPDATE social.posts SET comment_count = greatest(comment_count - 1, 0) WHERE id = OLD.post_id;
  END IF;
  RETURN NULL;
END $$;
CREATE TRIGGER trg_comment_change AFTER INSERT OR DELETE ON social.comments
  FOR EACH ROW EXECUTE FUNCTION social.on_comment_change();

CREATE FUNCTION social.on_group_member_change() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE social.groups SET member_count = member_count + 1 WHERE id = NEW.group_id;
  ELSE
    UPDATE social.groups SET member_count = greatest(member_count - 1, 0) WHERE id = OLD.group_id;
  END IF;
  RETURN NULL;
END $$;
CREATE TRIGGER trg_group_member_change AFTER INSERT OR DELETE ON social.group_members
  FOR EACH ROW EXECUTE FUNCTION social.on_group_member_change();

-- ---------- ledger integrity ----------
CREATE FUNCTION ledger.assert_entry_balanced() RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE
  eid uuid;
  total bigint;
BEGIN
  eid := COALESCE(NEW.entry_id, OLD.entry_id);
  SELECT coalesce(sum(amount), 0) INTO total FROM ledger.postings WHERE entry_id = eid;
  IF total <> 0 THEN
    RAISE EXCEPTION 'ledger entry % is unbalanced: sum=%', eid, total;
  END IF;
  RETURN NULL;
END $$;

CREATE CONSTRAINT TRIGGER trg_entry_balanced
  AFTER INSERT OR UPDATE OR DELETE ON ledger.postings
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION ledger.assert_entry_balanced();

CREATE FUNCTION ledger.guard_balance() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  IF NEW.balance < 0 AND NOT NEW.allow_negative THEN
    RAISE EXCEPTION 'negative balance on account %', NEW.account_id;
  END IF;
  NEW.updated_at := now();
  RETURN NEW;
END $$;
CREATE TRIGGER trg_balance_guard BEFORE UPDATE ON ledger.balances
  FOR EACH ROW EXECUTE FUNCTION ledger.guard_balance();

-- Prevent mutating financial facts.
CREATE FUNCTION ledger.forbid_entry_mutation() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  RAISE EXCEPTION 'ledger entries and postings are append-only';
END $$;
CREATE TRIGGER trg_postings_immutable BEFORE UPDATE OR DELETE ON ledger.postings
  FOR EACH ROW EXECUTE FUNCTION ledger.forbid_entry_mutation();
CREATE TRIGGER trg_entries_immutable BEFORE UPDATE OR DELETE ON ledger.journal_entries
  FOR EACH ROW EXECUTE FUNCTION ledger.forbid_entry_mutation();

-- ---------- audit immutability ----------
CREATE FUNCTION ops.forbid_mutation() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  RAISE EXCEPTION 'table % is append-only', TG_TABLE_NAME;
END $$;
CREATE TRIGGER trg_audit_immutable BEFORE UPDATE OR DELETE ON ops.audit_log
  FOR EACH ROW EXECUTE FUNCTION ops.forbid_mutation();
CREATE TRIGGER trg_mod_actions_immutable BEFORE UPDATE OR DELETE ON ops.moderation_actions
  FOR EACH ROW EXECUTE FUNCTION ops.forbid_mutation();

-- ---------- helper functions ----------
CREATE FUNCTION app.current_user_id() RETURNS uuid
LANGUAGE sql STABLE AS $$
  SELECT nullif(current_setting('app.user_id', true), '')::uuid
$$;

CREATE FUNCTION app.current_staff_role() RETURNS text
LANGUAGE sql STABLE AS $$
  SELECT coalesce(nullif(current_setting('app.staff_role', true), ''), '')
$$;

CREATE FUNCTION app.is_staff() RETURNS boolean
LANGUAGE sql STABLE AS $$
  SELECT app.current_staff_role() <> ''
$$;

-- Suspension is a single audited operation used by the dashboard.
CREATE FUNCTION ops.suspend_user(
  p_actor uuid,
  p_target uuid,
  p_reason text,
  p_request_id text DEFAULT NULL
) RETURNS void
LANGUAGE plpgsql SECURITY DEFINER
SET search_path = identity, ops, pg_temp AS $$
DECLARE before_row jsonb;
BEGIN
  IF p_reason IS NULL OR length(trim(p_reason)) < 3 THEN
    RAISE EXCEPTION 'reason required';
  END IF;
  SELECT to_jsonb(u) INTO before_row FROM identity.users u WHERE id = p_target;
  IF before_row IS NULL THEN
    RAISE EXCEPTION 'user % not found', p_target;
  END IF;
  UPDATE identity.users SET status = 'suspended' WHERE id = p_target;
  UPDATE identity.sessions SET revoked_at = now()
    WHERE user_id = p_target AND revoked_at IS NULL;
  INSERT INTO ops.audit_log
    (id, actor_type, actor_id, action, target_type, target_id, before, after, reason, request_id)
  VALUES
    (gen_random_uuid(), 'staff', p_actor, 'user.suspend', 'user', p_target,
     before_row, jsonb_build_object('status','suspended'), p_reason, p_request_id);
END $$;

CREATE FUNCTION ops.unsuspend_user(
  p_actor uuid, p_target uuid, p_reason text, p_request_id text DEFAULT NULL
) RETURNS void
LANGUAGE plpgsql SECURITY DEFINER
SET search_path = identity, ops, pg_temp AS $$
BEGIN
  UPDATE identity.users SET status = 'active' WHERE id = p_target;
  INSERT INTO ops.audit_log
    (id, actor_type, actor_id, action, target_type, target_id, after, reason, request_id)
  VALUES
    (gen_random_uuid(), 'staff', p_actor, 'user.unsuspend', 'user', p_target,
     jsonb_build_object('status','active'), p_reason, p_request_id);
END $$;

UPDATE identity.schema_version
SET version = 18, applied_at = now(), description = 'functions and triggers'
WHERE version = 17;

COMMIT;
```

---

## 11. `019_rls_grants.sql`

```sql
BEGIN;

-- ============ grants ============
REVOKE ALL ON SCHEMA identity, social, dating, market, ledger, ops, app FROM PUBLIC;

GRANT USAGE ON SCHEMA identity, social, dating, market, ledger, ops, app TO nexus_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA
  identity, social, dating, market, ledger, ops TO nexus_app;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA
  identity, social, dating, market, ledger, ops TO nexus_app;
GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA app, ops TO nexus_app;

ALTER DEFAULT PRIVILEGES FOR ROLE nexus_owner IN SCHEMA
  identity, social, dating, market, ledger, ops
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO nexus_app;

-- Test/service roles: schema-scoped DML.
GRANT USAGE ON SCHEMA identity, social, market, ledger, ops TO nexus_social;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA
  identity, social, market, ledger, ops TO nexus_social;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA
  identity, social, market, ledger, ops TO nexus_social;

GRANT USAGE ON SCHEMA identity, dating, social, ops TO nexus_dating;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA
  identity, dating, social, ops TO nexus_dating;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA
  identity, dating, social, ops TO nexus_dating;

-- Moderator: read everything, then only the audited functions.
GRANT USAGE ON SCHEMA identity, social, dating, market, ledger, ops, app TO nexus_moderator;
GRANT SELECT ON ALL TABLES IN SCHEMA identity, social, dating, market, ledger, ops TO nexus_moderator;
GRANT INSERT ON ops.audit_log, ops.moderation_actions TO nexus_moderator;
GRANT UPDATE (status, updated_at, resolved_at, resolved_by, resolution_note) ON ops.reports TO nexus_moderator;
GRANT EXECUTE ON FUNCTION ops.suspend_user(uuid,uuid,text,text) TO nexus_moderator;
GRANT EXECUTE ON FUNCTION ops.unsuspend_user(uuid,uuid,text,text) TO nexus_moderator;

-- Ledger tables are never writable by the moderator role.
REVOKE INSERT, UPDATE, DELETE ON ledger.journal_entries, ledger.postings, ledger.balances
  FROM nexus_moderator;

-- ============ RLS ============
ALTER TABLE identity.users          ENABLE ROW LEVEL SECURITY;
ALTER TABLE identity.users          FORCE ROW LEVEL SECURITY;
ALTER TABLE identity.devices        ENABLE ROW LEVEL SECURITY;
ALTER TABLE identity.devices        FORCE ROW LEVEL SECURITY;
ALTER TABLE identity.sessions       ENABLE ROW LEVEL SECURITY;
ALTER TABLE identity.sessions       FORCE ROW LEVEL SECURITY;
ALTER TABLE identity.user_settings  ENABLE ROW LEVEL SECURITY;
ALTER TABLE identity.user_settings  FORCE ROW LEVEL SECURITY;
ALTER TABLE identity.account_deletions ENABLE ROW LEVEL SECURITY;
ALTER TABLE identity.account_deletions FORCE ROW LEVEL SECURITY;

ALTER TABLE social.posts            ENABLE ROW LEVEL SECURITY;
ALTER TABLE social.posts            FORCE ROW LEVEL SECURITY;
ALTER TABLE social.post_likes       ENABLE ROW LEVEL SECURITY;
ALTER TABLE social.post_likes       FORCE ROW LEVEL SECURITY;
ALTER TABLE social.comments         ENABLE ROW LEVEL SECURITY;
ALTER TABLE social.comments         FORCE ROW LEVEL SECURITY;
ALTER TABLE social.chats            ENABLE ROW LEVEL SECURITY;
ALTER TABLE social.chats            FORCE ROW LEVEL SECURITY;
ALTER TABLE social.chat_members     ENABLE ROW LEVEL SECURITY;
ALTER TABLE social.chat_members     FORCE ROW LEVEL SECURITY;
ALTER TABLE social.messages         ENABLE ROW LEVEL SECURITY;
ALTER TABLE social.messages         FORCE ROW LEVEL SECURITY;
ALTER TABLE social.blocks           ENABLE ROW LEVEL SECURITY;
ALTER TABLE social.blocks           FORCE ROW LEVEL SECURITY;

ALTER TABLE dating.profiles         ENABLE ROW LEVEL SECURITY;
ALTER TABLE dating.profiles         FORCE ROW LEVEL SECURITY;
ALTER TABLE dating.likes            ENABLE ROW LEVEL SECURITY;
ALTER TABLE dating.likes            FORCE ROW LEVEL SECURITY;
ALTER TABLE dating.matches          ENABLE ROW LEVEL SECURITY;
ALTER TABLE dating.matches          FORCE ROW LEVEL SECURITY;
ALTER TABLE dating.threads          ENABLE ROW LEVEL SECURITY;
ALTER TABLE dating.threads          FORCE ROW LEVEL SECURITY;

ALTER TABLE market.businesses       ENABLE ROW LEVEL SECURITY;
ALTER TABLE market.businesses       FORCE ROW LEVEL SECURITY;
ALTER TABLE market.points_orders    ENABLE ROW LEVEL SECURITY;
ALTER TABLE market.points_orders    FORCE ROW LEVEL SECURITY;

ALTER TABLE ledger.accounts         ENABLE ROW LEVEL SECURITY;
ALTER TABLE ledger.accounts         FORCE ROW LEVEL SECURITY;
ALTER TABLE ledger.balances         ENABLE ROW LEVEL SECURITY;
ALTER TABLE ledger.balances         FORCE ROW LEVEL SECURITY;

-- ---------- identity ----------
CREATE POLICY users_self_read ON identity.users FOR SELECT
  USING (id = app.current_user_id());
CREATE POLICY users_self_update ON identity.users FOR UPDATE
  USING (id = app.current_user_id())
  WITH CHECK (id = app.current_user_id());

CREATE POLICY devices_self ON identity.devices FOR ALL
  USING (user_id = app.current_user_id())
  WITH CHECK (user_id = app.current_user_id());

CREATE POLICY sessions_self ON identity.sessions FOR ALL
  USING (user_id = app.current_user_id())
  WITH CHECK (user_id = app.current_user_id());

CREATE POLICY settings_self ON identity.user_settings FOR ALL
  USING (user_id = app.current_user_id())
  WITH CHECK (user_id = app.current_user_id());

CREATE POLICY deletions_self ON identity.account_deletions FOR ALL
  USING (user_id = app.current_user_id())
  WITH CHECK (user_id = app.current_user_id());

-- ---------- social ----------
-- Published content is world-readable by design (public social).
CREATE POLICY posts_read_published ON social.posts FOR SELECT
  USING (status = 'published' AND deleted_at IS NULL);
CREATE POLICY posts_read_own ON social.posts FOR SELECT
  USING (author_id = app.current_user_id());
CREATE POLICY posts_insert_own ON social.posts FOR INSERT
  WITH CHECK (author_id = app.current_user_id());
CREATE POLICY posts_update_own ON social.posts FOR UPDATE
  USING (author_id = app.current_user_id())
  WITH CHECK (author_id = app.current_user_id());

CREATE POLICY likes_read ON social.post_likes FOR SELECT USING (true);
CREATE POLICY likes_write_own ON social.post_likes FOR ALL
  USING (user_id = app.current_user_id())
  WITH CHECK (user_id = app.current_user_id());

CREATE POLICY comments_read ON social.comments FOR SELECT
  USING (deleted_at IS NULL);
CREATE POLICY comments_own ON social.comments FOR ALL
  USING (author_id = app.current_user_id())
  WITH CHECK (author_id = app.current_user_id());

CREATE POLICY chats_member ON social.chats FOR SELECT
  USING (EXISTS (SELECT 1 FROM social.chat_members m
                  WHERE m.chat_id = id AND m.user_id = app.current_user_id()));
CREATE POLICY members_self ON social.chat_members FOR SELECT
  USING (user_id = app.current_user_id());

CREATE POLICY messages_member_read ON social.messages FOR SELECT
  USING (EXISTS (SELECT 1 FROM social.chat_members m
                  WHERE m.chat_id = messages.chat_id AND m.user_id = app.current_user_id()));
CREATE POLICY messages_send_member ON social.messages FOR INSERT
  WITH CHECK (sender_id = app.current_user_id()
              AND EXISTS (SELECT 1 FROM social.chat_members m
                           WHERE m.chat_id = messages.chat_id
                             AND m.user_id = app.current_user_id()));

CREATE POLICY blocks_self ON social.blocks FOR ALL
  USING (blocker_id = app.current_user_id())
  WITH CHECK (blocker_id = app.current_user_id());

-- ---------- dating ----------
CREATE POLICY dating_self ON dating.profiles FOR ALL
  USING (user_id = app.current_user_id())
  WITH CHECK (user_id = app.current_user_id());
CREATE POLICY dating_discoverable ON dating.profiles FOR SELECT
  USING (enabled AND user_id <> app.current_user_id());

CREATE POLICY dating_likes_self ON dating.likes FOR ALL
  USING (from_user_id = app.current_user_id())
  WITH CHECK (from_user_id = app.current_user_id());
CREATE POLICY dating_likes_received ON dating.likes FOR SELECT
  USING (to_user_id = app.current_user_id());

CREATE POLICY matches_member ON dating.matches FOR SELECT
  USING (app.current_user_id() IN (user_a, user_b));
CREATE POLICY threads_member ON dating.threads FOR SELECT
  USING (EXISTS (SELECT 1 FROM dating.matches m
                  WHERE m.id = match_id AND app.current_user_id() IN (m.user_a, m.user_b)));

-- ---------- market ----------
CREATE POLICY businesses_public_read ON market.businesses FOR SELECT
  USING (status = 'active');
CREATE POLICY businesses_owner ON market.businesses FOR ALL
  USING (owner_id = app.current_user_id())
  WITH CHECK (owner_id = app.current_user_id());

CREATE POLICY orders_owner ON market.points_orders FOR SELECT
  USING (EXISTS (SELECT 1 FROM market.businesses b
                  WHERE b.id = business_id AND b.owner_id = app.current_user_id()));

-- ---------- ledger ----------
CREATE POLICY accounts_owner ON ledger.accounts FOR SELECT
  USING (owner_id = app.current_user_id());
CREATE POLICY balances_owner ON ledger.balances FOR SELECT
  USING (EXISTS (SELECT 1 FROM ledger.accounts a
                  WHERE a.id = account_id AND a.owner_id = app.current_user_id()));

UPDATE identity.schema_version
SET version = 19, applied_at = now(), description = 'rls and grants'
WHERE version = 18;

COMMIT;
```

> `SECURITY DEFINER` functions run with owner rights; set `search_path` is mandatory (done above) to prevent hijacking. Review every new definer function for this.

---

## 12. Query patterns

### 12.1 For You feed (never business)

```sql
-- $1 = viewer township, $2 = limit, $3/$4 = cursor (created_at, id)
SELECT p.id, p.author_id, p.kind, p.body, p.mood, p.township,
       p.created_at, p.like_count, p.comment_count
FROM social.for_you_posts p
LEFT JOIN social.blocks b
       ON b.blocker_id = $5 AND b.blocked_id = p.author_id
WHERE b.blocker_id IS NULL
  AND (p.created_at, p.id) < ($3, $4)
ORDER BY p.created_at DESC, p.id DESC
LIMIT $2;
```

### 12.2 Nearby (township, business posts included, boosts pinned)

Business rules: up to 3 active boosts are pinned for 24 h, then chronological. Two queries composed in the service avoid a non-keyset sort:

```sql
-- pinned boosts (max 3)
SELECT p.*, true AS boosted
FROM social.nearby_posts p
WHERE p.township = $1
  AND p.boost_until > now()
  AND p.kind = 'biz'
ORDER BY p.boost_until DESC
LIMIT 3;

-- chronological remainder
SELECT p.*, false AS boosted
FROM social.nearby_posts p
WHERE p.township = $1
  AND (p.boost_until IS NULL OR p.boost_until <= now())
  AND (p.created_at, p.id) < ($2, $3)
ORDER BY p.created_at DESC, p.id DESC
LIMIT $4;
```

### 12.3 Wallet balance

```sql
SELECT b.balance
FROM ledger.balances b
JOIN ledger.accounts a ON a.id = b.account_id
WHERE a.owner_type = 'business' AND a.owner_id = $1 AND a.code = 'points:wallet';
```

### 12.4 Spend transaction (service-side, exact shape)

```sql
BEGIN;
SET LOCAL app.user_id = $actor;

SELECT b.id
FROM market.businesses b
WHERE b.owner_id = $actor AND b.status = 'active'
FOR SHARE;

SELECT bal.balance
FROM ledger.balances bal
JOIN ledger.accounts a ON a.id = bal.account_id
WHERE a.owner_type = 'business' AND a.owner_id = $business
  AND a.code = 'points:wallet'
FOR UPDATE;

-- guard in application: balance >= cost

INSERT INTO ledger.journal_entries
  (id, kind, idempotency_key, ref_type, ref_id, memo, created_by)
VALUES ($entry, 'business_post', $idem, 'post', $post, 'business post', $actor);

INSERT INTO ledger.postings (id, entry_id, account_id, amount) VALUES
  ($p1, $entry, $wallet_account, -$cost),
  ($p2, $entry, $platform_revenue, $cost);

UPDATE ledger.balances SET balance = balance - $cost WHERE account_id = $wallet_account;

INSERT INTO social.posts (...);
INSERT INTO ops.outbox (id, topic, payload) VALUES ($oid, 'post.created', $payload);
COMMIT;
```

The deferred constraint trigger verifies the entry sums to zero at commit.

### 12.5 Ledger reconciliation (nightly + on demand)

```sql
-- 1. Any account whose cached balance disagrees with its postings
SELECT a.id, a.owner_type, a.owner_id, a.code,
       bal.balance AS cached,
       coalesce(sum(p.amount), 0) AS computed
FROM ledger.accounts a
JOIN ledger.balances bal ON bal.account_id = a.id
LEFT JOIN ledger.postings p ON p.account_id = a.id
GROUP BY a.id, a.owner_type, a.owner_id, a.code, bal.balance
HAVING bal.balance <> coalesce(sum(p.amount), 0);

-- 2. Global conservation: must return 0
SELECT coalesce(sum(amount), 0) AS global_sum FROM ledger.postings;

-- 3. Unbalanced entries (should be impossible)
SELECT entry_id, sum(amount)
FROM ledger.postings
GROUP BY entry_id
HAVING sum(amount) <> 0;
```

---

## 13. Retention and deletion

Implemented by `cmd/worker` job `retention` (hourly) with these rules:

| Data | Rule | Action |
|---|---|---|
| Expired sessions | `expires_at < now() - 7d` | DELETE |
| Idempotency keys | `expires_at < now()` | DELETE |
| Processed outbox | `processed_at < now() - 7d` | DELETE |
| Pending media | `status='pending' AND created_at < now() - 24h` | DELETE row + R2 object |
| Deleted post media | post `deleted_at < now() - 30d` | DELETE R2 objects, mark media deleted |
| Reports | `resolved_at < now() - 12 months` | DELETE (aggregate counts kept) |
| Moderation actions | `created_at < now() - 24 months` | DELETE |
| Audit log | `created_at < now() - 24 months` | Archive to R2, then DELETE |
| Messages | user deletion | body → NULL, media unlinked |
| Account deletion | 30 days after request | Anonymize (see below) |
| Ledger | 5 years | Never deleted; pseudonymized owner |

Account deletion (`identity.account_deletions` → `completed`):

1. Set `users.status='deleted'`, `deleted_at=now()`.
2. Replace `custom_id` with `deleted_<short-uuid>`, `display_name='Deleted user'`, `bio=NULL`, `avatar_key=NULL`, `township=NULL`.
3. Delete `oauth_identities`, `devices`, `sessions`, `user_settings`, `dating.*`, `social.post_likes/comments` authored by the user.
4. Posts: `author_id` kept (FK), body replaced with `[deleted]`, media unlinked, `status='deleted'`.
5. Messages: body NULL.
6. Keep `ledger` postings and `market.points_orders` (financial records) with the pseudonymous user id.
7. Write `ops.audit_log` entry `user.delete_completed`.
8. Legal hold (`ops.legal_holds.released_at IS NULL`) blocks steps 2–4 and records the hold.

Retention SQL example (job):

```sql
DELETE FROM identity.sessions WHERE expires_at < now() - interval '7 days';
DELETE FROM ops.idempotency_keys WHERE expires_at < now();
DELETE FROM ops.outbox WHERE processed_at < now() - interval '7 days';
DELETE FROM ops.reports WHERE resolved_at < now() - interval '12 months';
```

---

## 14. Partitioning (when thresholds are crossed)

Trigger: a table exceeds ~20M rows or 50 GB.

```sql
-- Example: monthly partitions for messages (run as a new migration)
CREATE TABLE social.messages_p (
  LIKE social.messages INCLUDING DEFAULTS INCLUDING CONSTRAINTS
) PARTITION BY RANGE (created_at);

CREATE TABLE social.messages_2027_01 PARTITION OF social.messages_p
  FOR VALUES FROM ('2027-01-01') TO ('2027-02-01');
```

Do **not** partition speculatively. Partitioning changes index/constraint behavior and must be rehearsed on staging with production-shaped data.

---

## 15. Backup and restore

### 15.1 Policy

| Item | Value |
|---|---|
| Tool | pgBackRest |
| Full backup | daily 02:00 Asia/Yangon |
| Differential | every 6 h |
| WAL archiving | continuous (`archive_mode=on`) |
| Retention | 14 daily, 8 weekly, 6 monthly |
| Destination | S3-compatible bucket (R2), separate credentials |
| Encryption | `repo-cipher-type=aes-256-cbc` with a passphrase stored in the secret manager |
| Restore drill | monthly, into a throwaway instance, verified with row counts + ledger checksum |

`/etc/pgbackrest/pgbackrest.conf`:

```ini
[global]
repo1-type=s3
repo1-s3-endpoint=<accountid>.r2.cloudflarestorage.com
repo1-s3-bucket=nexus-pgbackup
repo1-s3-region=auto
repo1-s3-key=<access-key>
repo1-s3-key-secret=<secret-key>
repo1-cipher-type=aes-256-cbc
repo1-cipher-pass=<from-secret-manager>
repo1-retention-full=14
repo1-retention-diff=8
repo1-retention-archive=6
process-max=2
log-level-console=info

[nexus]
pg1-path=/var/lib/postgresql/16/main
pg1-port=5432
pg1-user=nexus_backup
```

Commands:

```bash
sudo -u postgres pgbackrest --stanza=nexus stanza-create
sudo -u postgres pgbackrest --stanza=nexus check
sudo -u postgres pgbackrest --stanza=nexus --type=full backup
sudo -u postgres pgbackrest --stanza=nexus info

# restore into a scratch cluster (never over production without an explicit order)
sudo -u postgres pgbackrest --stanza=nexus --delta \
  --pg1-path=/var/lib/postgresql/16/restore restore
```

### 15.2 Restore verification (every drill)

```sql
-- after restore
SELECT version FROM identity.schema_version;                  -- expected current
SELECT count(*) FROM identity.users;                          -- compare to pre-restore
SELECT coalesce(sum(amount),0) FROM ledger.postings;          -- must be 0
SELECT count(*) FROM ledger.balances WHERE balance < 0;       -- must be 0
SELECT count(*) FROM (
  SELECT entry_id FROM ledger.postings GROUP BY 1 HAVING sum(amount) <> 0
) x;                                                          -- must be 0
```

Record the drill in `evidence/DR-YYYY-MM.md` with timestamps, sizes, and RTO measured.

---

## 16. Migration checklist (per change)

- [ ] Number is next after current `schema_version`.
- [ ] Runs cleanly on an empty database in CI.
- [ ] Runs cleanly on a production-shaped snapshot (staging).
- [ ] Backward compatible with the currently deployed binary (expand step).
- [ ] Indexes created without long locks (`CONCURRENTLY` in a separate no-tx migration).
- [ ] Constraints validated separately (`NOT VALID` then `VALIDATE CONSTRAINT`) for large tables.
- [ ] Rollback/forward-fix plan written.
- [ ] `schema_version` updated in the same transaction.
- [ ] `evidence/migration-<n>.md` records duration, locks observed, and checksum.

---

## 17. Schema invariants worth testing directly

These are SQL-level tests in `backend/tests/integration/schema_test.go`:

1. Inserting `kind='biz'` without `business_id` fails.
2. Inserting `kind='biz'` with a business owned by another user fails.
3. Inserting a business post with a reach different from the business's reach fails.
4. Inserting a ledger posting that unbalances an entry fails at commit.
5. Updating a balance below zero fails.
6. Updating/deleting a posting fails.
7. Updating/deleting an audit row fails.
8. Enabling a dating profile without `age_confirmed_at` fails.
9. A second active device row with the same `device_key_hash` fails.
10. `social.for_you_posts` never returns `kind='biz'` (property test over seeded data).

---

**Next:** [04-BACKEND.md](04-BACKEND.md)
