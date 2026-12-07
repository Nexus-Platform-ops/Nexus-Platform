# Part 02 — Project Building: Repository, Local Environment, Workflow

**Depends on:** 00, 01
**Feeds:** 03, 04, 06

This part gets a new engineer from a clean Windows machine to a running stack, tests, and a merged PR. It is written against the actual developer machine (Git Bash, Docker Desktop, WSL Redis, portable GCC) and avoids tools that are not installed (`make`, `python`, `psql` on PATH).

---

## 1. Repository layout

One Go module, one Flutter app, one dashboard, shared contracts.

```text
nexus/
├── go.work                          # workspace: ./backend ./tools
├── backend/
│   ├── go.mod                       # module nexus
│   ├── cmd/
│   │   ├── bff/main.go              # public GraphQL + auth REST + WS
│   │   ├── social/main.go           # identity/social/market/ledger/ops
│   │   ├── dating/main.go           # dating domain
│   │   ├── worker/main.go           # outbox, scan, push, retention, rollup
│   │   ├── migrate/main.go          # forward-only migrations
│   │   └── seed/main.go             # local/staging fixtures
│   ├── internal/
│   │   ├── config/                  # env parsing + validation
│   │   ├── platform/                # server, logging, tracing, health
│   │   ├── auth/                    # Google/Apple verify, JWT, sessions
│   │   ├── identity/                # users, devices, onboarding
│   │   ├── social/                  # posts, feeds, chat, growth
│   │   ├── dating/                  # profiles, matches, threads
│   │   ├── market/                  # businesses, verification, boost
│   │   ├── ledger/                  # double-entry engine
│   │   ├── ops/                     # reports, moderation, audit, config
│   │   ├── media/                   # presign, scan pipeline
│   │   ├── notify/                  # FCM/APNs
│   │   ├── pricing/                 # reach → points
│   │   └── gen/                     # gqlgen output (generated, committed)
│   ├── graph/
│   │   ├── schema/*.graphql         # public SDL
│   │   ├── admin/*.graphql          # admin SDL
│   │   ├── gqlgen.yml
│   │   └── resolver/
│   ├── migrations/                  # 012_*.sql … (001-011 already applied)
│   ├── tests/
│   │   ├── integration/             # build tag: integration
│   │   └── contract/                # schema compatibility
│   └── deploy/
│       ├── init-roles.sql
│       ├── systemd/
│       ├── nginx/
│       └── scripts/
├── apps/mobile/                     # Flutter
│   ├── lib/
│   │   ├── app/                     # router, theme, bootstrap
│   │   ├── core/                    # env, http, graphql, storage, errors
│   │   ├── features/                # auth, feed, composer, chat, profile,
│   │   │                            # business, dating, growth, settings
│   │   ├── graphql/                 # .graphql ops + generated
│   │   └── l10n/                    # app_en.arb, app_my.arb
│   ├── test/                        # unit + widget + golden
│   ├── integration_test/
│   └── android/ ios/
├── apps/dashboard/                  # React + Vite + TS
│   ├── src/
│   │   ├── pages/                   # overview, users, moderation, business…
│   │   ├── components/
│   │   ├── graphql/
│   │   └── lib/
│   └── vite.config.ts
├── contracts/
│   ├── schema.graphql               # exported SDL (source of truth for codegen)
│   └── admin.graphql
├── deploy/
│   ├── docker-compose.dev.yml
│   ├── docker-compose.prod.yml
│   └── nginx/
├── scripts/
│   ├── dev-db.sh
│   ├── test-integration.sh
│   ├── race.sh
│   ├── gen.sh
│   └── check-generated.sh
├── evidence/                        # gate evidence, one file per item
├── docs/production-guide/           # this set
└── .github/workflows/
```

**Generated code is committed** (`internal/gen`, Flutter `graphql/generated`, dashboard `src/graphql/generated`). CI fails if regeneration produces a diff.

---

## 2. Toolchain on the Windows host

