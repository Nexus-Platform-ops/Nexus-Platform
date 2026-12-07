# Part 09 — Infrastructure, CI/CD, and Deployment

**Depends on:** 02, 03, 04
**Feeds:** 10, 13

Target: one Ubuntu 24.04 VPS (`149.28.136.202`) running Nginx, Postgres 16/PostGIS, Redis 7, and the Nexus services, with CI-built artifacts and a reversible deploy. This is a deliberate cost choice (D-016); the guide names the upgrade triggers.

---

## 1. Host layout

```
/opt/nexus/
├── releases/<sha>/            # immutable artifacts per release
│   ├── bin/{bff,social,dating,worker,migrate}
│   ├── migrations/
│   └── deploy/
├── slots/
│   ├── bff-blue  -> releases/<sha>
│   └── bff-green -> releases/<sha>
├── current -> releases/<sha>
└── state/active-bff-slot

/etc/nexus/
├── api.env                    # shared secrets/config, mode 600, owner nexus
├── bff-blue.env               # NEXUS_BFF_HTTP_ADDR=127.0.0.1:9080
├── bff-green.env              # NEXUS_BFF_HTTP_ADDR=127.0.0.1:9081
├── admin.env                  # NEXUS_ADMIN_HTTP_ADDR=127.0.0.1:8090
└── jwt/ed25519.pem

/var/lib/nexus/                # runtime data (none by default)
/var/log/nexus/                # only if not using journald
/var/www/nexus-admin/          # dashboard static releases
```

Dedicated system user:

```bash
sudo useradd --system --home /opt/nexus --shell /usr/sbin/nologin nexus
sudo install -d -o nexus -g nexus -m 750 /opt/nexus /etc/nexus /var/lib/nexus
```

---

## 2. Provisioning (fresh host)

```bash
#!/usr/bin/env bash
# deploy/scripts/provision-host.sh   (run as root on a fresh Ubuntu 24.04)
set -euo pipefail

apt-get update
DEBIAN_FRONTEND=noninteractive apt-get upgrade -y
apt-get install -y \
  nginx postgresql-16 postgresql-16-postgis-3 redis-server \
  ufw fail2ban chrony unattended-upgrades curl jq ca-certificates \
  prometheus-node-exporter postgresql-contrib

# Swap (2 GB) for build spikes and memory pressure
if ! swapon --show | grep -q '/swapfile'; then
  fallocate -l 2G /swapfile
  chmod 600 /swapfile
  mkswap /swapfile
  swapon /swapfile
  echo '/swapfile none swap sw 0 0' >> /etc/fstab
  sysctl -w vm.swappiness=10
  echo 'vm.swappiness=10' > /etc/sysctl.d/99-nexus.conf
fi

# Firewall: SSH + HTTP/S only
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw --force enable

# Time sync
systemctl enable --now chrony

# Unattended security updates (no automatic reboot)
dpkg-reconfigure -f noninteractive unattended-upgrades

# SSH hardening (keep key auth working; verify before closing the session)
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config
sshd -t && systemctl reload ssh

# fail2ban for SSH
cat >/etc/fail2ban/jail.d/sshd.local <<'EOF'
[sshd]
enabled = true
maxretry = 5
findtime = 10m
bantime = 1h
EOF
systemctl enable --now fail2ban

# Kernel/network tuning for Postgres + Nginx
cat >/etc/sysctl.d/99-nexus-net.conf <<'EOF'
net.core.somaxconn = 4096
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.ip_local_port_range = 10240 65000
net.ipv4.tcp_tw_reuse = 1
fs.file-max = 200000
EOF
sysctl --system
```

**Order of operations for SSH:** add your key, verify a second session works, *then* disable password auth. Never lock yourself out.

---

## 3. systemd units

`/etc/systemd/system/nexus-bff@.service`:

```ini
[Unit]
Description=Nexus GraphQL BFF (%i)
After=network-online.target postgresql.service redis-server.service
Wants=network-online.target

[Service]
Type=simple
User=nexus
Group=nexus
EnvironmentFile=/etc/nexus/api.env
EnvironmentFile=/etc/nexus/bff-%i.env
ExecStart=/opt/nexus/slots/bff-%i/bin/bff
Restart=always
RestartSec=2
TimeoutStopSec=25
KillSignal=SIGTERM
LimitNOFILE=65535

# Hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/nexus
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictSUIDSGID=true
LockPersonality=true
MemoryDenyWriteExecute=true
SystemCallArchitectures=native

[Install]
WantedBy=multi-user.target
```

