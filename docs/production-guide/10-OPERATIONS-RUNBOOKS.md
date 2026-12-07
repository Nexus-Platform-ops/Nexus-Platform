# Part 10 — Operations & Runbooks

Version: 1.0 · Date: 2026-12-05
Audience: on-call engineer, SRE/ops, backend lead, trust & safety lead, product owner
Prerequisites: Part 09 (infrastructure, systemd units, Nginx, monitoring) and Part 03 (schema, roles, backup) are implemented.

This part is the operating manual. It defines what "healthy" means numerically, which alerts fire, who responds, and the exact commands to run for every foreseeable failure. Every runbook ends with a verification step and an evidence line, because an incident is not closed until the system is proven healthy and the timeline is written down.

> **Secret rule:** none of the commands below print secrets. Where a credential is needed, the command reads it from the environment or a root-only file (`/etc/nexus/*.env`, mode 0600). Never paste token contents into tickets, chat, or postmortems. Mask anything that looks like `Bearer …`, `eyJ…`, `AKIA…`, or a 64-char hex string.

---

## 0. Conventions used in every runbook

| Symbol | Meaning |
|---|---|
| `$BLUE` / `$GREEN` | Active/standby BFF slot. Exactly one is live. Read it from `/opt/nexus/current` (contains `blue` or `green`). |
| `$DB` | PostgreSQL 16 primary, Unix socket `/var/run/postgresql`, database `nexus`. |
| `$R` | `redis-cli -s /run/redis/redis.sock` |
| `$PG` | `sudo -u postgres psql -d nexus -v ON_ERROR_STOP=1` |
| Severity | **SEV1** total outage / data loss risk · **SEV2** major degradation · **SEV3** minor/limited · **SEV4** cosmetic/no user impact |
| Evidence line | The last line of every runbook. It is pasted into `docs/ops/incidents/INC-YYYYMMDD-<slug>.md`. |

Reading the active slot and health in one command:

```bash
cat /opt/nexus/current; curl -fsS http://127.0.0.1:9080/healthz && echo " slot-healthy"
```

Timestamps are UTC in all logs, alerts, and timelines. Convert only when talking to users (Asia/Yangon, UTC+6:30).

---

## 1. Service catalog and ownership

| Service | systemd unit / process | Port | Owner role | Critical path? |
|---|---|---|---|---|
| BFF (public GraphQL + WS + REST) | `nexus-bff@blue` / `nexus-bff@green` | 9080 / 9081 behind Nginx 443 | Backend lead | Yes |
| Social service | `nexus-social` | 8081 (loopback) | Backend lead | Yes |
| Dating service | `nexus-dating` | 8082 (loopback) | Backend lead | No (isolated) |
| Worker (outbox, jobs, push) | `nexus-worker` | — | Backend lead | No (delayed effects) |
| Admin API | `nexus-admin` | 8090 (loopback) | Platform/Dashboard owner | No |
| PostgreSQL 16 | `postgresql@16-main` | 5432 (socket) | DBA/Platform | Yes |
| Redis 7 | `redis-server` | socket only | Platform | Degraded-mode dependency |
| Nginx | `nginx` | 443 / 80 redirect | Platform | Yes |
| pgBackRest | timer `pgbackrest-full.timer` | — | DBA/Platform | Recovery only |
| Monitoring stack | docker compose `monitoring` | 127.0.0.1:9090 etc. | Platform | No |

Dependency order for a cold start: **PostgreSQL → Redis → nexus-social/nexus-dating → nexus-worker → nexus-bff@<slot> → nginx**. Nginx starting early is harmless (502s); the reverse order can serve half-initialized traffic.

---

## 2. SLOs, SLIs, and error budgets

These numbers are the contract for alerting and for the go/no-go call in Part 15.

| SLI | Definition | SLO (30-day rolling) | Error budget | Burn alerts |
|---|---|---|---|---|
| Availability | `1 - (5xx + connection failures) / total API requests` | **99.5%** (≈3h 36m/month) | 0.5% | Fast burn 14.4×/1h, slow burn 6×/6h |
| Latency | p95 GraphQL response for non-media queries | **< 400 ms** | 5% of requests may exceed | p95 > 600 ms for 10m (SEV3) |
| Chat freshness | p95 time from message POST 200 → recipient WS delivery | **< 3 s** online | 5% | p95 > 8 s for 10m |
| Media success | presign→complete within 10 min, object present in R2 | **≥ 98%** | 2% | < 95% over 30m |
| Feed availability | For You/Nearby query success | **≥ 99.5%** | 0.5% | same as availability |
| Auth success | Google/Apple exchange success excluding user cancel | **≥ 99%** | 1% | < 97% over 15m |
| Ledger integrity | sum(postings) = 0 for every entry | **100%** (no budget) | — | any violation = SEV1 |
| Backup freshness | last successful full/base within 24h | **100%** | — | missed window = SEV2 |

**Error-budget policy.** If a service burns 50% of its monthly budget in 24h, freeze feature deploys to that service (hotfix only) until the burn stops and a postmortem lands. If it burns 100%, the next deploy must be a reliability fix and the freeze lasts until the SLO is met for 7 consecutive days.

Core PromQL (recorded as rules in Part 09, repeated here for diagnosis):

```promql
# Availability (ratio of good requests)
sum(rate(nexus_http_requests_total{status!~"5.."}[5m]))
/
sum(rate(nexus_http_requests_total[5m]))

# p95 GraphQL latency
histogram_quantile(0.95,
  sum by (le) (rate(nexus_http_request_duration_seconds_bucket{route="graphql"}[5m])))

# 5xx ratio by route
sum by (route) (rate(nexus_http_requests_total{status=~"5.."}[5m]))
/
sum by (route) (rate(nexus_http_requests_total[5m]))

# Outbox lag (oldest unpublished row, seconds)
nexus_outbox_oldest_age_seconds

# DB pool saturation
nexus_db_pool_in_use / nexus_db_pool_max

# Realtime connected sockets
nexus_ws_connections
```

---

## 3. Alert catalog

Every alert must name a runbook. If it does not, it is deleted in the next alert review (monthly, §10). Alerts are grouped by receiver in Alertmanager: `page` (SEV1/2, 24/7), `ticket` (SEV3, business hours), `digest` (SEV4, daily email).