| Tool | Path / command | Notes |
|---|---|---|
| Git Bash | `C:\Program Files\Git\bin\bash.exe` | Use for all commands in this part |
| Go | `go` (1.27.4) | Build Linux binaries locally; do not build on prod host |
| GCC for `-race` | `%LOCALAPPDATA%\winlibs-gcc\mingw64\bin\gcc.exe` | `CGO_ENABLED=1 CC=… CXX=… go test -race` |
| Docker CLI | `C:\Users\KoMaw\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe` | Not on PATH; alias or full path |
| Postgres client | `C:\Program Files\PostgreSQL\16\bin\psql.exe` | Flags **before** the URL |
| Redis | WSL: `wsl -e bash -c "redis-cli ping"` | Bound 127.0.0.1:6379 |
| Flutter | `flutter` (3.50.x local / 3.47.x CI) | No emulator; Windows/Chrome targets and USB device |
| Node | `node` 22 LTS | Dashboard + codegen |
| Android SDK | `ANDROID_HOME` set | Build-tools 34/35/36 |
| `make` | **absent** | Run scripts directly |
| Python | **absent** from PATH | Coverage gate is CI-only |

Shell setup (append to `~/.bashrc`):

```bash
# ~/.bashrc — Nexus dev helpers
export DOCKER=/c/Users/KoMaw/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe
export PSQL="/c/Program Files/PostgreSQL/16/bin/psql.exe"
export CC=/c/Users/KoMaw/AppData/Local/winlibs-gcc/mingw64/bin/gcc.exe
export CXX=/c/Users/KoMaw/AppData/Local/winlibs-gcc/mingw64/bin/g++.exe
alias dk="$DOCKER"
```

---

## 3. First-run bootstrap

```bash
# 1. Clone and enter
git clone git@github.com:Nexus-Platform-ops/NexusHub.git nexus
cd nexus

# 2. Tool versions
go version            # expect go1.27.x
node --version        # v22.x
flutter --version     # 3.50.x local

# 3. Start Postgres + Redis
dk compose -f deploy/docker-compose.dev.yml up -d
wsl -e bash -c "redis-cli ping"   # PONG

# 4. Create roles and database (idempotent)
"$PSQL" -v ON_ERROR_STOP=1 -U postgres -h 127.0.0.1 -p 5434 \
  -f backend/deploy/init-roles.sql
"$PSQL" -U postgres -h 127.0.0.1 -p 5434 -c "CREATE DATABASE nexus_dev OWNER nexus_owner;"

# 5. Apply migrations
cd backend
go run ./cmd/migrate up

# 6. Seed local data
go run ./cmd/seed --profile=local

# 7. Generate code
cd ..
bash scripts/gen.sh
```

> The dev container publishes **5434** (not 5432) because a native Postgres 16 service owns 5432 on this machine. Never point dev at 5432.

---

## 4. Development compose file

`deploy/docker-compose.dev.yml`:

```yaml
name: nexus-dev

services:
  postgis:
    image: postgis/postgis:16-3.4
    container_name: nexus-postgis
    restart: "no"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set in .env.local}
      POSTGRES_DB: nexus_dev
      POSTGRES_INITDB_ARGS: "--data-checksums"
    ports:
      - "127.0.0.1:5434:5432"
    volumes:
      - nexus_pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d nexus_dev"]
      interval: 5s
      timeout: 3s
      retries: 20
    command:
      - postgres
      - -c
      - shared_buffers=256MB
      - -c
      - max_connections=100
      - -c
      - log_min_duration_statement=200

  redis:
    image: redis:7-alpine
    container_name: nexus-redis
    restart: "no"
    ports:
      - "127.0.0.1:6380:6379"
    command: ["redis-server", "--appendonly", "yes", "--appendfsync", "everysec"]
    volumes:
      - nexus_redis:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  nexus_pgdata:
  nexus_redis:
```

The container Redis is optional if the WSL instance is already running; use `NEXUS_REDIS_ADDR=127.0.0.1:6379` then.

> Image builds are blocked offline on this host (`apk add` cannot reach the Alpine CDN). Do not run `docker compose build`; use published images. Application images are built in CI only.

---

## 5. Environment configuration

`backend/.env.example` (committed; no real secrets):