`nexus-social.service`, `nexus-dating.service`, `nexus-worker.service` follow the same shape with `ExecStart=/opt/nexus/current/bin/<svc>` and their own env. The worker is single-instance:

```ini
[Service]
Type=simple
ExecStart=/opt/nexus/current/bin/worker
Restart=always
RestartSec=5
TimeoutStopSec=40
```

Enable:

```bash
sudo systemctl daemon-reload
sudo systemctl enable nexus-bff@blue nexus-social nexus-dating nexus-worker
sudo systemctl start  nexus-bff@blue nexus-social nexus-dating nexus-worker
```

Logs:

```bash
journalctl -u nexus-bff@blue -f
journalctl -u nexus-social --since "15 min ago" -p warning
```

journald limits (`/etc/systemd/journald.conf.d/nexus.conf`):

```ini
[Journal]
SystemMaxUse=2G
SystemKeepFree=1G
MaxRetentionSec=30day
RateLimitIntervalSec=30s
RateLimitBurst=10000
```

---

## 4. Nginx

### 4.1 Main config

`/etc/nginx/nginx.conf` (relevant parts):

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;
server_tokens off;

events { worker_connections 4096; multi_accept on; }

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    sendfile on;
    tcp_nopush on;
    keepalive_timeout 65;
    client_max_body_size 2m;

    log_format nexus '$remote_addr - $host [$time_local] "$request" $status '
                     '$body_bytes_sent rt=$request_time uct=$upstream_connect_time '
                     'urt=$upstream_response_time rid=$request_id';
    access_log /var/log/nginx/access.log nexus;

    # Real client IP from Cloudflare
    set_real_ip_from 173.245.48.0/20;
    set_real_ip_from 103.21.244.0/22;
    set_real_ip_from 103.22.200.0/22;
    set_real_ip_from 103.31.4.0/22;
    set_real_ip_from 141.101.64.0/18;
    set_real_ip_from 108.162.192.0/18;
    set_real_ip_from 190.93.240.0/20;
    set_real_ip_from 188.114.96.0/20;
    set_real_ip_from 197.234.240.0/22;
    set_real_ip_from 198.41.128.0/17;
    set_real_ip_from 162.158.0.0/15;
    set_real_ip_from 104.16.0.0/13;
    set_real_ip_from 104.24.0.0/14;
    set_real_ip_from 172.64.0.0/13;
    set_real_ip_from 131.0.72.0/22;
    set_real_ip_from 2400:cb00::/32;
    set_real_ip_from 2606:4700::/32;
    set_real_ip_from 2803:f800::/32;
    set_real_ip_from 2405:b500::/32;
    set_real_ip_from 2405:8100::/32;
    set_real_ip_from 2a06:98c0::/29;
    set_real_ip_from 2c0f:f248::/32;
    real_ip_header CF-Connecting-IP;

    # Rate limit zones
    limit_req_zone $binary_remote_addr zone=auth:10m    rate=10r/m;
    limit_req_zone $binary_remote_addr zone=gql:10m     rate=300r/m;
    limit_req_zone $binary_remote_addr zone=upload:10m  rate=20r/m;
    limit_conn_zone $binary_remote_addr zone=conn_per_ip:10m;

    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

`/etc/nginx/nexus/upstreams.conf` (rewritten by deploy, included by the API server):

```nginx
upstream nexus_bff {
    server 127.0.0.1:9080 max_fails=2 fail_timeout=5s;   # active slot
    keepalive 32;
}
upstream nexus_admin_api {
    server 127.0.0.1:8090;
    keepalive 8;
}
```

### 4.2 API server