| # | Alert | Condition (for) | Sev | Runbook |
|---|---|---|---|---|
| A01 | APIUnavailable | `up{job="nexus-bff"} == 0` for 2m, or health check fails 3× | SEV1 | RB-01 |
| A02 | APIHigh5xx | 5xx ratio > 5% for 5m | SEV1 | RB-01 |
| A03 | APILatencyHigh | p95 > 600 ms for 10m | SEV3 | RB-01 |
| A04 | DeployFailed | `nexus_deploy_last_success == 0` or CI deploy job failed | SEV2 | RB-02 |
| A05 | PostgresDown | `pg_up == 0` for 1m | SEV1 | RB-03 |
| A06 | PostgresReplicationLag | replica lag > 60s for 5m | SEV2 | RB-03 |
| A07 | DBConnectionsSaturated | pool in-use/max > 0.9 for 5m | SEV2 | RB-04 |
| A08 | DiskWillFill | `predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0` | SEV2 | RB-05 |
| A09 | DiskLow | avail < 10% | SEV2 | RB-05 |
| A10 | RedisDown | `redis_up == 0` for 2m | SEV2 | RB-06 |
| A11 | RedisMemoryHigh | used/maxmemory > 0.9 or evictions/s > 100 | SEV2 | RB-06 |
| A12 | OutboxLag | oldest age > 120s for 5m | SEV2 | RB-07 |
| A13 | WorkerDown | `up{job="nexus-worker"} == 0` for 5m | SEV2 | RB-07 |
| A14 | JobFailures | `rate(nexus_job_failures_total[10m]) > 0.2` | SEV3 | RB-07 |
| A15 | MigrationError | app log `migrate: error` or version mismatch at boot | SEV2 | RB-08 |
| A16 | CertExpiring | `probe_ssl_earliest_cert_expiry - time() < 14d` | SEV3 | RB-09 |
| A17 | BackupMissed | no successful base backup in 26h | SEV2 | RB-10 |
| A18 | LedgerImbalance | reconciliation query returns rows | SEV1 | RB-11 |
| A19 | TopUpStuck | order `paid` with no ledger entry > 10m | SEV2 | RB-12 |
| A20 | DuplicateCharge | same business post idempotency key posted twice (log) | SEV2 | RB-13 |
| A21 | AuthTokenAnomaly | refresh-reuse detections > 10 in 5m | SEV1 | RB-14 |
| A22 | AuthFailureSpike | auth failure ratio > 20% for 10m | SEV2 | RB-14 |
| A23 | ReportBacklog | P1 reports unreviewed > 30m | SEV1 | RB-16 |
| A24 | AbuseSpike | reports/min > 5× baseline for 10m | SEV2 | RB-17 |
| A25 | WSCrashSpike | WS disconnect rate > 3× baseline | SEV3 | RB-01 |
| A26 | MobileCrashSpike | crash-free sessions < 99% (from crash SDK) | SEV2 | RB-18 |
| A27 | PushFailures | FCM/APNs failure ratio > 10% for 15m | SEV3 | RB-19 |
| A28 | MediaFailures | media success < 95% for 30m | SEV2 | RB-20 |
| A29 | ClockSkew | node NTP offset > 2s | SEV3 | RB-23 |
| A30 | RateLimitStorm | 429 ratio > 15% for 10m | SEV3 | RB-24 |

---

## 4. On-call model and incident roles

**Coverage.** One primary on-call engineer, one secondary, 24/7. Rotation weekly, handover Monday 10:00 Asia/Yangon. Primary acknowledges pages within **10 minutes** (SEV1/2) or auto-escalates to secondary, then to the engineering lead.

**Roles during SEV1/SEV2:**

| Role | Responsibility | Who |
|---|---|---|
| Incident Commander (IC) | Owns the incident, decides mitigation vs investigation, calls the rollback | On-call primary (or lead if present) |
| Ops/Scribe | Runs commands, keeps the UTC timeline, records every action and its result | Secondary or second responder |
| Comms | Status page + internal channel + (for user-visible issues) product owner approves user copy | Product owner or designee |
| Subject expert | DB / media / mobile as needed | Paged by IC |

Rules: **one person drives the keyboard**; everyone else watches. The IC states intent before each destructive step ("rolling back BFF to previous slot"). Nothing is "fixed" without a verification command. Do not debug on production if a rollback restores service faster — restore service first, investigate after.

**Communication cadence.** SEV1: update every 15 min even if nothing changed ("still investigating, no new info"). SEV2: every 30 min. Use the status page templates in §12.

---

## 5. First five minutes (universal triage)

```bash
# 1. What is broken? (edge view)
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" https://api.nexus.mm/healthz
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" https://api.nexus.mm/graphql -X POST -H 'content-type: application/json' -d '{"query":"{__typename}"}'

# 2. Which slot is live, and is it healthy locally?
cat /opt/nexus/current
curl -s -o /dev/null -w "blue %{http_code}\n"  http://127.0.0.1:9080/healthz
curl -s -o /dev/null -w "green %{http_code}\n" http://127.0.0.1:9081/healthz

# 3. Units
systemctl --failed
systemctl is-active postgresql@16-main redis-server nginx nexus-social nexus-dating nexus-worker

# 4. Recent deploy?
cd /opt/nexus && cat current && git log -1 --oneline 2>/dev/null; ls -lt releases | head -3

# 5. Error shape in logs (last 15 min, grouped)
journalctl -u 'nexus-*' --since "15 min ago" -o cat | grep -oE 'code=[a-z_]+' | sort | uniq -c | sort -rn | head
```

Decision tree:

1. **All endpoints 5xx and `systemctl --failed` shows `nexus-bff@*`** → RB-01, then RB-02 if it started with a deploy.
2. **Health 200 but GraphQL errors** → check error codes from step 5; DB errors → RB-03/04; auth errors → RB-14; media → RB-20.
3. **Only mobile broken** → RB-18 / RB-19; server may be fine.
4. **Only dashboard broken** → admin API + Cloudflare Access; it is isolated and never blocks users.

Open the incident file immediately, even for SEV3:

```bash
mkdir -p /opt/nexus/docs/ops/incidents
cat > /opt/nexus/docs/ops/incidents/INC-$(date -u +%Y%m%d-%H%M)-triage.md <<'EOF'
# INC triage
- Detected (UTC):
- Detected by: alert | user report | check
- Severity (initial):
- User impact:
- IC:
- Timeline:
  - HH:MMZ <observation/action/result>
EOF
```

---

## 6. Runbooks

Each runbook is self-contained: **Trigger → Impact → Diagnose → Mitigate → Resolve → Verify → Evidence**. Commands assume root or a sudo-capable ops account.

### RB-01 — API unavailable or 5xx spike (SEV1)

**Trigger:** A01, A02, or users report load failures.
**Impact:** All clients fail to load feeds, post, or chat.

**Diagnose**

```bash
# Is Nginx forwarding? (502/504 from upstream vs 200 from Nginx itself)
tail -n 50 /var/log/nginx/nexus-api.error.log

# Is the BFF alive and what does it say?
systemctl status nexus-bff@$(cat /opt/nexus/current) --no-pager
journalctl -u nexus-bff@$(cat /opt/nexus/current) -n 100 --no-pager -o cat

# Dependencies from the BFF's point of view
curl -fsS http://127.0.0.1:9080/readyz || echo "readyz FAILED"
$PG -c "select 1" >/dev/null && echo "db ok" || echo "db FAIL"
$R ping
```

Common causes and the first command for each:

| Log signal | Likely cause | Go to |
|---|---|---|
| `panic:` / restart loop (`Main PID` changing) | bad release, nil deref, OOM | RB-02 rollback |
| `dial tcp …: connect: connection refused` to 5432 | Postgres down | RB-03 |
| `pq: sorry, too many clients already` / `pool timeout` | pool exhaustion | RB-04 |
| `no space left on device` | disk | RB-05 |
| `context deadline exceeded` on Redis ops | Redis | RB-06 |
| sudden 5xx only after a deploy | regression | RB-02 |

**Mitigate**

```bash
# If the live slot is crash-looping, fail over to the other slot (it runs the previous release).
SLOT=$(cat /opt/nexus/current); OTHER=$([ "$SLOT" = blue ] && echo green || echo blue)
systemctl is-active nexus-bff@$OTHER || systemctl start nexus-bff@$OTHER
for i in $(seq 1 30); do curl -fsS http://127.0.0.1:$([ "$OTHER" = blue ] && echo 9080 || echo 9081)/readyz && break; sleep 1; done
sudo /opt/nexus/deploy/switch-upstream.sh "$OTHER"
echo "$OTHER" | sudo tee /opt/nexus/current
```