```dotenv
# --- runtime ---
NEXUS_ENV=local
NEXUS_HTTP_ADDR=:8080
NEXUS_BFF_HTTP_ADDR=:8080
NEXUS_SOCIAL_HTTP_ADDR=127.0.0.1:8081
NEXUS_DATING_HTTP_ADDR=127.0.0.1:8082
NEXUS_LOG_LEVEL=debug

# --- data ---
NEXUS_DB_DSN=postgres://nexus_app:dev_app@127.0.0.1:5434/nexus_dev?sslmode=disable
NEXUS_DB_MIGRATE_DSN=postgres://nexus_owner:dev_owner@127.0.0.1:5434/nexus_dev?sslmode=disable
NEXUS_DB_MAX_CONNS=10
NEXUS_REDIS_ADDR=127.0.0.1:6379

# --- auth ---
NEXUS_GOOGLE_CLIENT_IDS=web-client-id,android-client-id
NEXUS_APPLE_AUDIENCE=mm.nexus.app
NEXUS_JWT_PRIVATE_KEY_FILE=./secrets/jwt_ed25519.pem
NEXUS_JWT_ISSUER=https://api.nexus.mm
NEXUS_ACCESS_TTL=15m
NEXUS_REFRESH_TTL=720h

# --- internal ---
NEXUS_INTERNAL_TOKEN=dev-internal-token
NEXUS_SOCIAL_URL=http://127.0.0.1:8081
NEXUS_DATING_URL=http://127.0.0.1:8082

# --- media ---
NEXUS_S3_ENDPOINT=https://<accountid>.r2.cloudflarestorage.com
NEXUS_S3_BUCKET=nexus-dev
NEXUS_S3_REGION=auto
NEXUS_S3_ACCESS_KEY_ID=
NEXUS_S3_SECRET_ACCESS_KEY=
NEXUS_CDN_BASE=https://cdn-dev.nexus.mm

# --- push ---
NEXUS_FCM_PROJECT_ID=
NEXUS_FCM_SERVICE_ACCOUNT_FILE=./secrets/fcm.json
```

Config rules:

- Parsed once at boot into a struct; unknown/missing required vars fail fast with a readable error.
- Values are typed (`time.Duration`, `int`), never re-parsed at call sites.
- **Secrets never have defaults.** If a required secret is empty, boot fails.
- `NEXUS_ENV` changes defaults only for non-secrets (log format, debug endpoints).

```go
// backend/internal/config/config.go (excerpt)
type Config struct {
    Env        string        `env:"NEXUS_ENV" default:"local"`
    HTTPAddr   string        `env:"NEXUS_HTTP_ADDR" default:":8080"`
    DBDSN      string        `env:"NEXUS_DB_DSN" required:"true"`
    RedisAddr  string        `env:"NEXUS_REDIS_ADDR" required:"true"`
    JWTKeyFile string        `env:"NEXUS_JWT_PRIVATE_KEY_FILE" required:"true"`
    AccessTTL  time.Duration `env:"NEXUS_ACCESS_TTL" default:"15m"`
    RefreshTTL time.Duration `env:"NEXUS_REFRESH_TTL" default:"720h"`
    GoogleIDs  []string      `env:"NEXUS_GOOGLE_CLIENT_IDS" required:"true"`
}
```

Use `github.com/caarlos0/env/v11` + `go-playground/validator` or a 60-line custom loader. Whichever is chosen, keep the failure messages non-secret.

---

## 6. Running the stack

Native processes (fast iteration):

```bash
# terminal 1 — social
cd backend && go run ./cmd/social

# terminal 2 — dating
cd backend && go run ./cmd/dating

# terminal 3 — bff
cd backend && go run ./cmd/bff

# terminal 4 — worker (optional)
cd backend && go run ./cmd/worker

# terminal 5 — Flutter
cd apps/mobile
flutter run --flavor dev -t lib/main_dev.dart \
  --dart-define=API_BASE=http://10.0.2.2:8080 \
  --dart-define=WS_BASE=ws://10.0.2.2:8080
```

Android device over USB: `adb reverse tcp:8080 tcp:8080` then `API_BASE=http://127.0.0.1:8080`. Reinstalling the app drops the reverse mapping — re-run it.

Desktop/Chrome target (no emulator needed):

```bash
flutter run -d chrome --dart-define=API_BASE=http://127.0.0.1:8080
```

Dashboard:

```bash
cd apps/dashboard
npm ci
npm run dev   # http://localhost:5173, proxies /admin/graphql to :8080
```

Health checks:

```bash
curl -fsS http://127.0.0.1:8080/healthz        # {"status":"ok"}
curl -fsS http://127.0.0.1:8080/readyz         # checks DB+Redis, 503 if not ready
```

---

## 7. Migrations