```nginx
# /etc/nginx/sites-enabled/api.conf
server {
    listen 80;
    server_name api.nexus.mm;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.nexus.mm;

    ssl_certificate     /etc/nginx/tls/origin.pem;
    ssl_certificate_key /etc/nginx/tls/origin.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:20m;
    ssl_session_timeout 1d;

    include /etc/nginx/nexus/upstreams.conf;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "no-referrer" always;
    add_header Permissions-Policy "geolocation=(), camera=(), microphone=()" always;

    limit_conn conn_per_ip 40;

    location = /graphql {
        limit_req zone=gql burst=60 nodelay;
        proxy_pass http://nexus_bff;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Request-Id $request_id;
        proxy_read_timeout 30s;
    }

    location /graphql/ws {
        proxy_pass http://nexus_bff;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    location /auth/ {
        limit_req zone=auth burst=20 nodelay;
        proxy_pass http://nexus_bff;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Request-Id $request_id;
    }

    location /media/ {
        limit_req zone=upload burst=10 nodelay;
        proxy_pass http://nexus_bff;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        client_max_body_size 2m;
    }

    # Health is internal only; hide from the public surface.
    location = /healthz { return 404; }
    location = /readyz  { return 404; }
    location = /metrics { return 404; }
}

# Internal health/metrics listener (not firewalled publicly)
server {
    listen 127.0.0.1:8088;
    server_name _;
    location = /healthz { proxy_pass http://nexus_bff/healthz; }
    location = /readyz  { proxy_pass http://nexus_bff/readyz; }
    location = /metrics { allow 127.0.0.1; deny all; proxy_pass http://nexus_bff/metrics; }
}
```

### 4.3 Admin server

See Part 07 §11 for the complete `admin.nexus.mm` block.

### 4.4 Cloudflare

| Setting | Value |
|---|---|
| DNS | `api`, `admin`, `cdn`, `nexus.mm` proxied |
| SSL mode | Full (strict) with Cloudflare Origin Certificate |
| Always Use HTTPS | on |
| Min TLS | 1.2 |
| HSTS | on, 12 months, include subdomains (preload only when confident) |
| WAF | Managed rules on; OWASP paranoia level default |
| Rate limiting | `/auth/*` 20/min/IP; `/graphql` 600/min/IP |
| Bot fight | on for admin; off for API if it breaks app traffic |
| Access | `admin.nexus.mm` behind Access (owner email allowlist) |
| Cache | API/admin bypass; `cdn.nexus.mm` cache images |
| Under Attack | available for DDoS |

Do not enable "Rocket Loader" or HTML minification on API responses.

---

## 5. Postgres

### 5.1 Tuning (`/etc/postgresql/16/main/conf.d/nexus.conf`)

Assumes 4 vCPU / 8 GB; scale proportionally.

```ini
listen_addresses = 'localhost'
max_connections = 120
shared_buffers = 2GB
effective_cache_size = 6GB
work_mem = 16MB
maintenance_work_mem = 512MB
huge_pages = try
random_page_cost = 1.1
effective_io_concurrency = 200
wal_level = replica
max_wal_size = 4GB
min_wal_size = 1GB
checkpoint_timeout = 15min
checkpoint_completion_target = 0.9
archive_mode = on
archive_command = 'pgbackrest --stanza=nexus archive-push %p'
archive_timeout = 60
log_min_duration_statement = 500
log_checkpoints = on
log_lock_waits = on
log_temp_files = 0
jit = off
```

`pg_hba.conf`:

```
local   all             postgres                                peer
local   all             all                                     peer
host    nexus           nexus_app       127.0.0.1/32            scram-sha-256
host    nexus           nexus_moderator 127.0.0.1/32            scram-sha-256
host    nexus           nexus_owner     127.0.0.1/32            scram-sha-256
host    nexus           nexus_backup    127.0.0.1/32            scram-sha-256
host    replication     nexus_backup    127.0.0.1/32            scram-sha-256
```

Never expose 5432 publicly. `pg_stat_statements` enabled for slow-query review.

### 5.2 Maintenance jobs

```bash
# weekly, low-traffic window
sudo -u postgres vacuumdb --all --analyze-only --jobs=2
# monitor bloat; reindex only with evidence
```

Autovacuum tuned for high-churn tables (`posts`, `messages`, `sessions`):

```sql
ALTER TABLE social.posts SET (autovacuum_vacuum_scale_factor = 0.05);
ALTER TABLE social.messages SET (autovacuum_vacuum_scale_factor = 0.05);
ALTER TABLE identity.sessions SET (autovacuum_vacuum_scale_factor = 0.02);
```

---

## 6. Redis

`/etc/redis/redis.conf` overrides:

```ini
bind 127.0.0.1
protected-mode yes
port 6379
requirepass <from /etc/redis/nexus.pass, mode 600>
maxmemory 512mb
maxmemory-policy volatile-lru
appendonly yes
appendfsync everysec
save 900 1
save 300 10
tcp-keepalive 60
timeout 0
```

Rationale: `volatile-lru` evicts only keys with TTL (cache and rate limits); queue-like keys without TTL survive. Alert at 80% memory. If queues grow, move them to a dedicated Redis DB or a real queue.

Check:

```bash
redis-cli -a "$(cat /etc/redis/nexus.pass)" ping
redis-cli -a "$(cat /etc/redis/nexus.pass)" info memory | grep used_memory_human
```

Never print the password; the command reads it from a root-only file.

---

## 7. Object storage (Cloudflare R2)

| Item | Value |
|---|---|
| Bucket | `nexus-media-prod` (private) |
| Public access | disabled; CDN via custom domain |
| Custom domain | `cdn.nexus.mm` |
| CORS | none needed for mobile PUT (not a browser); enable only for dashboard previews if required |
| Lifecycle | abort incomplete multipart after 1 day; delete `tmp/` after 7 days |
| Keys | `u/<userId>/<mediaId>/<variant>` |
| Variants | `orig` (private), `d` (derivative, served) |

CDN rules:

- Cache `d/*` for 30 days, immutable.
- Never cache `orig/*`; not publicly routable.
- Dating photos use signed URLs (short TTL) or a Worker that checks match membership; do not place them on the public CDN path.

Presigned PUT is generated by the social service; the R2 token is scoped to the bucket with object write only.

---

## 8. CI/CD

### 8.1 Branch and release model

- `main` → CI verify; every merge is deployable.
- Tag `v*` → mobile release workflow (AAB) + backend release artifacts.
- Deploy is a manual `workflow_dispatch` with the commit SHA, or automatic after a successful release workflow on `main` (choose one; this guide uses manual approval for production).

### 8.2 `ci.yml`

```yaml
name: verify
on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: verify-${{ github.ref }}
  cancel-in-progress: true

jobs:
  backend:
    runs-on: ubuntu-24.04
    services:
      postgres:
        image: postgis/postgis:16-3.4
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: nexus_ci
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s --health-timeout 5s --health-retries 20
      redis:
        image: redis:7
        ports: ["6379:6379"]
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s --health-timeout 3s --health-retries 10
    env:
      NEXUS_ENV: test
      TEST_DATABASE_URL: postgres://postgres:postgres@127.0.0.1:5432/nexus_ci?sslmode=disable
      TEST_REDIS_ADDR: 127.0.0.1:6379
      CGO_ENABLED: "1"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: "1.27.1"
          cache-dependency-path: backend/go.sum
      - name: Install gcc for -race
        run: sudo apt-get update && sudo apt-get install -y gcc-14
      - name: Format
        working-directory: backend
        run: test -z "$(gofmt -l .)"
      - name: Vet
        working-directory: backend
        run: go vet ./...
      - name: Staticcheck
        working-directory: backend
        run: go run honnef.co/go/tools/cmd/staticcheck@2025.1 ./...
      - name: Vulnerabilities
        working-directory: backend
        run: go run golang.org/x/vuln/cmd/govulncheck@latest ./...
      - name: Init roles
        run: psql "postgres://postgres:postgres@127.0.0.1:5432/nexus_ci" -f backend/deploy/init-roles.sql
        env:
          PGPASSWORD: postgres
      - name: Migrate fresh DB
        working-directory: backend
        env:
          NEXUS_DB_MIGRATE_DSN: postgres://nexus_owner:ci_owner@127.0.0.1:5432/nexus_ci?sslmode=disable
        run: go run ./cmd/migrate up
      - name: Unit + integration (race)
        working-directory: backend
        env:
          CC: /usr/bin/gcc-14
          CXX: /usr/bin/g++-14
          TEST_SOCIAL_URL: http://127.0.0.1:8081
          TEST_DATING_URL: http://127.0.0.1:8082
        run: |
          go test -race ./...
          go test -race -tags=integration ./tests/integration/... -count=1
      - name: Generated code is current
        run: |
          go generate ./...
          git diff --exit-code

  mobile:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: "3.47.9"
          channel: stable
          cache: true
      - name: Prepare Myanmar font for goldens
        run: ./scripts/install-fonts-ci.sh
      - working-directory: apps/mobile
        run: |
          flutter pub get
          flutter analyze --fatal-infos
          dart format --output=none --set-exit-if-changed lib test
          flutter test
          flutter build apk --debug

  dashboard:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "22", cache: "npm", cache-dependency-path: apps/dashboard/package-lock.json }
      - working-directory: apps/dashboard
        run: |
          npm ci
          npm run codegen
          npm run lint
          npm run typecheck
          npm run test -- --run
          npm run build

  security:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: Secret scan
        uses: gitleaks/gitleaks-action@v2
      - name: Dependency review (PR only)
        if: github.event_name == 'pull_request'
        uses: actions/dependency-review-action@v4
```