If both slots fail, stop and fix the shared dependency (DB/Redis/disk) before touching slots.

**Resolve** — fix root cause (rollback per RB-02, or dependency per its runbook), then rebuild the failed slot.

**Verify**

```bash
curl -fsS https://api.nexus.mm/healthz
curl -fsS https://api.nexus.mm/graphql -X POST -H 'content-type: application/json' \
  -d '{"query":"{ __typename }"}' -w "\n%{http_code}\n"
journalctl -u 'nexus-*' --since "5 min ago" -o cat | grep -c 'level=error' || true
```

**Evidence:** `INC-…: A01 14:02Z→14:19Z; failover green; root cause <x>; 5xx 0% at 14:25Z`.

---

### RB-02 — Bad deploy / rollback (SEV1–SEV2)

**Trigger:** A04, A02 immediately after a deploy, or smoke test failed in CI/CD.
**Impact:** Regressions in the newest release.

Blue/green makes rollback a pointer flip; the previous slot still runs the last good release.

**Diagnose** — confirm correlation with a deploy:

```bash
cd /opt/nexus
ls -lt releases | head -3
journalctl -u nexus-deploy --since "30 min ago" --no-pager -o cat | tail -40
curl -fsS http://127.0.0.1:9080/version; curl -fsS http://127.0.0.1:9081/version
```

**Mitigate / rollback**

```bash
cd /opt/nexus
PREV=$(cat previous)          # deploy.sh writes the slot it replaced
systemctl is-active nexus-bff@$PREV || systemctl start nexus-bff@$PREV
for i in $(seq 1 30); do curl -fsS http://127.0.0.1:$([ "$PREV" = blue ] && echo 9080 || echo 9081)/readyz && break; sleep 1; done
sudo deploy/switch-upstream.sh "$PREV"
echo "$PREV" | sudo tee current

# Smoke the rollback
deploy/smoke.sh https://api.nexus.mm || echo "SMOKE FAILED — escalate"
```

**Database caution.** If the release included a migration, rollback is only safe when the migration was **expand-only** (additive; old code ignores new columns). Contract migrations (drops/renames) must ship one release *after* the code stops using the old shape — see RB-08 and Part 03 §migration checklist. If a contract migration already ran, do **not** roll code back; roll forward with a fix.

**Verify** — same as RB-01, plus confirm the version endpoint returns the previous tag.

**Evidence:** `INC-…: deployed v1.42.0 13:10Z; 5xx 18% 13:12Z; rolled back to v1.41.3 13:18Z; 5xx 0% 13:20Z; root cause <PR #>`.

---

### RB-03 — PostgreSQL down or failing over (SEV1)

**Trigger:** A05, A06, connection errors across services.
**Impact:** Everything write-dependent fails; reads fail too once pools drain.

**Diagnose**

```bash
systemctl status postgresql@16-main --no-pager
journalctl -u postgresql@16-main -n 120 --no-pager | tail -50
sudo -u postgres pg_isready
sudo -u postgres psql -Atc "select now(), pg_is_in_recovery();"
df -h /var/lib/postgresql
```

Signals: `FATAL: the database system is starting up` (crash recovery — wait, do not restart), `PANIC: could not write to file` (disk — RB-05), `too many connections` (RB-04).

**Mitigate**

```bash
# Crash recovery in progress: let it finish; watch until accepting connections.
sudo -u postgres pg_isready -t 5 || sleep 10

# If the process is dead (not recovering), start it once:
sudo systemctl start postgresql@16-main
sleep 5; sudo -u postgres pg_isready

# If it refuses to start, read the last 40 lines for the actual reason before retrying.
journalctl -u postgresql@16-main -n 40 --no-pager
```

**Failover (only if a streaming replica is configured).** Promote the replica, repoint the app:

```bash
# On the replica host:
sudo -u postgres pg_ctlcluster 16 main promote
sudo -u postgres psql -Atc "select pg_is_in_recovery();"   # expect f

# On the app host: point DATABASE_URL at the promoted node, then restart services in order.
sudo systemctl restart nexus-social nexus-dating nexus-worker
sudo systemctl restart nexus-bff@blue nexus-bff@green
```

If no replica exists (single-node MVP), recovery is restore-based: see RB-10. Declare data-loss window honestly in comms based on last WAL archive.

**Resolve** — restore service, then root-cause (OOM killer? disk? bad query? lock storm?). Check `dmesg -T | grep -i oom` and `pg_stat_activity` for long transactions:

```bash
$PG -c "select pid, state, wait_event_type, wait_event, now()-query_start as dur, left(query,80)
        from pg_stat_activity where state <> 'idle' order by dur desc limit 10;"
```

**Verify**

```bash
$PG -c "select 1"
curl -fsS https://api.nexus.mm/healthz
curl -fsS https://api.nexus.mm/graphql -X POST -H 'content-type: application/json' -d '{"query":"{__typename}"}'
```

**Evidence:** `INC-…: postgres down 09:14Z; crash recovery 09:16–09:21Z; service restored 09:22Z; cause <disk|OOM|query>; data loss none/≤<n>s`.

---

### RB-04 — Connection pool exhaustion (SEV2)

**Trigger:** A07, `pool timeout` / `too many clients` errors, latency climbing while CPU is low.

**Diagnose**

```bash
$PG -c "select state, count(*) from pg_stat_activity group by 1 order by 2 desc;"
$PG -c "select count(*) from pg_stat_activity where application_name like 'nexus%';"
$PG -c "show max_connections;"
$PG -c "select pid, now()-query_start dur, left(query,100) from pg_stat_activity
        where state='active' and now()-query_start > interval '5 seconds' order by dur desc;"
```

Two distinct problems look identical: **leaks** (connections held idle by a buggy path) and **slow queries** (connections busy). Identify which before acting.

**Mitigate**

```bash
# Long-running query blocking the pool: cancel it (safe; transaction rolls back).
$PG -c "select pg_cancel_backend(<pid>);"
# If it ignores cancel and holds locks: terminate (SEV1 only, confirm with IC).
# $PG -c "select pg_terminate_backend(<pid>);"

# Leaked idle-in-transaction connections from a bad deploy: restart the offending service.
sudo systemctl restart nexus-social
```

Do **not** raise `max_connections` as the first move; it converts exhaustion into memory pressure. Fix the query or the leak, then tune pool size (`max_open_conns` per service × replicas must stay below `max_connections − 20` reserved).

**Verify** — active connections below 60% of pool, p95 latency back under 400 ms.

**Evidence:** `INC-…: pool at 100/100; cause <query 42s | leak in feed resolver>; mitigated <cancel|restart>; pooled usage 35% at HH:MMZ`.

---

### RB-05 — Disk full / filling (SEV2)

**Trigger:** A08, A09, Postgres write errors, `no space left on device`.

**Diagnose**

```bash
df -h / /var/lib/postgresql /var/log
du -xh /var/lib/postgresql/16/main | sort -rh | head -15
du -sh /var/log/journal /var/log/nginx /opt/nexus/releases
# biggest relations
$PG -c "select relname, pg_size_pretty(pg_total_relation_size(oid)) sz
        from pg_class where relkind='r' order by pg_total_relation_size(oid) desc limit 10;"
```