Forward-only. Never edit an applied file.

```bash
cd backend

go run ./cmd/migrate up            # apply all pending
go run ./cmd/migrate up --to=014   # stop at version
go run ./cmd/migrate status        # applied/pending table
go run ./cmd/migrate validate      # checksums of applied files
```

Rules:

1. File name: `NNN_short_name.sql`, next number after the current `identity.schema_version` (currently **011**, so start at `012`).
2. Each file is wrapped by the runner in a transaction; no `CONCURRENTLY` inside (use a separate `--no-tx` file for index builds).
3. Every migration updates `identity.schema_version`.
4. Destructive change = two releases (expand, then contract).
5. A migration must be tested against a **fresh** database in CI, not only an accumulated local one.

```sql
-- backend/migrations/012_identity_core.sql
BEGIN;

CREATE TABLE identity.users (...);

UPDATE identity.schema_version SET version = 12, applied_at = now();

COMMIT;
```

### 7.1 Fresh-database check (must pass before push)

Local `nexus_ci_cov` accumulates rows and hides ordering/ID assumptions. Verify on a throwaway container:

```bash
dk run -d --name nexus-fresh -e POSTGRES_PASSWORD=fresh \
  -p 127.0.0.1:55432:5432 postgis/postgis:16-3.4

"$PSQL" -U postgres -h 127.0.0.1 -p 55432 -f backend/deploy/init-roles.sql
"$PSQL" -U postgres -h 127.0.0.1 -p 55432 -c "CREATE DATABASE nexus_fresh OWNER nexus_owner;"

cd backend
NEXUS_DB_MIGRATE_DSN='postgres://nexus_owner:fresh_owner@127.0.0.1:55432/nexus_fresh?sslmode=disable' \
  go run ./cmd/migrate up
NEXUS_DB_MIGRATE_DSN='postgres://nexus_owner:fresh_owner@127.0.0.1:55432/nexus_fresh?sslmode=disable' \
  go run ./cmd/seed --profile=test

# run the full test suite against it, then remove
"$PSQL" -U postgres -h 127.0.0.1 -p 55432 -c "DROP DATABASE nexus_fresh;"
dk rm -f nexus-fresh
```

---

## 8. Seeding

`cmd/seed` is deterministic (fixed UUID namespace, fixed clock offset) so tests can assert IDs.

| Profile | Contents | Used by |
|---|---|---|
| `local` | 20 users, 3 businesses, 200 posts, 5 chats, 2 groups, 2 events | Manual dev |
| `test` | 5 users, 1 business, 20 posts, 2 chats | Integration tests |
| `staging` | 200 users, 20 businesses, 2k posts, media placeholders | Staging |

```bash
go run ./cmd/seed --profile=test --reset   # truncates app schemas
```

`--reset` refuses to run when `NEXUS_ENV=production`.

---

## 9. Tests and checks

### 9.1 Fast loop

```bash
cd backend
gofmt -l . | tee /tmp/fmt.out; test ! -s /tmp/fmt.out
go vet ./...
go test ./...                      # unit tests, no external deps
```

`staticcheck` and `govulncheck` run in CI (and optionally locally):

```bash
go run honnef.co/go/tools/cmd/staticcheck@latest ./...
go run golang.org/x/vuln/cmd/govulncheck@latest ./...
```

### 9.2 Race detector on Windows

```bash
cd backend
CGO_ENABLED=1 \
CC="$LOCALAPPDATA/winlibs-gcc/mingw64/bin/gcc.exe" \
CXX="$LOCALAPPDATA/winlibs-gcc/mingw64/bin/g++.exe" \
go test -race ./...
```