`init-roles.sql` uses `psql` variables; in CI supply dummy passwords (`ci_owner`, `ci_app`, …) — they exist only in the ephemeral service.

### 8.3 `release.yml` (images + binaries)

```yaml
name: release
on:
  push:
    tags: ["v*"]

permissions:
  contents: read
  packages: write
  id-token: write

jobs:
  binaries:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: "1.27.1" }
      - name: Build static linux binaries
        working-directory: backend
        run: |
          mkdir -p dist
          for cmd in bff social dating worker migrate; do
            CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
              go build -trimpath -ldflags "-s -w -X main.version=${GITHUB_SHA::7}" \
              -o dist/$cmd ./cmd/$cmd
          done
      - name: SBOM
        run: syft dir:backend/dist -o spdx-json > backend/dist/sbom.json
      - uses: actions/upload-artifact@v4
        with:
          name: nexus-binaries
          path: backend/dist/

  images:
    runs-on: ubuntu-24.04
    needs: binaries
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push API image
        uses: docker/build-push-action@v6
        with:
          context: backend
          push: true
          tags: ghcr.io/nexus-platform-ops/nexus-api:${{ github.sha }}
          provenance: true
          sbom: true
```

> Local image builds are blocked offline on the developer machine; CI is the only image builder. The VPS deploy uses static binaries, not images, so a registry outage cannot block a hotfix.

### 8.4 `mobile-release.yml`

```yaml
name: mobile-release
on:
  push:
    tags: ["v*"]

jobs:
  android:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: "17" }
      - uses: subosito/flutter-action@v2
        with: { flutter-version: "3.47.9", channel: stable, cache: true }
      - name: Decode keystore
        env:
          KEYSTORE_B64: ${{ secrets.ANDROID_KEYSTORE_B64 }}
          KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
          KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
        run: |
          test -n "$KEYSTORE_B64" || { echo "keystore secret missing"; exit 1; }
          mkdir -p apps/mobile/android/keystore
          echo "$KEYSTORE_B64" | base64 -d > apps/mobile/android/keystore/nexus-upload.jks
          cat > apps/mobile/android/key.properties <<EOF
          storeFile=../keystore/nexus-upload.jks
          storePassword=$KEYSTORE_PASSWORD
          keyAlias=$KEY_ALIAS
          keyPassword=$KEY_PASSWORD
          EOF
      - name: Build AAB
        working-directory: apps/mobile
        run: |
          flutter pub get
          flutter build appbundle --release --flavor prod -t lib/main_prod.dart \
            --dart-define=FLAVOR=prod \
            --dart-define=API_BASE=${{ secrets.PROD_API_BASE }} \
            --dart-define=WS_BASE=${{ secrets.PROD_WS_BASE }} \
            --obfuscate --split-debug-info=build/symbols
      - name: Verify signer
        run: |
          jarsigner -verify -certs apps/mobile/build/app/outputs/bundle/prodRelease/app-prod-release.aab
      - uses: actions/upload-artifact@v4
        with:
          name: nexus-aab
          path: apps/mobile/build/app/outputs/bundle/prodRelease/app-prod-release.aab
```

The workflow fails closed if the keystore secret is absent. Never fall back to the debug key.

### 8.5 `deploy.yml`

