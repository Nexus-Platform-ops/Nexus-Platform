# Part 13 — Quality Assurance & Release Gates

Version: 1.0 · Date: 2026-12-05
Depends on: Parts 02–12. Complements Part 08 (security) and Part 10 (operations).
Owner: QA lead (or backend lead wearing the hat at MVP) + product owner for sign-off.

This part defines how correctness is proven, which environments and data are allowed, what "tested" means for each surface, and the exact gate that must close before each stage of the roadmap advances. A gate closes on **evidence**, not on a verbal "it works": a commit SHA, a CI run ID, a named test suite, and an approver.

> **Rule:** local green is not a gate. A gate requires the CI run for the exact SHA being shipped, plus the manual evidence listed for that gate. If the evidence file is missing, the gate is open, regardless of how confident anyone feels.

---

## 1. Quality strategy

### 1.1 Test pyramid (and what sits outside it)

| Layer | Scope | Tool | Runs | Target |
|---|---|---|---|---|
| Unit | Pure functions, validation, pricing, JWT claims, hashing | `go test`, `flutter test`, `vitest` | Every push | Fast (<5 min total), high coverage of decision logic |
| Integration | Resolvers against a real Postgres+PostGIS+Redis | `go test -tags=integration`, testcontainers or CI services | Every PR | All DB invariants and transactions |
| Contract | GraphQL schema stability, client↔server field usage | gqlgen snapshot diff, persisted-query validation | Every PR | Zero unapproved breaking changes |
| End-to-end (mobile) | Critical journeys on a real device/emulator | Flutter `integration_test` on CI device farm | Nightly + release | 8 core journeys (§5.3) |
| End-to-end (dashboard) | Owner flows incl. money and moderation | Playwright | Every PR + nightly | All RBAC paths |
| Non-functional | Load, security, accessibility, localization | k6, ZAP, manual matrix | Per gate | §7–§9 |
| Exploratory | Human judgment, edge cases, "try to break it" | Manual session with charter | Per gate | Charter + notes recorded |

Coverage is not a target number. The target is: **every invariant in Part 03 and every security rule in Part 08 has at least one test that fails if the rule is removed.** A coverage report that is high while an invariant is untested is a false signal; the invariant list is the checklist.

### 1.2 Environments

| Env | Purpose | Data | Who deploys | Notes |
|---|---|---|---|---|
| Local | Development | Synthetic seeds | Developer | `deploy/docker-compose.dev.yml` (Part 02) |
| CI | Automated tests | Ephemeral Postgres/Redis services, migrated from zero | CI | No shared state; parallel jobs isolated |
| Staging | Manual QA, load, pentest, store screenshots | Synthetic dataset generated per reset | CI (same pipeline as prod) | Mirrors prod topology: Nginx, blue/green, Cloudflare tunnel optional |
| Production | Users | Real | CI only | No manual SSH deploys |

Staging is rebuilt from migrations + seed, never restored from production. A bug that only reproduces with production data is investigated with a **sanitized extract** approved by the owner (no emails, no message content), or reproduced synthetically.

### 1.3 The fresh-DB rule

Every integration test run and every staging reset starts from an empty database and applies **all migrations from 001**. This catches:

- migrations that only work on top of an already-migrated DB,
- missing grants/default privileges,
- triggers/functions that reference objects created later,
- seed assumptions.

CI enforces it as a dedicated job (`migrate-fresh`) and a nightly drift check compares `schema_migrations` on staging against the repo head. A migration that cannot run from zero is rejected in review, even if it works on the developer's machine.

```bash
# local fresh check (Part 02): throwaway cluster on 55432
docker compose -f deploy/docker-compose.dev.yml up -d db
"$PSQL" "postgresql://nexus:nexus@localhost:55432/nexus?sslmode=disable" \
  -v ON_ERROR_STOP=1 -f deploy/migrate.sh   # or: go run ./cmd/migrate up
```

### 1.4 Test data policy