Usual culprits: WAL backlog (archiving failing → RB-10), journal growth, old release dirs, `pg_wal` from a stuck replication slot, or a runaway log.

**Mitigate (safe, in order)**

```bash
# 1. Vacuum journal to 200M (never delete journal files by hand).
sudo journalctl --vacuum-size=200M

# 2. Remove old release dirs, keep last 3 (deploy.sh already prunes; this is a safety net).
cd /opt/nexus/releases && ls -1dt */ | tail -n +4 | xargs -r sudo rm -rf

# 3. If WAL is the cause, clear an inactive replication slot blocking archive (confirm no replica uses it):
$PG -c "select slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) from pg_replication_slots;"
# $PG -c "select pg_drop_replication_slot('<slot>');"   # only if active=false and unused

# 4. Force WAL switch + checkpoint to let archiver catch up.
$PG -c "select pg_switch_wal(); checkpoint;"
```

Never `rm` files inside `pg_wal` or the data directory directly. That corrupts the cluster.

**Verify** — `df -h` shows >20% free, `pg_isready` OK, backups resume.

**Evidence:** `INC-…: / at 100% 21:40Z; cause journal 6.1G; vacuumed to 200M; 38% free 21:47Z`.

---

### RB-06 — Redis down or memory high (SEV2)

**Trigger:** A10, A11. **Impact:** rate limiting, realtime fan-out, and cache degrade; auth refresh families rely on Redis for reuse detection, so a Redis outage is a security-relevant degradation.

**Diagnose**

```bash
systemctl status redis-server --no-pager
$R ping
$R info memory | grep -E 'used_memory_human|maxmemory_human|maxmemory_policy|evicted_keys'
$R info stats | grep -E 'rejected_connections|expired_keys'
$R --scan --pattern 'rl:*' | head          # rate-limit keys (peek only)
```

**Mitigate**

```bash
sudo systemctl restart redis-server
$R ping

# Memory pressure: confirm the policy is volatile-lru (Part 09). If a single key family exploded:
$R info keyspace
# Inspect the biggest offenders without dumping values:
$R --bigkeys
```

App behaviour with Redis down is **fail-closed for security, fail-open for UX**: refresh-reuse detection must fail closed (reject refresh, force re-login) rather than allow an unverifiable token; rate limits may fail open briefly but log loudly. Verify the BFF's Redis-down behaviour matches Part 04's circuit breaker before declaring mitigated.

**Verify**

```bash
$R ping
$R info stats | grep instantaneous_ops_per_sec
curl -fsS https://api.nexus.mm/healthz   # includes redis check per Part 09
```

**Evidence:** `INC-…: redis OOM 11:02Z; evictions 4.2k/s; restarted with 512mb + volatile-lru; ops steady 11:10Z`.

---

### RB-07 — Outbox backlog / worker down (SEV2)

**Trigger:** A12, A13, A14. **Impact:** delayed push, delayed fan-out, delayed notifications; user-visible as "my like didn't notify" and stale unread counts.

**Diagnose**

```bash
systemctl status nexus-worker --no-pager
journalctl -u nexus-worker -n 100 --no-pager -o cat
$PG -c "select count(*), min(created_at), max(created_at) from ops.outbox where published_at is null;"
$PG -c "select topic, count(*) from ops.outbox where published_at is null group by 1 order by 2 desc;"
$PG -c "select job, count(*) filter (where status='failed') failed, count(*) filter (where status='running') running
        from ops.job_runs where created_at > now()-interval '1 hour' group by 1;"
```

**Mitigate**

```bash
sudo systemctl restart nexus-worker
sleep 5; systemctl is-active nexus-worker

# If one poison message blocks the batch, inspect the oldest few (no PII in payload dumps — topics only):
$PG -c "select id, topic, attempts, left(last_error,120) from ops.outbox
        where published_at is null order by id limit 5;"

# Quarantine a poison row after confirming it is the blocker:
$PG -c "update ops.outbox set published_at = now(), last_error = 'quarantined by ops'
        where id = <id>;"
```

The worker drains at its configured batch size; a backlog of normal volume should clear within minutes. If it does not, the downstream (push provider, social service) is the real fault — go there.

**Verify**

```bash
$PG -c "select count(*) from ops.outbox where published_at is null;"   # trending to 0
curl -fsS http://127.0.0.1:9091/metrics 2>/dev/null | grep nexus_outbox_oldest_age_seconds || true
```

**Evidence:** `INC-…: worker crash-loop 16:00Z; 12,400 outbox rows; restarted; backlog 0 16:09Z; poison row id <n> quarantined`.

---

### RB-08 — Migration failure (SEV2)

**Trigger:** A15; service refuses to boot with `schema version mismatch`; deploy log shows `migrate: error`.

**Diagnose**

```bash
cd /opt/nexus
journalctl -u nexus-deploy --since "1 hour ago" -o cat | grep -i migrat | tail -30
$PG -c "select version, dirty from schema_migrations;"       # golang-migrate table (or your runner's)
$PG -c "select * from identity.schema_version;" 2>/dev/null || true
```

**Rules**

1. Never hand-edit the migrations table to fake a version.
2. If `dirty=true`, the migration failed mid-transaction and the DB may be partially changed. Diagnose the failing statement from the log; fix forward with a corrective migration, or restore from the pre-deploy snapshot if the change is unsafe to complete.
3. Boot is gated on version equality (Part 04), so a mismatched slot will not serve traffic; the previous slot still does.

**Mitigate**

```bash
# Preferred: roll the code back (previous slot) and fix the migration in a PR.
cat /opt/nexus/current   # ensure traffic is on the previous release

# If the migration is safe to complete, write the corrective migration 0NN_fix.sql (expand-only),
# review it, and run it through the normal pipeline — do not improvise DDL in psql on prod.
```

**Verify** — `schema_migrations` version matches the release's expected version, `dirty=false`, both slots boot, smoke passes.

**Evidence:** `INC-…: migration 023 failed on <statement>; dirty=true; rolled code back to v1.41; corrective 024 merged; applied 18:20Z; version <n> clean`.

---

### RB-09 — Certificate expiry / TLS failures (SEV3)

**Trigger:** A16, browser TLS warnings, mobile `handshake failed`.

**Diagnose**

```bash
echo | openssl s_client -connect api.nexus.mm:443 -servername api.nexus.mm 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates
sudo certbot certificates 2>/dev/null || true
grep -R "ssl_certificate" /etc/nginx/sites-enabled/ | head
```

**Mitigate**

```bash
sudo certbot renew --deploy-hook "systemctl reload nginx"
sudo nginx -t && sudo systemctl reload nginx
```

For Cloudflare Origin CA certs (Part 09), renewal is a dashboard operation (owner-run, no agent login); rotate the file under `/etc/nginx/tls/`, `nginx -t`, reload. Keep the old cert until the new one verifies.

**Verify** — `openssl` shows the new `notAfter`; external uptime probe is green; mobile login succeeds.

**Evidence:** `INC-…: cert expiring 2026-12-10; renewed via certbot; notAfter 2027-03-10; reload 07:02Z`.

---

### RB-10 — Backup verification and restore drill (SEV2 if missed; SEV1 during real restore)

**Trigger:** A17; quarterly drill schedule; or actual data loss.