```yaml
name: deploy-prod
on:
  workflow_dispatch:
    inputs:
      sha:
        description: Commit SHA to deploy (must be on main)
        required: true

concurrency:
  group: deploy-prod
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-24.04
    environment: production
    steps:
      - uses: actions/checkout@v4
        with: { ref: ${{ inputs.sha }} }
      - uses: actions/setup-go@v5
        with: { go-version: "1.27.1" }
      - name: Build
        working-directory: backend
        run: |
          mkdir -p dist
          for cmd in bff social dating worker migrate; do
            CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
              go build -trimpath -ldflags "-s -w -X main.version=${{ inputs.sha }}" \
              -o dist/$cmd ./cmd/$cmd
          done
      - name: Install SSH key
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.PROD_SSH_KEY }}" > ~/.ssh/id_nexus
          chmod 600 ~/.ssh/id_nexus
          ssh-keyscan -H ${{ secrets.PROD_HOST }} >> ~/.ssh/known_hosts
      - name: Upload release
        run: |
          SHA=${{ inputs.sha }}
          ssh nexus@${{ secrets.PROD_HOST }} "mkdir -p /opt/nexus/releases/$SHA/{bin,migrations,deploy}"
          scp backend/dist/*  nexus@${{ secrets.PROD_HOST }}:/opt/nexus/releases/$SHA/bin/
          scp -r backend/migrations/* nexus@${{ secrets.PROD_HOST }}:/opt/nexus/releases/$SHA/migrations/
          scp -r backend/deploy/*     nexus@${{ secrets.PROD_HOST }}:/opt/nexus/releases/$SHA/deploy/
          ssh nexus@${{ secrets.PROD_HOST }} "chmod +x /opt/nexus/releases/$SHA/bin/*"
      - name: Deploy
        run: |
          ssh nexus@${{ secrets.PROD_HOST }} \
            "sudo /opt/nexus/current/deploy/scripts/deploy.sh ${{ inputs.sha }}"
```

The SSH key is an environment secret; the deploy script runs with `sudo` for systemctl/nginx only (a narrowly scoped sudoers entry).

`/etc/sudoers.d/nexus-deploy`:

```
nexus ALL=(root) NOPASSWD: /usr/bin/systemctl start nexus-*, \
  /usr/bin/systemctl stop nexus-*, /usr/bin/systemctl restart nexus-*, \
  /usr/bin/systemctl is-active nexus-*, /usr/bin/nginx -t, \
  /usr/bin/systemctl reload nginx, /usr/bin/ln -sfn /opt/nexus/*, \
  /bin/mv /etc/nginx/nexus/upstreams.conf.new /etc/nginx/nexus/upstreams.conf
```

Keep this list minimal and review any addition.

---

## 9. Deploy script (blue/green BFF)

`deploy/scripts/deploy.sh`:

```bash
#!/usr/bin/env bash
# Usage: deploy.sh <sha>
set -euo pipefail

SHA="${1:?usage: deploy.sh <sha>}"
ROOT=/opt/nexus
REL="$ROOT/releases/$SHA"
STATE="$ROOT/state/active-bff-slot"
[ -x "$REL/bin/bff" ] || { echo "missing release $REL"; exit 1; }

# 1) Migrations (expand-only for this release)
if [ -x "$REL/bin/migrate" ]; then
  NEXUS_DB_MIGRATE_DSN="$(grep '^NEXUS_DB_MIGRATE_DSN=' /etc/nexus/api.env | cut -d= -f2-)" \
    "$REL/bin/migrate" up
fi

# 2) Point the domain services at the new release, restart them.
ln -sfn "$REL" "$ROOT/current"
systemctl restart nexus-social nexus-dating
sleep 2

# 3) Start the inactive BFF slot.
ACTIVE="$(cat "$STATE" 2>/dev/null || echo blue)"
if [ "$ACTIVE" = "blue" ]; then NEXT=green; NEXT_PORT=9081; else NEXT=blue; NEXT_PORT=9080; fi
ln -sfn "$REL" "$ROOT/slots/bff-$NEXT"
systemctl start "nexus-bff@$NEXT"

for i in $(seq 1 30); do
  if curl -fsS "http://127.0.0.1:$NEXT_PORT/readyz" >/dev/null; then break; fi
  sleep 1
  [ "$i" = 30 ] && { echo "new slot failed readiness"; systemctl stop "nexus-bff@$NEXT"; exit 1; }
done

# 4) Switch Nginx upstream and reload.
cat >/etc/nginx/nexus/upstreams.conf.new <<EOF
upstream nexus_bff {
    server 127.0.0.1:$NEXT_PORT max_fails=2 fail_timeout=5s;
    keepalive 32;
}
upstream nexus_admin_api {
    server 127.0.0.1:8090;
    keepalive 8;
}
EOF
mv /etc/nginx/nexus/upstreams.conf.new /etc/nginx/nexus/upstreams.conf
nginx -t
systemctl reload nginx
echo "$NEXT" > "$STATE"

# 5) Stop the old slot.
if [ "$ACTIVE" != "$NEXT" ]; then systemctl stop "nexus-bff@$ACTIVE" || true; fi

# 6) Worker on the new release.
systemctl restart nexus-worker

# 7) Public smoke.
curl -fsS https://api.nexus.mm/healthz >/dev/null
curl -fsS -X POST https://api.nexus.mm/graphql \
  -H 'content-type: application/json' \
  -d '{"query":"{appConfig{pointsPerTenthKm}}"}' | grep -q '"pointsPerTenthKm":1'
echo "deployed $SHA on bff-$NEXT"
```