- **Synthetic only** in CI/staging: generated names like `Test User 0042`, IDs like `u0042`, townships from the seeded list.
- **No production PII** in fixtures, screenshots, bug reports, or test logs. If a production row must be referenced, use its UUID prefix only.
- Factories live in `internal/testdata` (Go) and `test/factories` (Flutter); each creates the minimum rows needed, inside a transaction that rolls back where possible.
- Seed profiles for manual QA are documented (Part 02): normal user, business owner, moderator, staff. Their credentials are dev-only and never reused in production.

---

## 2. Backend testing

### 2.1 Unit tests

Table-driven, no DB. High-value targets:

| Area | Cases that must exist |
|---|---|
| Reach pricing | 4/8/15 accepted; 0, 3, 5, 100 rejected; cost always equals tenths |
| Custom ID | 4–16 chars; lowercase letters/digits only; reserved list rejected; normalization idempotent; Unicode lookalikes rejected |
| JWT | correct claims, 15-min expiry, wrong audience/issuer rejected, `alg=none` rejected, key-id unknown rejected |
| Refresh | hash comparison, reuse detection, family burn idempotent |
| Google token | wrong audience, expired, wrong issuer, email unverified (if required), malformed |
| Apple token | JWKS rotation, wrong nonce, wrong audience, expired |
| Webhook | signature valid/invalid, replay (same event id), unknown order |
| Pagination cursor | round-trip, tamper detection, stable ordering |

```go
func TestCostPoints(t *testing.T) {
    cases := []struct{ in, want int; ok bool }{
        {4, 4, true}, {8, 8, true}, {15, 15, true},
        {0, 0, false}, {3, 0, false}, {5, 0, false}, {100, 0, false},
    }
    for _, c := range cases {
        got, err := CostPoints(c.in)
        if (err == nil) != c.ok || got != c.want {
            t.Fatalf("CostPoints(%d) = %d,%v want %d,ok=%v", c.in, got, err, c.want, c.ok)
        }
    }
}
```

Fuzzing: `FuzzCustomID` and `FuzzCursor` run 30s in nightly CI; any panic or accepted-invalid input fails the run.

### 2.2 Integration tests (real Postgres)

Each test opens a transaction, seeds, exercises the resolver/SQL, asserts, rolls back. Required suites:

1. **Onboarding transaction** — duplicate custom ID under concurrency: two goroutines create the same ID; exactly one succeeds; the loser gets `register.id_taken`, never a 500.
2. **Device binding** — one active device per account enforced by the partial unique index; migration once per 30 days; 24h cancel window; second migration in 30 days rejected with the support path.
3. **Refresh rotation** — rotate, reuse old token, family burned, all siblings rejected.
4. **Business post spend (the critical one)** — concurrent double-spend:

```go
func TestBoostDoubleSpend(t *testing.T) {
    // wallet = 50, two concurrent purchases of 50
    var wg sync.WaitGroup
    var ok, insufficient int32
    for i := 0; i < 2; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            err := svc.PurchaseBoost(ctx, businessID, postID, idemKey())
            switch {
            case err == nil: atomic.AddInt32(&ok, 1)
            case errors.Is(err, ErrInsufficientPoints): atomic.AddInt32(&insufficient, 1)
            default: t.Errorf("unexpected: %v", err)
            }
        }()
    }
    wg.Wait()
    if ok != 1 || insufficient != 1 {
        t.Fatalf("want exactly one success, got ok=%d insufficient=%d", ok, insufficient)
    }
    assertLedgerBalanced(t, businessID)      // sum postings = 0
    assertWallet(t, businessID, 0)           // never negative
}
```

5. **Ledger invariants** — unbalanced insert rejected; direct balance update blocked; idempotency key replay returns the same entry; every seed path balances.
6. **Feed isolation** — business posts never appear in `social.for_you_posts`; boost pins only within the same township; blocked users' posts excluded.
7. **Moderation** — P1 auto-quarantine; suspension blocks posting and chat; legal hold blocks deletion.
8. **Dating** — 18+ confirmation required to enable; match pair canonical ordering (`user_a < user_b`); openers limit and dormancy job.
9. **RLS** — for each role, a query as role A cannot see role B's rows. Run the permission matrix from Part 03 §019 as a test table.
10. **Vouchers** — redeem once; second attempt fails generically; expired/void rejected; concurrent redemption of the same code yields one success.