**Routine verification (weekly, no downtime)**

```bash
sudo -u postgres pgbackrest --stanza=nexus check
sudo -u postgres pgbackrest --stanza=nexus info
sudo -u postgres pgbackrest --stanza=nexus verify
```

**Restore drill (monthly, isolated host, never on prod primary)**

```bash
# On the drill host, with the same pgbackrest.conf pointing at R2:
sudo systemctl stop postgresql@16-main
sudo -u postgres pgbackrest --stanza=nexus --delta --type=time \
  "--target=2026-12-01 00:00:00+00" restore
sudo systemctl start postgresql@16-main
sudo -u postgres psql -Atc "select count(*) from identity.users;"
sudo -u postgres psql -Atc "select max(created_at) from social.posts;"
# Target recovery point must be within the last 24h for the drill to count as passing.
```

Record the recovered row counts and timestamps in the drill log. A backup that has never been restored is not a backup.

**Real restore (SEV1):** stop app services → snapshot current volume aside (do not delete) → restore to a **new** data directory → validate → point services at it → only then remove the old directory after 24h. Announce the recovery point (last WAL) in comms; users will have lost anything after it.

**Verify** — app boots against restored DB, login works, a known recent row is present.

**Evidence:** `Drill 2026-12-03: restored to 2026-12-02 00:00Z; users 18,402; posts max created_at 2026-12-01 23:59Z; PASS`.

---

### RB-11 — Ledger discrepancy (SEV1)

**Trigger:** A18; monthly close mismatch; user reports wrong balance.

**Diagnose**

```bash
# 1. Any entry whose postings do not sum to zero (should be empty).
$PG -c "select je.id, je.idempotency_key, sum(p.amount) s
        from ledger.journal_entries je join ledger.postings p on p.entry_id = je.id
        group by 1,2 having sum(p.amount) <> 0;"

# 2. Balance cache vs recomputed sum (drift means the trigger or a bypass let it diverge).
$PG -c "with calc as (
          select account_id, sum(amount) s from ledger.postings group by 1)
        select b.account_id, b.balance, c.s, b.balance - c.s diff
        from ledger.balances b join calc c using (account_id)
        where b.balance <> c.s;"

# 3. Platform totals must net to zero across all accounts.
$PG -c "select sum(amount) from ledger.postings;"
```

**Mitigate**

- Imbalance in a *stored* entry means the deferred constraint trigger was bypassed (e.g., a script wrote with constraints disabled). Freeze writes to `ledger` (revoke INSERT from `nexus_app` temporarily), snapshot the rows, and reconstruct the correct entry from the source event (order, business post, boost) with a compensating entry — never edit postings in place.
- Cache drift with correct postings: rebuild balances from postings inside a transaction, then re-enable writes.

```bash
$PG <<'SQL'
begin;
revoke insert on ledger.postings, ledger.journal_entries from nexus_app;
-- rebuild cache for drifted accounts only
update ledger.balances b set balance = c.s, updated_at = now()
from (select account_id, sum(amount) s from ledger.postings group by 1) c
where b.account_id = c.account_id and b.balance <> c.s;
commit;
SQL
```

Compensating entry template (never a raw UPDATE):

```sql
begin;
insert into ledger.journal_entries (id, idempotency_key, kind, memo, created_at)
values (gen_random_uuid(), 'adj:'||gen_random_uuid(), 'adjustment', 'INC-… correction', now())
returning id;  -- use returned id below
insert into ledger.postings (entry_id, account_id, amount) values
  ('<entry>', '<user_account>',   +<delta>),
  ('<entry>', '<platform_adj>',   -<delta>);
commit;
```

**Verify** — all three queries return empty / zero; the affected user's balance matches their statement; `ops.audit_log` has the adjustment with reason and actor.

**Evidence:** `INC-…: drift on account <uuid-prefix> -15 pts; cause <path>; compensating entry <id>; sums zero at 10:40Z; audit logged`.

---

### RB-12 — Points top-up paid but not credited (SEV2)

**Trigger:** A19; user support ticket with order reference.

**Diagnose**

```bash
$PG <<'SQL'
select o.id, o.status, o.points, o.amount_mmk, o.paid_at, je.id as entry
from market.points_orders o
left join ledger.journal_entries je on je.idempotency_key = 'order:'||o.id
where o.id = '<order_id>';
SQL
```

States: `pending` (not paid), `paid` with entry (done — user is mistaken), `paid` without entry (the bug), `failed` (provider declined).

**Mitigate** — credit exactly once, through the same code path as the normal top-up, using the order id as idempotency key (Part 04 §top-up). Never insert a ledger row by hand except via the `ops.adjust_points` function with a reason:

```sql
select ops.adjust_points('<user_id>', <points>, 'top-up order <id> credited manually', '<staff_id>');
```

If the order is genuinely unpaid (provider says declined), do not credit; reply to the user with the provider reference.

**Verify** — order `paid`, ledger entry exists once, balance increased by exactly `points`, idempotency key present.

**Evidence:** `INC-…: order <id> paid 08:10Z no entry; adjusted +500 via ops.adjust_points; entry <id>; balance verified; audit <id>`.

---

### RB-13 — Duplicate business post / double charge (SEV2)

**Trigger:** A20; user reports two identical charges.

**Diagnose**

```bash
$PG <<'SQL'
select p.id, p.business_id, p.created_at, je.idempotency_key, je.id
from social.posts p
left join ledger.journal_entries je on je.idempotency_key = 'bizpost:'||p.id
where p.business_id = '<business_id>'
order by p.created_at desc limit 10;
SQL
```

The spend mutation is idempotent on the client-generated key (Part 04/05). A duplicate means either two distinct keys from a retry bug or a race that bypassed `FOR UPDATE OF b`.

**Mitigate**

- Two posts, two charges, both legitimate keys: this is a client retry bug. Refund one post with a compensating entry and hide the duplicate post; file a mobile bug.
- Two charges, one post: ledger bug — treat as RB-11.

```sql
-- hide duplicate (soft) and refund via adjustment with reason
update social.posts set status='removed', removed_reason='duplicate' where id='<dup_post_id>';
select ops.adjust_points('<business_owner_id>', <cost>, 'refund duplicate post <dup_post_id>', '<staff_id>');
```

**Verify** — one visible post, net charge equals one cost, both ledger entries balanced.

**Evidence:** `INC-…: duplicate post <a>/<b>; refunded <n> pts; post <b> removed; client retry bug filed #<issue>`.

---

### RB-14 — Security incident: token/credential compromise (SEV1)

**Trigger:** A21, A22, leaked secret in a repo/log, suspicious admin session, reported account takeover.
**Impact:** Potential unauthorized access; treat as hostile until proven otherwise.

**Immediate actions (first 15 minutes)**

```bash
# 1. Freeze the blast radius: rotate the signing key so all existing access tokens die.
#    (Keep the old key in JWKS for 15 min so in-flight tokens fail closed, then remove.)
sudo systemctl stop nexus-bff@blue nexus-bff@green
# Rotate via the owner-run procedure in Part 08 §key rotation; deploy the new key.
sudo systemctl start nexus-bff@blue

# 2. If a refresh family is implicated, burn it (forces re-login on that device only).
$PG -c "update identity.sessions set revoked_at=now(), revoke_reason='security'
        where family_id='<family_id>' and revoked_at is null;"

# 3. If a staff credential leaked, disable the staff row and revoke its sessions.
$PG -c "update identity.staff set disabled_at=now() where id='<staff_id>';"

# 4. Preserve evidence BEFORE cleanup: snapshot logs and the audit rows.
sudo journalctl -u 'nexus-*' --since "24 hours ago" -o json > /root/inc-$(date -u +%Y%m%d).log
$PG -c "copy (select * from ops.audit_log where created_at > now()-interval '24 hours')
        to '/tmp/audit-snapshot.csv' csv header;"
```