Rollback:

```bash
# find the previous release (the one before current in releases/, by mtime)
ls -1dt /opt/nexus/releases/* | sed -n '2p'
# run the same switch with the previous SHA, keeping the slots:
sudo /opt/nexus/current/deploy/scripts/deploy.sh <previous-sha>
```

Because migrations are expand-only, the previous binary runs against the new schema. If a migration was contract (destructive), rollback requires restoring the database — which is why contract steps are a separate, later release.

---

## 10. Monitoring stack

Lightweight, single host:

`deploy/docker-compose.monitoring.yml`:

```yaml
name: nexus-monitoring
services:
  prometheus:
    image: prom/prometheus:v3.1.0
    restart: unless-stopped
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./monitoring/alerts.yml:/etc/prometheus/alerts.yml:ro
      - prometheus_data:/prometheus
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=15d
      - --web.listen-address=127.0.0.1:9090
  alertmanager:
    image: prom/alertmanager:v0.28.0
    restart: unless-stopped
    volumes:
      - ./monitoring/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
    command: ["--config.file=/etc/alertmanager/alertmanager.yml"]
  grafana:
    image: grafana/grafana:11.4.0
    restart: unless-stopped
    environment:
      GF_SECURITY_ADMIN_PASSWORD__FILE: /run/secrets/grafana_admin
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_SERVER_HTTP_ADDR: 127.0.0.1
      GF_SERVER_HTTP_PORT: "3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/dashboards:/var/lib/grafana/dashboards:ro
    secrets: [grafana_admin]
  node-exporter:
    image: prom/node-exporter:v1.8.2
    restart: unless-stopped
    network_mode: host
    pid: host
  postgres-exporter:
    image: prometheuscommunity/postgres-exporter:v0.16.0
    restart: unless-stopped
    environment:
      DATA_SOURCE_NAME_FILE: /run/secrets/pg_exporter_dsn
    secrets: [pg_exporter_dsn]
  redis-exporter:
    image: oliver006/redis_exporter:v1.67.0
    restart: unless-stopped
    environment:
      REDIS_ADDR: redis://127.0.0.1:6379
      REDIS_PASSWORD_FILE: /run/secrets/redis_pass
    secrets: [redis_pass]
  blackbox:
    image: prom/blackbox-exporter:v0.25.0
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:

secrets:
  grafana_admin: { file: /etc/nexus/grafana_admin }
  pg_exporter_dsn: { file: /etc/nexus/pg_exporter_dsn }
  redis_pass: { file: /etc/redis/nexus.pass }
```

`monitoring/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alerts.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["127.0.0.1:9093"]

scrape_configs:
  - job_name: nexus-services
    metrics_path: /metrics
    static_configs:
      - targets: ["127.0.0.1:9080", "127.0.0.1:9081"]
  - job_name: node
    static_configs:
      - targets: ["127.0.0.1:9100"]
  - job_name: postgres
    static_configs:
      - targets: ["127.0.0.1:9187"]
  - job_name: redis
    static_configs:
      - targets: ["127.0.0.1:9121"]
  - job_name: blackbox
    metrics_path: /probe
    params: { module: [http_2xx] }
    static_configs:
      - targets:
          - https://api.nexus.mm/healthz
          - https://admin.nexus.mm/
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9115
```