The race runtime needs winlibs (zig's import libs lack `WakeByAddressAll`).

### 9.3 Integration suite

Requires Postgres + Redis + migrated DB:

```bash
export TEST_SOCIAL_URL=http://127.0.0.1:8081
export TEST_DATING_URL=http://127.0.0.1:8082
export TEST_DATABASE_URL='postgres://postgres:postgres@127.0.0.1:5434/nexus_test?sslmode=disable'
export TEST_APP_DATABASE_URL='postgres://nexus_app:dev_app@127.0.0.1:5434/nexus_test?sslmode=disable'
export TEST_MODERATOR_DATABASE_URL='postgres://nexus_moderator:dev_mod@127.0.0.1:5434/nexus_test?sslmode=disable'
export TEST_REDIS_ADDR=127.0.0.1:6379

cd backend
go test -tags=integration ./tests/integration/... -count=1
```

Fixture uses Redis DB 15. Tests must isolate by truncating their own tables, not by assuming empty DB.

### 9.4 Flutter

```bash
cd apps/mobile
flutter pub get
flutter analyze --fatal-infos
dart format --output=none --set-exit-if-changed lib test
flutter test
flutter build apk --debug
```

**Known local failure:** three `my-MM` golden tests fail with ~0.3–0.5% pixel diff on this Windows host because the Myanmar font is not installed. Treat them as environmental, verify the rest, delete `test/failures/`, and **never regenerate goldens here** — CI is the reference.

### 9.5 Dashboard

```bash
cd apps/dashboard
npm ci
npm run lint
npm run typecheck
npm run test
npm run build
```

### 9.6 One-shot pre-push (no make)

`scripts/preflight.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
bash scripts/check-generated.sh
( cd backend && gofmt -l . | (! grep .) && go vet ./... && go test ./... )
( cd apps/mobile && flutter analyze --fatal-infos && flutter test --exclude-tags=golden-my )
( cd apps/dashboard && npm run typecheck && npm run build )
echo "preflight OK"
```

Run it before every push. CI repeats it from a clean checkout.

---

## 10. Code generation

```bash
# backend: gqlgen + sqlc (if used)
cd backend && go generate ./...

# contracts: export SDL from the running BFF schema
bash scripts/export-schema.sh

# Flutter: graphql_codegen
cd apps/mobile && dart run build_runner build --delete-conflicting-outputs

# dashboard: graphql-codegen
cd apps/dashboard && npm run codegen
```

CI runs generation and fails on any diff:

```bash
bash scripts/gen.sh
git diff --exit-code
```

---

## 11. Git workflow

1. Branch from `main`: `feat/business-post-pricing`.
2. Commit in small logical units, Conventional Commits.
3. Push, open PR, fill the template (what/why/risk/rollback/evidence).
4. CI must be green: `verify` (Go, Flutter, dashboard), `schema-compat`, `secret-scan`.
5. Squash only if the branch history is noise; never amend pushed commits.
6. After merge, deploy from `main` via the release workflow; attach the CI run to the evidence file.

PR template (`.github/pull_request_template.md`):

```markdown
## What
## Why
## Risk / blast radius
## Migration (if any) — expand/contract plan
## Rollback
## Evidence
- CI run:
- Manual checks (commands + output):
## Screenshots (UI only)
```

---

## 12. Common failures and fixes

| Symptom | Cause | Fix |
|---|---|---|
| `role "nexus_owner" already exists` on fresh DB | Roles are cluster-wide | Run `init-roles.sql` once per cluster; create DB with `OWNER nexus_owner` |
| API cannot connect to DB | Dev container publishes 5434 | Use `127.0.0.1:5434`; do not use `.env`'s 5432 |
| `docker compose build` fails `apk add` | Offline/no outbound | Build images in CI; local runs use prebuilt images |
| `go test -race` fails `WakeByAddressAll` | Wrong CC | Use winlibs gcc, not zig |
| Flutter golden diff on 3 my-MM tests | Myanmar font missing locally | Environmental; verify other tests; never regenerate here |
| `unexpected EOF while looking for matching '"'` | Windows path ending in `\` inside quotes | Use forward slashes |
| psql ignores `-c`/flags | Flags after URL | Put flags before the DB URL |
| `adb reverse` stops working after reinstall | Mapping dropped | Re-run `adb reverse tcp:8080 tcp:8080` |
| Flutter web blank first load | Dev server warm-up | Reload once; known local behavior |
| Postgres container down after reboot | restart policy `no` | `dk start nexus-postgis` |

---

## 13. Definition of done for a code change

- [ ] Unit tests cover new branches; integration test for any SQL/behavior change.
- [ ] Migration tested on a fresh DB.
- [ ] Generated code regenerated and committed.
- [ ] `scripts/preflight.sh` passes.
- [ ] Contract change documented in Part 05 and versioned.
- [ ] Evidence file updated with commit SHA and CI run.
- [ ] Rollback note written for schema/auth/money changes.

---

**Next:** [03-DATABASE.md](03-DATABASE.md)