**Investigate** — was a token used from a new geography/device? Which endpoints? `ops.audit_log` + `identity.sessions` + Nginx access logs answer this. Do not lock the whole user base unless the signing key itself leaked (then everyone must re-login — accept it).

**Eradicate / recover** — rotate the leaked secret, patch the entry point, force re-auth where needed, notify affected users per Part 08 §breach playbook, and prepare the regulatory note if personal data was exposed.

**Verify** — old token rejected (`401`), refresh reuse path returns `auth.refresh_reuse`, audit shows the response, no further anomalous events for 24h.

**Evidence:** `SEC-…: refresh family <id> reused from <region>; family burned 02:14Z; signing key rotated 02:40Z; 3 accounts re-authed; no data exfil observed`.

---

### RB-15 — Account deletion request (SEV3, legal clock starts)

**Trigger:** In-app deletion, email request, or support ticket. Legally the clock starts at receipt.

**Procedure**

```bash
# 1. Verify the request is authenticated (in-app flow) or identity-verified (email path per Part 08).
# 2. Schedule soft-delete immediately (blocks login, hides profile), hard-delete after the grace period.
$PG -c "insert into identity.account_deletions (user_id, requested_at, execute_after, source)
        values ('<user_id>', now(), now()+interval '30 days', 'in_app')
        on conflict (user_id) do update set requested_at=excluded.requested_at;"
$PG -c "update identity.users set status='pending_deletion' where id='<user_id>';"
$PG -c "update identity.sessions set revoked_at=now(), revoke_reason='deletion'
        where user_id='<user_id>' and revoked_at is null;"
```

At execution time (worker job, daily):

- Anonymize or delete according to Part 08 §retention: profile, posts (delete or tombstone per policy), messages (delete content, keep thread shell if the other party needs continuity? — follow the signed policy), media objects in R2 (delete), dating profile/photos (delete).
- Keep ledger entries (financial records) and moderation/audit records required by law, detached from the person where possible (pseudonymized).
- Write the completion row: `deleted_at`, counts purged, and the legal basis retained.

**Verify** — login with the account fails with `account.deleted`, search by custom ID returns nothing, R2 objects gone, retention report updated.

**Evidence:** `DEL-…: user <uuid-prefix> requested 2026-12-01; soft-deleted same day; hard-delete executed 2026-12-31; 412 rows purged, 18 media objects removed; ledger retained per policy`.

---

### RB-16 — Moderation escalation / CSAM / imminent harm (SEV1)

**Trigger:** A23, P1 report, or any credible minor-safety signal.

**Do this, in order, without deviation:**

1. **Quarantine immediately.** The P1 path auto-quarantines content (Part 04 §report intake). If it did not, hide the content now:

```sql
update social.posts set status='quarantined', quarantined_at=now() where id='<post_id>';
-- or messages:
update social.messages set status='quarantined' where id='<msg_id>';
```

2. **Preserve, do not browse.** Never open/re-download suspected CSAM for "review". Use hash-match signals and metadata; restrict access to the designated T&S lead only. The `ops.legal_holds` row freezes deletion.
3. **Escalate** to the T&S lead and the owner immediately (phone, not chat). The T&S lead decides on external reporting per the legal runbook (Part 08 §CSAM). Do not speculate publicly.
4. **Suspend the account** on credible signal (Part 03 `ops.suspend_user`), not waiting for full review.
5. **Log** every action in `ops.moderation_actions` and the incident file; times matter.

```sql
select ops.suspend_user('<user_id>', 'P1 minor-safety report <report_id>', '<staff_id>');
insert into ops.legal_holds (subject_type, subject_id, reason, created_by)
values ('user','<user_id>','CSAM escalation <report_id>','<staff_id>');
```

**Verify** — content unreachable, account suspended, hold active (blocks deletion/purge), T&S lead acknowledged in writing.

**Evidence:** `MOD-…: P1 <report_id> 04:12Z; quarantined 04:13Z; suspended 04:15Z; hold <id>; T&S lead ack 04:20Z; external report decision <y/n by lead>`.

---

### RB-17 — Abuse spike / coordinated raid (SEV2)

**Trigger:** A24; sudden report volume, spam posts, or signup flood.

**Diagnose**

```bash
$PG <<'SQL'
-- reports per minute, last 30 min
select date_trunc('minute', created_at) m, count(*) from ops.reports
where created_at > now()-interval '30 minutes' group by 1 order by 1 desc limit 30;

-- signups per minute
select date_trunc('minute', created_at) m, count(*) from identity.users
where created_at > now()-interval '30 minutes' group by 1 order by 1 desc limit 30;

-- top reported targets
select subject_id, count(*) c from ops.reports
where created_at > now()-interval '1 hour' group by 1 order by 2 desc limit 10;
```

**Mitigate (least destructive first)**

1. Tighten rate limits for the offending action class only (config/remote config, no deploy).
2. Require a challenge on signup if the flood is account creation (Play Integrity score gate — Part 08).
3. Quarantine the top reported accounts if the pattern is clear; suspend only with evidence.
4. Never mass-ban on report count alone; that is an abuse vector itself.

**Verify** — report rate returns to baseline, no legitimate-user complaints spike, false-positive suspensions reviewed.

**Evidence:** `ABUSE-…: 180 reports/min 20:00Z; source <pattern>; rate limit tightened; 22 accounts suspended; baseline 20:40Z`.

---

### RB-18 — Mobile crash spike (SEV2)

**Trigger:** A26 from the crash SDK; store reviews mentioning crashes.

**Diagnose**

- Crash-free sessions by version and OS in the crash dashboard (owner-run); identify the top frame and the release that introduced it.
- Correlate with a server change: a new required field, an error code the client does not handle, a GraphQL schema change (Part 05 compatibility policy).

**Mitigate**

- If a server change is the cause and is backward-incompatible, revert the server change (RB-02) — it is faster than a store release.
- If the client is at fault: halt the staged rollout in Play Console (owner-run), ship a hotfix, resume. Never leave a crashing version at 100%.

**Verify** — crash-free sessions recover above 99.5% on the affected version; no new top frame.

**Evidence:** `MOB-…: v1.42 crash-free 97.1% on Android 12; top frame <x>; rollout halted 10:00Z; hotfix 1.42.1 at 20% 18:00Z; 99.6% 2026-12-06`.

---

### RB-19 — Push delivery failure (SEV3)

**Trigger:** A27; users report no notifications.

**Diagnose**

```bash
journalctl -u nexus-worker --since "30 min ago" -o cat | grep -iE 'fcm|apns|push' | tail -50
$PG -c "select count(*) filter (where status='failed') f, count(*) t
        from ops.job_runs where job='push_dispatch' and created_at > now()-interval '1 hour';"
```

Distinguish: provider outage (all fail, 5xx from FCM/APNs), credential expiry (401/403 — rotate the service account/key file, owner-run), or invalid tokens (per-token `UNREGISTERED` — mark device token dead, expected churn).