Alert rules (excerpt; full catalog in Part 10):

```yaml
groups:
  - name: nexus
    rules:
      - alert: ServiceDown
        expr: up{job="nexus-services"} == 0
        for: 2m
        labels: { severity: critical }
        annotations:
          summary: "Nexus service is down ({{ $labels.instance }})"
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.02
        for: 5m
        labels: { severity: critical }
      - alert: SlowAPI
        expr: histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le)) > 0.8
        for: 10m
        labels: { severity: warning }
      - alert: OutboxBacklog
        expr: outbox_oldest_age_seconds > 300
        for: 5m
        labels: { severity: warning }
      - alert: LedgerMismatch
        expr: ledger_reconcile_mismatches > 0
        for: 1m
        labels: { severity: critical }
      - alert: DiskAlmostFull
        expr: (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) < 0.15
        for: 10m
        labels: { severity: warning }
      - alert: CertExpiring
        expr: probe_ssl_earliest_cert_expiry - time() < 14 * 86400
        for: 1h
        labels: { severity: warning }
```

Alertmanager routes to Telegram/email:

```yaml
route:
  receiver: owner
  group_by: [alertname]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
receivers:
  - name: owner
    telegram_configs:
      - bot_token_file: /etc/alertmanager/telegram_token
        chat_id: <owner-chat-id>
        send_resolved: true
    email_configs:
      - to: owner@nexus.mm
        from: alerts@nexus.mm
        smarthost: smtp.<provider>:587
        auth_username: alerts@nexus.mm
        auth_password_file: /etc/alertmanager/smtp_pass
```

**One alert path must not depend on the VPS.** Add an external uptime check (Cloudflare, UptimeRobot, or a cron on another host) for `https://api.nexus.mm/healthz` that pages the owner if the whole host is down.

---

## 11. Log aggregation

Default: journald on the host, 30-day retention, queried over SSH. If volume grows, add Loki:

```yaml
loki:
  image: grafana/loki:3.3.2
  command: -config.file=/etc/loki/local-config.yaml
  ports: ["127.0.0.1:3100:3100"]
promtail:
  image: grafana/promtail:3.3.2
  volumes:
    - /var/log/journal:/var/log/journal:ro
    - /etc/machine-id:/etc/machine-id:ro
```

Loki is optional until 50k MAU; the runbooks use `journalctl` as the baseline.

---

## 12. Capacity and upgrade triggers

| Signal | Threshold | Action |
|---|---|---|
| CPU (5 min avg) | > 65% sustained | resize 2→4 vCPU |
| Memory | > 80% or swap in use | resize / investigate leak |
| Disk | > 70% | grow volume; review media/retention |
| DB size | > 100 GB | add volume; consider partitioning |
| p95 feed | > 400 ms for 30 min | add BFF instance; optimize query |
| Postgres connections | > 80% of max | pooler (PgBouncer) |
| Redis memory | > 80% | raise limit; split cache/queue |
| R2 egress | cost > budget | review caching rules |

Upgrade procedure: snapshot → resize → verify Postgres settings → run load test → keep 24 h observation. Never resize during an incident without a backup.

---

## 13. Infrastructure acceptance checklist

- [ ] SSH key-only; password auth off; verified in a second session.
- [ ] UFW allows only 22/80/443; Postgres/Redis bound to loopback.
- [ ] Nginx TLS valid, HSTS on, admin behind Access.
- [ ] systemd units hardened and restarted on boot (`enable`).
- [ ] Env files `600`, owned by `nexus`; no secrets in unit files.
- [ ] Blue/green deploy rehearsed on staging; rollback measured.
- [ ] Migrations expand-only and backward compatible.
- [ ] Backups running; restore drill passed.
- [ ] Prometheus + alerts firing to a channel the owner actually reads.
- [ ] External uptime check independent of the VPS.
- [ ] Disk/memory/cert alerts tested by simulation.
- [ ] `journalctl` retention configured.
- [ ] Deploy uses CI-built binaries; no builds on the host.
- [ ] Deploy log stored in `evidence/deploy-<sha>.md`.

---

**Next:** [10-OPERATIONS-RUNBOOKS.md](10-OPERATIONS-RUNBOOKS.md)