### 2.3 Database invariant tests (schema-level)

These run against the migrated schema, independent of app code:

```sql
-- must return zero rows
select je.id from ledger.journal_entries je
join ledger.postings p on p.entry_id = je.id
group by je.id having sum(p.amount) <> 0;

-- wallet cannot go negative even via a crafted insert (expect error)
-- begin; insert into ledger.postings ... ; rollback;

-- audit_log rejects updates
-- update ops.audit_log set action='x' where id=...;  -- expect error
```

CI job `db-invariants` runs them after a fresh migrate and after seeding.

### 2.4 GraphQL contract tests

- **Schema snapshot:** `schema.graphql` is generated in CI and diffed. Additions pass; removals/renames of fields used by clients fail unless the PR carries the `schema-approved` label and a client-compat note (Part 05 policy).
- **Persisted queries:** every operation in the client manifest validates against the schema; unknown fields fail.
- **Complexity/depth:** a query over the limit returns `query_too_complex`, tested with a crafted deep query.
- **Error codes:** every documented code has a test that produces it (Part 05 table), so the client's mapping never drifts.

---

## 3. Flutter testing

### 3.1 Widget tests

Cover: onboarding validation states (checking/available/taken, disabled CTA), composer tier gating (3 vs 4 tabs, points panel), offline banner and queue badge, error/empty/loading states, theme switch persistence, Myanmar line-height rendering, tap target sizes.

Golden tests: **only in CI** (Linux) with bundled Myanmar fonts. Local Windows goldens are known-flaky (font rasterization) and are never regenerated locally; a local mismatch is ignored unless CI fails.

### 3.2 Integration tests (device farm)

Eight journeys, each run on at least one low-end Android (2 GB RAM, Android 10) and one iPhone (or simulator on macOS CI):

1. First run → Google sign-in (mock provider in staging) → onboarding → Home.
2. Create photo post → appears in For You.
3. Business mode on → composer shows 4 tabs → business post → lands in Nearby only → points deducted.
4. Chat: send offline → queued → reconnect → delivered once.
5. Discover → group → event interested toggles.
6. Profile → invite share → toast + clipboard.
7. Settings → theme dark → kill app → relaunch → still dark.
8. Device blocked screen → support CTA opens the support channel.

Provider sign-in in staging uses a test identity injected by the staging BFF (flag `STAGING_AUTH_BYPASS=1`, never enabled in production) so the farm does not need real Google accounts.

### 3.3 Accessibility and localization QA

| Check | Criterion | Method |
|---|---|---|
| Screen reader | Every control has a label; onboarding fields announce errors | TalkBack + VoiceOver pass on core journeys |
| Contrast | Text ≥ 4.5:1, large text ≥ 3:1 in both themes | axe/contrast tool + manual spot check |
| Text scaling | 1.3× system font: no clipped labels, no overlap | Manual on 375 pt width |
| Myanmar rendering | Line-height 1.75; no clipped ascenders/descenders; no ellipsis without test | Visual checklist on every screen with Myanmar text |
| Tap targets | ≥ 44×44 pt | Widget test asserts hit boxes |
| Motion | Theme crossfade ~220 ms; reduce-motion respected | Manual |
| Keyboard | Onboarding navigable by keyboard/focus order | Manual |

Localization QA also verifies that no English string leaks into a Myanmar-first screen (except approved product terms) and that error codes map to localized messages, not raw English.

### 3.4 Device and network matrix (Myanmar reality)

| Dimension | Values tested |
|---|---|
| OS | Android 10, 12, 14; iOS 16, 17 |
| Hardware | Low-end 2 GB RAM; mid-range; iPhone SE-class |
| Network | Wi-Fi; 4G; throttled 3G (400 kbps, 300 ms RTT); flaky (20% loss); offline→online |
| Locale | `my_MM`, `en_US`; 12h/24h clock |
| Storage | <200 MB free (media cache behaves) |