**Mitigate** — rotate credentials on 401/403; on provider outage, queue retries with backoff (outbox) and let them drain; do not drop. Dead tokens are cleaned by the worker's token-refresh job.

**Verify** — dispatch success ratio > 98%, a test device receives a push.

**Evidence:** `PUSH-…: FCM 401 09:00Z; service account rotated; success 99.2% 09:40Z`.

---

### RB-20 — Media pipeline / R2 failure (SEV2)

**Trigger:** A28; photo posts fail; avatars missing.

**Diagnose**

```bash
journalctl -u nexus-bff@$(cat /opt/nexus/current) --since "15 min ago" -o cat | grep -iE 'r2|s3|presign|media' | tail -40
# R2 reachability from the host (does not print credentials):
curl -s -o /dev/null -w "%{http_code}\n" https://<account>.r2.cloudflarestorage.com
```

Distinguish presign failure (our signing/clock — check RB-23), upload failure (client/network/CORS), and object-missing-at-complete (client never uploaded; the complete call should not mark it ready).

**Mitigate** — R2/Cloudflare outage is external: keep serving existing CDN-cached media, show a friendly retry on new uploads, monitor the status page. Our-side errors: fix clock/CORS/credentials. Stuck `pending` assets older than 24h are swept by the janitor job (delete row + object if any).

**Verify** — a test upload completes presign→PUT→complete→renders; media success ratio > 98%.

**Evidence:** `MEDIA-…: presign 5xx 11:00Z; cause clock skew 6m; chrony resync; success 99% 11:12Z`.

---

### RB-23 — Clock skew / NTP (SEV3)

**Trigger:** A29; JWT `iat`/`exp` failures, presign signature mismatches, TLS oddities.

```bash
timedatectl
chronyc tracking 2>/dev/null | grep -E 'System time|Leap'
sudo systemctl restart systemd-timesyncd   # or chronyd
sleep 5; timedatectl | grep 'System clock synchronized'
```

All nodes must be within ±1s. Presign and JWT both fail outside their windows; a skew explains simultaneous auth+media failures better than any code bug. Verify by re-running the failing operation.

**Evidence:** `INC-…: node clock +6m; chrony resync; offset 0.002s; auth/media recovered 11:12Z`.

---

### RB-24 — Rate-limit false positives (SEV3)

**Trigger:** A30; legitimate users getting 429, especially on shared mobile NAT (many users behind one IP).

**Diagnose**

```bash
curl -s https://api.nexus.mm/graphql -X POST -H 'content-type: application/json' \
  -d '{"query":"{__typename}"}' -D - -o /dev/null | grep -i ratelimit
$R --scan --pattern 'rl:*' | wc -l
```

**Mitigate** — move the limit key from IP to `(user_id or device_key)` for authenticated calls; raise the per-IP ceiling for Myanmar carrier NAT ranges; keep strict limits on auth and signup. Change limits via config, not deploy. Confirm the change with the same probe.

**Evidence:** `INC-…: 429s from carrier NAT <cidr>; key moved to device key; 429 ratio 15%→0.4% 13:30Z`.

---

## 7. Scheduled maintenance runbooks

### 7.1 Daily (5 min, automated + eyeball)

```bash
# Backup freshness and last restore-verify
sudo -u postgres pgbackrest --stanza=nexus info | tail -20
# Outbox drained, job failures
$PG -c "select count(*) from ops.outbox where published_at is null;"
$PG -c "select count(*) from ops.job_runs where status='failed' and created_at>now()-interval '24 hours';"
# Disk and DB size trend
df -h / | tail -1
$PG -c "select pg_size_pretty(pg_database_size('nexus'));"
```

### 7.2 Weekly

1. Patch window (see 7.5): `unattended-upgrades` report review; kernel reboot if flagged.
2. `pgbackrest verify`; confirm offsite object count grew.
3. Alert review: any alert with no action in 30 days → tune or delete.
4. Review rate-limit and error-code dashboards for new patterns.
5. Rotate the on-call handover note.

### 7.3 Monthly

1. **Restore drill** (RB-10) on an isolated host — required evidence for the monthly ops report.
2. Index health and bloat:

```bash
$PG -c "select relname, n_dead_tup, last_vacuum, last_autovacuum
        from pg_stat_user_tables order by n_dead_tup desc limit 10;"
$PG -c "select * from pg_stat_progress_vacuum;"   # if a vacuum is running
```

3. Slow-query review from `pg_stat_statements` (top by total_exec_time).
4. Cost review: R2 egress/storage, server, monitoring — compare to Part 15 model.
5. Dependency and CVE scan (`govulncheck`, `npm audit`, `flutter pub outdated`); schedule upgrades.
6. Key/secret age check (age since last rotation) per Part 08 inventory.

### 7.4 Quarterly

1. Full disaster-recovery exercise: restore to a clean host, boot the stack, run smoke, record RTO/RPO achieved.
2. Access review: staff list, roles, SSH keys, Cloudflare Access policy.
3. Load test at 2× peak (Part 13).
4. Security review of new dependencies and any new external integration.
5. Refresh the runbooks against reality (any command that failed in a drill gets fixed here).

### 7.5 Patch window procedure

```bash
# 1. Announce in the ops channel; confirm no deploy or migration in flight.
# 2. Snapshot: ensure a fresh base backup exists.
sudo -u postgres pgbackrest --stanza=nexus --type=full backup
# 3. Apply updates (security only on prod unless planned otherwise).
sudo apt-get update && sudo apt-get -y upgrade
sudo needrestart -b   # lists services needing restart
# 4. Restart in dependency order; keep the standby slot untouched for instant rollback.
#    Patch one BFF slot, verify, switch, then patch the other.
# 5. Reboot only if kernel/libc requires it; drain first (switch traffic to the patched slot).
sudo reboot
```

After reboot, run the first-five-minutes triage and the deploy smoke test.

---

## 8. Change management

| Change type | Approval | Window | Rollback |
|---|---|---|---|
| Code deploy | PR review + CI green; prod deploy by CI only | Any time; avoid Fri 17:00 → Mon 09:00 Asia/Yangon for risky changes | Slot flip (RB-02) |
| Expand migration | DBA review of DDL; runs with deploy | Same as deploy | Safe (additive) |
| Contract migration | DBA + backend lead; ships ≥1 release after code stops using old shape | Same | Roll forward only |
| Config/remote config | Product owner for user-facing values; backend lead for limits | Any | Revert value |
| Infra/Nginx/systemd | Platform review; staged (one slot / reload) | Business hours | `git revert` + reload |
| Secrets/keys | Owner-run procedure (Part 08); dual control | Business hours | Old key in JWKS 15 min |
| Emergency hotfix | IC approval during incident; post-hoc PR | Immediate | Slot flip |

**Freeze windows:** no deploys during an open SEV1/SEV2 except the fix itself; no schema changes on Fridays; no deploys on Myanmar public holidays without an on-call engineer confirmed available.

---

## 9. Incident process and postmortems

**Lifecycle:** Detect → Triage (5 min) → Mitigate (restore service) → Resolve (fix root cause) → Verify → Postmortem (within 5 business days for SEV1/2) → Action items tracked to closure.

**Postmortem template** (`docs/ops/incidents/PM-YYYYMMDD-<slug>.md`):