The throttled and flaky profiles are mandatory for chat, feed pagination, and media upload; a feature that only works on Wi-Fi is not done.

---

## 4. Dashboard testing

Playwright suite (staging, seeded staff):

1. Staff login → TOTP → cookie set → dashboard loads; CSRF token required on mutations.
2. RBAC: moderator cannot open Points/Ledger; analyst read-only; owner all. Each denied route returns 403 in UI and API.
3. Moderation: open P1 report → quarantine → action recorded in audit; audit row immutable.
4. Money: find order → view wallet → adjust with reason → approval required above threshold → second staff approves → ledger entry + audit exist.
5. Verification: approve with evidence → badge appears in app (API check).
6. Reconciliation panel: seeded duplicate is flagged.
7. Session timeout and logout clear the cookie; replayed CSRF fails.
8. Every mutation writes an audit row (assert via API query after each).

---

## 5. End-to-end journeys (release suite)

Minimum release suite (manual or automated) before any production rollout:

1. New user: welcome → provider → onboarding (taken ID once, then available) → Home → post → like → comment.
2. Returning user: resume → Home → feed pagination → Nearby with township pill.
3. Chat: two users, online send/receive; offline queue; block stops delivery.
4. Business: top-up via voucher → business post at 0.8 km → Nearby first → boost → pinned 3 days (simulated clock).
5. Verification: submit → approve → badge.
6. Safety: report → P1 quarantine → suspended user cannot post.
7. Dating (18+): enable → like → match → opener limit → dormancy after 7 days (simulated).
8. Settings: theme, language notice, township change, logout, delete account (staging executes soft delete).

A journey is "pass" only when every success criterion in the corresponding Part is observed, not just that no crash occurred.

---

## 6. Performance and load testing

### 6.1 Targets (staging, production-like hardware)

| Scenario | Load | Target |
|---|---|---|
| Feed read | 200 rps sustained, 10 min | p95 < 400 ms, error < 0.5% |
| Post create | 50 rps | p95 < 500 ms |
| Chat send (WS) | 1,000 concurrent sockets, 20 msg/s each | delivery p95 < 3 s, no dropped messages |
| Business post | 20 rps | p95 < 700 ms, ledger balanced |
| Media presign | 50 rps | p95 < 200 ms |
| Mixed soak | 2× expected peak, 2 h | no memory growth > 10%, no error budget burn |
| Spike | 0→5× peak in 60 s | recovers within 2 min, no crash |

Expected launch peak is modest (hundreds of concurrent users); the gate is **2× the modeled peak**, not an arbitrary internet-scale number. Targets are re-baselined when Part 12 shows real traffic.

### 6.2 k6 script skeleton

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  scenarios: {
    feed: { executor: 'constant-arrival-rate', rate: 200, timeUnit: '1s',
            duration: '10m', preAllocatedVUs: 100, maxVUs: 400 },
  },
  thresholds: {
    http_req_failed: ['rate<0.005'],
    'http_req_duration{name:feed}': ['p(95)<400'],
  },
};

const QUERY = `query Feed($cursor:String){ forYou(first:20, after:$cursor){ edges{ node{ id } } pageInfo{ endCursor hasNextPage } } }`;

export default function () {
  const res = http.post(`${__ENV.API}/graphql`,
    JSON.stringify({ query: QUERY }),
    { headers: { 'content-type': 'application/json',
                 authorization: `Bearer ${__ENV.TOKEN}` }, tags: { name: 'feed' } });
  check(res, { 'status 200': (r) => r.status === 200 });
  sleep(0.2);
}
```

Chat load uses a small Go program with `nhooyr.io/websocket` (or k6 `ws`) to hold sockets and measure server→client delivery timestamps. Results are stored in `docs/qa/load/<date>.md` with graphs, hardware, and the commit SHA.

### 6.3 Capacity verification

Before G8, run the soak at projected launch concurrency plus 100%, then verify:

- Postgres connections < 70% of max, no lock waits > 1 s,
- Redis memory < 70% with steady evictions = 0,
- Node CPU < 70% at p95 load,
- Outbox lag stays < 5 s under load,
- p95 latency within SLO for the whole soak.

---

## 7. Security testing

| Activity | Tool / method | Frequency | Gate |
|---|---|---|---|
| Secret scan | gitleaks | Every push | G0 |
| Dependency CVEs | govulncheck, npm audit, osv-scanner | Every PR + nightly | G0 |
| SAST | staticcheck + gosec (Go), eslint security (TS) | Every PR | G0 |
| DAST baseline | OWASP ZAP baseline against staging | Nightly + pre-G7 | G7 |
| Authorization matrix | Automated test per role × resource (Part 08 §actor rule) | Every PR | G2–G6 |
| IDOR probes | Try another user's IDs on every `byId` resolver | Every PR (table test) | G2 |
| Rate-limit tests | Exceed each limit, assert 429 and no bypass via headers/IP spoof | Every PR | G1 |
| Token abuse | Replay, alg=none, wrong aud, expired, revoked | Every PR | G1 |
| Upload abuse | Wrong MIME, oversized, polyglot, EXIF location | Every PR | G2 |
| Webhook forgery | Unsigned/replayed/oversized payloads | Every PR | G4 |
| Independent pentest | External firm, grey-box, staging + prod read-only | Once before G7 | G7 |

**Pentest scope (RFP minimum):** auth flows (Google/Apple, refresh), device binding and migration, IDOR across posts/chats/media/orders, GraphQL abuse (depth, batching, introspection), upload pipeline, admin API and RBAC, webhook forgery, rate limiting, business logic (double-spend, negative balance, voucher brute force), privacy (township leakage, analytics PII), infrastructure exposure (SSH, Nginx, headers, TLS).

**Remediation SLA:** critical 72 h, high 7 days, medium 30 days, low next release. G7 cannot close with an open critical/high. A retest letter from the firm is required evidence.

---

## 8. Release-blocking defect policy

| Severity | Definition | Release impact |
|---|---|---|
| S1 | Data loss, security breach, payment error, crash on launch, total outage | Blocks release; hotfix immediately |
| S2 | Core journey broken for a class of users (e.g., onboarding fails on iOS 17) | Blocks release |
| S3 | Workaround exists; degraded but usable | May ship with owner approval + known-issues note |
| S4 | Cosmetic | Ships; backlog |

Triage SLA: S1 1 h, S2 4 h, S3 next business day. Every S1/S2 gets a regression test before closure; a fix without a test is reopened.

**Known-issues list** ships with each release (`docs/qa/known-issues-<version>.md`), approved by the product owner, and is included in store release notes when user-visible.

---

## 9. Release gates G0–G8

Gates mark the evidence checkpoints in the roadmap. They map to the stage plan as: foundations/identity/social up to **G5**, business/growth up to **G6**, hardening **G7**, launch **G8**; Dating (G6 in the product map) may remain behind a flag past G8 if moderation staffing is not ready, without blocking the social launch. External gates: an **independent pentest** is mandatory before G7 exit, and **moderation staffing with a P1 SLA** is mandatory before Dating is enabled for users and before G8.

### 9.1 Gate definitions

| Gate | Theme | Entry criteria | Exit criteria (evidence required) | Approver |
|---|---|---|---|---|
| **G0** | Foundations | Repo, CI, environments planned | CI runs lint/vet/staticcheck/govulncheck/tests; fresh-DB migrate passes; dev compose boots; backup+restore drill passes; secrets scan clean; staging exists | Eng lead |
| **G1** | Identity | G0 closed | Google+Apple verification tests (positive/negative); onboarding incl. ID race; refresh rotation + reuse burn; device bind + 1/30-day migration + 24h cancel; session revocation; rate limits on auth; mobile onboarding journey passes on 2 devices | Eng lead + Product |
| **G2** | Social core | G1 closed | Post create (3 kinds), media pipeline with EXIF strip, For You excludes business posts, Nearby township behavior, likes/comments, block/mute, report intake + P1 quarantine; feed load test meets SLO; IDOR and upload abuse tests pass | Eng lead + T&S lead |
| **G3** | Chat | G2 closed | Chat open/send idempotency, offline queue and reconnect exactly-once, WS auth, block enforcement, push delivery on 2 platforms, dormancy job; chat load test (1,000 sockets) meets delivery SLO | Eng lead |
| **G4** | Business & money | G3 closed | Tier gating; ledger invariants; pricing 4/8/15; double-spend test; voucher issue/redeem; boost lifecycle; verification flow; receipt generation; reconciliation day-1 empty; dashboard money screens with RBAC + audit; month-end dry run | Eng lead + Owner |
| **G5** | Growth | G4 closed | Referral attribution server-side; group create; event interest; growth events emitted and visible; no PII in analytics; k≥20 suppression verified | Product + Eng |
| **G6** | Dating (flag) | G5 closed | 18+ gate enforced; dating profile/photos; like/match canonical; 3 openers / 7 days config-driven; dating isolation from social reports; moderation coverage for dating reports; staffing confirmed | T&S lead + Product |
| **G7** | Hardening | G6 (or dating explicitly deferred in writing) | Pentest complete; all critical/high fixed and retested; load at 2× peak within SLO; DR drill meets RTO 2h / RPO 15m; accessibility + localization pass; dashboards/alerts live; on-call staffed; runbooks drilled | Eng lead + Owner |
| **G8** | Launch | G7 closed | Store listings approved; staged rollout plan; status page; support macros; privacy policy published; final go/no-go signed; rollback rehearsed in prod-like env | Owner |

"Deferred in writing" for Dating means a signed note in the G7 evidence file: dating flag remains off, store listing does not advertise dating, and no dating surface is reachable. The flag itself must have been tested at G6.

### 9.2 Gate execution procedure

1. Author opens `docs/production-guide/evidence/Gx.md` from the template (§10.1) and fills every row with a link or command output.
2. CI run for the candidate SHA must be green; the SHA and run ID are recorded at the top.
3. Manual evidence (device matrices, exploratory charters, dashboards screenshots with timestamps) is attached or linked.
4. Approver reviews; any missing row = gate open. Approver signs with name, role, date.
5. Only then does the roadmap stage advance or the production deploy proceed.

A gate can be reopened if a post-release incident reveals a gap; the reopening is recorded in the same file and triggers a regression test.

---

## 10. Evidence log and sign-off templates

### 10.1 Gate evidence file

```markdown
# Gate G4 — Business & money