```markdown
# Postmortem — <title>

- Incident ID / severity / duration (UTC):
- Customer impact (who, what, how many, for how long):
- Detection (alert? user report? how long to detect?):
- Timeline (UTC, one line per event with actor):
- Root cause (technical, no blame):
- Contributing factors:
- What went well / what went poorly:
- Action items (owner, due date, tracking issue):
  - [ ] …
- Evidence links (CI run, commit SHA, dashboards, logs snapshot):
```

Blameless rule: describe systems and decisions, never individuals. Every SEV1/2 produces at least one action item with an owner and a date; the ops lead reviews open items weekly until closed.

---

## 10. Communication templates

**Status page — investigating (SEV1):**

> **[Investigating] Elevated errors on API** — We are investigating reports of failed requests affecting the app. Some users may be unable to load feeds or post. We will update within 15 minutes. (Myanmar: အက်ပ် အသုံးပြုရာတွင် အမှားအယွင်း ဖြစ်ပေါ်နေမှုကို စစ်ဆေးနေပါသည်။ ၁၅ မိနစ်အတွင်း အခြေအနေ ထပ်မံ အသိပေးပါမည်။)

**Status page — identified:**

> **[Identified] API errors** — We have identified the cause and are applying a fix. Expected recovery in ~20 minutes. No action is needed from you.

**Status page — resolved:**

> **[Resolved] API errors** — Service is fully restored as of 14:25 UTC. Posts and messages made during the incident may need a retry. We are conducting a review and will share findings.

**User-facing in-app / support macro — data-loss window (real restore):**

> Some activity between HH:MM and HH:MM (Myanmar time) may not have been saved. Please re-check your recent posts and messages.

**Internal escalation message (page):**

> SEV1 — <symptom> starting HH:MMZ. IC: <name>. Impact: <one line>. Join #inc-<id>. Do not deploy until IC clears.

All user-facing copy is approved by the product owner; Myanmar copy is reviewed by the native reviewer (Part 04 localization rules) before publishing, except the pre-approved status-page phrases above.

---

## 11. Escalation matrix (roles, not individuals)

| Situation | First | Then | Notify |
|---|---|---|---|
| SEV1 any | On-call primary | Engineering lead (10 min no-ack) | Owner + product owner |
| Data loss / restore | On-call + DBA | Engineering lead | Owner, product owner |
| Security breach | On-call + security lead | Engineering lead | Owner; legal/regulatory per Part 08 |
| CSAM / minor safety | T&S lead | Owner | Legal per runbook; do not discuss externally |
| Store rejection / takedown | Mobile lead | Product owner | Owner |
| Payment/reconciliation | Backend lead + finance role | Owner | — |
| Cloudflare/R2 provider incident | Platform | Engineering lead | Product owner if user-visible |
| Legal request (data/subpoena) | Owner | Legal counsel | Do not act on the request until counsel confirms scope |

Contact details live in the password manager (owner-run), not in this repository. The on-call rotation is in the scheduling tool; the handover note is in `/opt/nexus/docs/ops/handover.md`.

---

## 12. Operational checklists

**Pre-deploy (every deploy)**

- [ ] CI green on the exact SHA being deployed (record SHA + run ID).
- [ ] Migration reviewed; expand-only or contract-after-code.
- [ ] Backup taken within 24h; `pgbackrest info` shows a recent full/base.
- [ ] Rollback slot identified and healthy (`previous` file correct).
- [ ] On-call aware; no freeze window active.

**Post-deploy (first 15 min)**

- [ ] `/healthz` and a real GraphQL query succeed on the new slot before switching.
- [ ] Switch upstream; smoke test (login, feed, post, chat send) passes.
- [ ] Error ratio and p95 latency flat vs pre-deploy for 10 min.
- [ ] No new error codes in logs; outbox draining.

**Daily** — §7.1 · **Weekly** — §7.2 · **Monthly** — §7.3 · **Quarterly** — §7.4.

**Go-live readiness (feeds Part 15)** — backups verified by restore, alerts routed to a real phone, on-call staffed, runbooks printed/accessible offline, status page live, support macros loaded, incident template ready.

---

## 13. Failure injection and game days

Run quarterly, in staging, with a written hypothesis and a stop condition.

| Experiment | Inject | Pass condition |
|---|---|---|
| Kill DB primary | `systemctl stop postgresql@16-main` | Failover or restore within RTO; no corrupt data; alert within 1 min |
| Kill active BFF | `systemctl stop nexus-bff@blue` | Auto or manual failover to green; < 30s user impact |
| Fill disk to 95% | allocate file | Disk alert; documented mitigation executed |
| Redis OOM | `maxmemory` shrink | Fail-closed auth, fail-open UX; no security bypass |
| Outbox stall | stop worker 10 min | Backlog alert; drains cleanly on restart |
| Token replay | reuse an old refresh in staging | Reuse detected, family burned |
| Ledger tamper | attempt unbalanced insert | Constraint rejects; alert fires |
| Bad deploy | ship a known-bad build to staging | CI catches or rollback under 5 min |

Record results in `docs/ops/gameday/YYYY-QN.md`; every failed pass becomes an action item.

---

## 14. Command cheat sheet

```bash
# Health / version
cat /opt/nexus/current
curl -fsS http://127.0.0.1:9080/healthz; curl -fsS http://127.0.0.1:9081/readyz
curl -fsS https://api.nexus.mm/version

# Services
systemctl --failed
systemctl status 'nexus-*' --no-pager | grep -E 'Active:|●'
journalctl -u nexus-bff@blue -n 200 -o cat
journalctl -u 'nexus-*' --since "1 hour ago" -o cat | grep 'level=error' | tail -50

# Deploy
cd /opt/nexus && ls -lt releases | head; cat current previous
sudo deploy/switch-upstream.sh green
deploy/smoke.sh https://api.nexus.mm

# Database
sudo -u postgres pg_isready
$PG -c "select 1"
$PG -c "select state,count(*) from pg_stat_activity group by 1;"
$PG -c "select pg_size_pretty(pg_database_size('nexus'));"
sudo -u postgres pgbackrest --stanza=nexus info
sudo -u postgres pgbackrest --stanza=nexus check

# Redis
$R ping; $R info memory | head; $R --bigkeys

# Nginx / TLS
sudo nginx -t && sudo systemctl reload nginx
tail -n 50 /var/log/nginx/nexus-api.error.log
echo | openssl s_client -connect api.nexus.mm:443 -servername api.nexus.mm 2>/dev/null | openssl x509 -noout -dates

# Disk
df -h; du -xh /var/lib/postgresql/16/main | sort -rh | head
sudo journalctl --vacuum-size=200M
```

---

## 15. Definition of done for this part

This part is only "done" when, on the real production host:

1. Every alert in §3 is wired to a receiver and names its runbook.
2. A synthetic SEV1 (kill the active BFF) is detected and recovered using RB-01/RB-02 in a drill, with a timestamped evidence line.
3. A restore drill (RB-10) has passed on an isolated host and produced a recovery-point record.
4. The ledger reconciliation (RB-11) queries return empty on current data.
5. On-call rotation is staffed, the handover note exists, and contact details are in the password manager.
6. The status page and support macros are live and the product owner has approved the copy.

Evidence goes to `docs/production-guide/evidence/ops-readiness.md` with the drill dates, the alerts tested, and the SHA of the runbook version used.