- Candidate SHA: <40-char sha>
- CI run: <provider>/<repo>/actions/runs/<id> (status: green, <date>)
- Migration version: <n> (fresh migrate job: green)
- Environment: staging <deploy id>

## Automated evidence
| Suite | Command | Result | Artifact |
|---|---|---|---|
| Ledger invariants | `go test ./internal/ledger/... -tags=integration` | PASS 41/41 | <link> |
| Double-spend | `go test -run TestBoostDoubleSpend -count=50` | PASS | <link> |
| Contract | schema diff | no breaking changes | <link> |
| Dashboard RBAC | `npx playwright test money.spec.ts` | PASS 12/12 | <link> |

## Manual evidence
| Check | Tester | Date | Notes |
|---|---|---|---|
| Voucher redeem on Android 10 | QA | 2026-12-04 | reuse rejected, generic error |
| Receipt sequential numbering | Owner | 2026-12-04 | NX-2026-0007..0012 |
| Month-end dry run | Owner | 2026-12-04 | WASP 45.2, liabilities reconcile |

## Exceptions / known issues
- <none | S3: … approved by …>

## Sign-off
- Engineering: ____________ date ______
- Product: ________________ date ______
- Owner (money): __________ date ______
```

### 10.2 Release sign-off (per store build)

```markdown
# Release sign-off — v1.42.0 (build 142)

- App SHA / tag:
- Backend SHA deployed to prod:
- Gates closed: G0–G8 (links)
- Test summary: <n> automated, <n> manual, 0 S1/S2 open
- Known issues: <file>
- Rollout plan: Play 5% → 25% → 100% (24h observation each); iOS phased 1d/2d/5d
- Rollback: previous AAB/version available; server rollback slot <green/blue>
- Approvals: Eng ____ Product ____ Owner ____ Date ____
```

---

## 11. Gap analysis against the v7 spec report (B1–B5)

The v7 report listed five open production specs. This is where each stands and how it is verified; it is the bridge between the usability-tested prototype and the built system.

| Gap | Decision now recorded | Implementation reference | Verification |
|---|---|---|---|
| **B1** Device reset / phone migration | Self-serve **1 migration / 30 days**, Google re-auth, **24h cancel window**, support beyond that; events auditable | Part 03 `device_migrations`, Part 04 bind/migrate, Part 08 anti-evasion | G1 tests: one active device, 30-day cap, cancel window, second migration → support; audit rows present |
| **B2** Dating openers & dormancy | **3 openers / 7 days**, stored in `ops.remote_config`, changeable without release; revisit only with data | Part 03 config seed, Part 04 job, Part 05 `AppConfig` | G6: opener limit enforced server-side; dormancy job at 7 days; config change reflected in app without deploy; usability test result recorded |
| **B3** Backend & cloud | **Go + PostgreSQL/PostGIS + Redis + R2** (the Firebase/Firestore option in v7 is superseded by D-004; the system already runs this stack) | Parts 03, 04, 09 | G0/G1: environments, migrations, backups, deploy pipeline — all on the actual stack |
| **B4** Myanmar localization | **Myanmar-first UI**, English fallback, 40-string seed table, Noto Sans Myanmar at 1.75 line-height | Part 04 locale files, Part 06 ARB, Part 08/13 checklists | G7: native-speaker review; no truncation; no English leak on Myanmar screens; errors localized |
| **B5** Moderation & safety | **18+ self-declare + visible enforcement**; report taxonomy with minor-priority routing; admin MVP; CSAM legal-hold + escalation; KYC deferred to Phase 2 | Parts 03 (`ops`), 07 (dashboard), 08 (playbooks) | G2/G6/G7: P1 quarantine ≤ 30 min, admin actions audited, CSAM runbook drilled, 18+ gate tested; staffing confirmed |

The v7 report also left "device attestation" and "payment provider" open. Device attestation (Play Integrity) is a **risk signal**, not a hard gate, implemented at G1 as configured; payment is manual vouchers at launch with a PSP adapter path (Part 11), so neither blocks the gates.

---

## 12. Regression and hotfix process

**Regression suite:** the G1–G6 automated suites plus the 8 E2E journeys. Run on every PR (fast subset) and nightly (full). A red nightly blocks merging to `main` until fixed or explicitly quarantined with an owner and a date (quarantine list reviewed weekly; nothing stays quarantined across a release).

**Hotfix:** branch from the production tag → minimal fix + regression test → CI green → deploy through the same pipeline (no manual SSH) → gate G7 rules for evidence apply in miniature (`docs/qa/hotfix-<version>.md`: SHA, CI run, test, approver). Server hotfixes use the blue/green rollback/roll-forward in RB-02; mobile hotfixes follow the store expedited path (Part 14) with the same sign-off.

**Release candidate freeze:** after the release build is cut, only S1/S2 fixes may enter; each adds a test and re-runs the full suite. The candidate SHA is immutable; any change produces a new build number.

---

## 13. Definition of done

1. CI enforces: lint/vet/staticcheck/govulncheck, unit+integration tests, fresh-DB migrate, schema diff, Flutter tests (CI goldens), dashboard Playwright, secret scan.
2. Every invariant in Part 03 and every rule in Part 08 has a named test; the mapping is documented in `docs/qa/invariant-coverage.md`.
3. The 8 E2E journeys pass on the device matrix in §3.4, including throttled network and offline transitions.
4. Load test at 2× modeled peak meets the §6.1 targets and the results are archived.
5. Pentest is complete with zero open critical/high and a retest letter.
6. Accessibility and localization checklists are signed by a native reviewer.
7. Gates G0–G8 each have an evidence file with SHA, CI run ID, and approver signature.

Evidence: `docs/production-guide/evidence/G0.md … G8.md`, plus `docs/qa/load/`, `docs/qa/pentest/`, `docs/qa/known-issues-<version>.md`.
