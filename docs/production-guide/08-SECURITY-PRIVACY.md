# Part 08 — Security, Privacy, and Trust & Safety

**Depends on:** 03, 04, 05, 07
**Feeds:** 10, 13, 14

Security here is not a checklist bolted on at the end. The product's promise is "share locally without being tracked"; the architecture must make that true even if the database is copied.

---

## 1. Security invariants

| ID | Invariant | Where enforced |
|---|---|---|
| SEC-01 | No plaintext password, token, or OAuth secret is logged or stored client-side outside secure storage | code + log review |
| SEC-02 | Every request is authenticated or explicitly public; no "trusted" internal route on the public listener | router + Nginx |
| SEC-03 | Every object access re-checks ownership/role from the token, never from request input | resolvers + RLS |
| SEC-04 | Money moves only through balanced ledger entries with idempotency | ledger + DB trigger |
| SEC-05 | No GPS coordinates exist in any table, log, analytics event, or push payload | schema + code review |
| SEC-06 | Uploaded media is re-encoded (EXIF stripped) before it is served | media worker |
| SEC-07 | Staff actions are audited, and audit rows are immutable | DB trigger |
| SEC-08 | Production secrets live in environment files (`600`) or the CI secret store, never in git | process |
| SEC-09 | A revoked session stops working within one access-token lifetime (≤ 15 min) or immediately via the denylist | auth |
| SEC-10 | Deleting an account removes or anonymizes personal data within 30 days, except legally retained financial records | retention job |

---

## 2. Threat model (STRIDE)

| Threat | Example | Control | Residual risk |
|---|---|---|---|
| **Spoofing** | Stolen Google token replayed | Token signature/audience/expiry, nonce for Apple, device binding, refresh rotation | Attacker with a live device session until revocation |
| **Tampering** | Client sends `cost=1` for a business post | Server computes price; DB guard checks reach; client cost ignored | None if code paths hold |
| **Repudiation** | Staff denies suspending a user | Immutable audit with actor, reason, before/after | None |
| **Information disclosure** | Database dump reveals user locations | Township-only storage; no coordinates; encrypted backups | Township re-identification in small cohorts (mitigated §5) |
| **Denial of service** | Auth brute force, feed scraping | Rate limits, WAF, complexity limits, cursor caps | Volumetric DDoS depends on Cloudflare |
| **Elevation of privilege** | Free user calls business mutation | Tier check server-side; business ownership trigger; RLS | None |
| **Account takeover** | Refresh token theft | Rotation + reuse detection + device binding + push alert | Malware on device |
| **Insider abuse** | Staff reads private chats | RLS, role limits, audited reads, no bulk export of messages | Owner is the insider by definition; separation via approvals |
| **Supply chain** | Malicious npm/go dependency | Lockfiles, `govulncheck`, `npm audit`, Dependabot, pinned actions | Upstream compromise |
| **Scraping** | Enumerate users by ID | Rate limits, trigram search min length, no bulk user list without township | Determined attacker with many IPs |
| **CSAM upload** | Illegal content | Hash match, quarantine, P1, legal hold, escalation | Vendor coverage gaps |
| **Minor on Dating** | 17-year-old enables Dating | 18+ attestation, report category, rapid suspension, Phase-2 liveness | Determined minor with false declaration |

### 2.1 Abuse cases specific to this product

1. **Business points fraud:** someone tries to spend points without paying, or replay a top-up. Controls: server ledger, unique payment ref, idempotency, reconciliation, dual control on adjustments.
2. **Account farming:** many accounts on one phone to evade bans. Controls: one active device binding, device migration limits, attestation risk score, registration cooldown after deletion/ban.
3. **Location inference:** combining township + post time + business reach to find a person. Controls: no coordinates, no precise timestamps in public payloads beyond minute-level display, aggregate analytics k≥20.
4. **Dating harassment:** repeated messages after no reply. Controls: 3 openers, block/report, dormancy, rate limits, no read receipts that reveal presence.
5. **Impersonation:** display name copied from a known person. Controls: unique custom ID, report category, verification for businesses, staff impersonation reserved IDs.

---

## 3. Authentication security

### 3.1 Token rules

| Token | Format | TTL | Storage | Revocation |
|---|---|---|---|---|
| Access | EdDSA JWT | 15 min | Client memory only | `sid` denylist in Redis |
| Refresh | 32-byte opaque | 30 days | Secure storage (Keystore/Keychain) | DB row + family burn |
| Admin session | 32-byte opaque | 8 h (30 min idle) | HttpOnly Secure SameSite=Strict cookie | DB row |
| Device key | 32-byte random | device lifetime | Secure storage | revoke device |

- JWT `kid` enables key rotation; publish JWKS with overlapping keys for 24 h.
- Clock skew allowance: 60 s. Reject `iat` in the future by more than 60 s.
- Access tokens are never accepted from cookies or query strings.
- Refresh tokens are single-use; reuse burns the entire family and alerts the user.

### 3.2 OAuth verification

- Google: verify signature, `iss` (`accounts.google.com` or `https://accounts.google.com`), `aud` in configured IDs, `exp`, `sub` present.
- Apple: verify signature, `iss=https://appleid.apple.com`, `aud=bundle id`, `nonce = SHA-256(raw nonce)`.
- Reject unverified email unless the provider asserts verification.
- Do not accept `email` as an identity key; use `(provider, subject)`.

### 3.3 Device binding and migration

- One active device key per account, one active account per device key (partial unique indexes).
- 1 migration / 30 days; 24 h cancel window on the old device; every migration audited.
- New accounts on a device linked to a banned/deleted account within 30 days: blocked with a support path (anti-evasion).
- Attestation (Play Integrity) is a risk signal, not a hard gate at launch.

### 3.4 Brute force and enumeration

- Auth: 10/min/IP, 60/h/IP; progressive delay after failures.
- Custom ID availability: 20/min/IP; responses do not reveal account existence beyond "taken".
- Login errors are identical for unknown vs wrong credential in staff login (after TOTP step).
- Staff lockout after 5 failures for 15 minutes; alert on 3 lockouts/hour.

---

## 4. Authorization model

### 4.1 Actors

| Actor | Identity source | Scope |
|---|---|---|
| Anonymous | none | welcome/config only; nothing user-specific |
| User | access JWT | own data + public content |
| Business owner | user + active business | own business, wallet, posts, boosts |
| Moderator | staff session | reports, users, content; no money |
| Finance | staff session | orders, ledger read, refunds, adjustments |
| Owner | staff session + MFA | everything, with approvals on high risk |
| Worker | internal credential | system jobs only |

### 4.2 Decision rules

```
allow = authenticated
     && resourcePolicy(actor, resource)
     && (tierAllows(actor.tier, operation))
     && (!businessOperation || actor.business.status == active)
     && (!datingOperation || actor.datingProfile.enabled)
```

- Ownership checks are always `WHERE owner_id = $actor` in SQL, not a post-fetch comparison.
- Tier is read from the DB (`identity.users.tier`), never from the JWT claim alone; the claim is a UI hint.
- Business status is re-checked inside the transaction (`FOR SHARE`).

### 4.3 Required authZ tests (must exist before G4)

| Test | Expected |
|---|---|
| Free user calls `createBusinessPost` | `FORBIDDEN` |
| Business owner posts for another business | `FORBIDDEN` |
| Suspended business posts | `BUSINESS_INACTIVE` |
| Suspended user calls any mutation | `FORBIDDEN` |
| User reads another user's chat | `FORBIDDEN` / not found |
| User sends message to blocked user | `BLOCKED` |
| Dating-disabled user likes | `AGE_REQUIRED`/`FORBIDDEN` |
| Finance calls `suspendUser` | `FORBIDDEN` |
| Ops calls `adjustPoints` | `FORBIDDEN` |
| Admin reads audit | allowed + audited |

---

## 5. Data classification and PII minimization

| Class | Data | Storage | Access | Retention |
|---|---|---|---|---|
| **Secret** | passwords (hash), refresh hashes, TOTP secrets, device key hashes, JWT private key | DB/app secret store | auth service only | account life |
| **Sensitive personal** | custom ID, display name, bio, avatar, township, dating profile | app DB | user + staff with reason | account life |
| **Content** | posts, comments, messages, media | app DB + R2 | participants/public per product | until delete/retention |
| **Financial** | orders, ledger entries, receipts | DB | finance/owner | 5 years |
| **Operational** | IP hash, UA hash, request IDs, logs | DB/logs | on-call | 30–90 days |
| **Analytics** | pseudonymous events, counts | DB/warehouse | owner | 25 months |

**Do not store:** email/phone plaintext, contacts, address book, GPS, advertising IDs, raw IPs, message content in logs, payment card data.

Email handling: OAuth may return an email; store `HMAC-SHA256(email, pepper)` only for support/dedupe. Do not display it.

IP handling: store `HMAC-SHA256(ip, pepper)` with a 30-day retention for abuse investigation. Never put the raw IP in logs or analytics.

---

## 6. Encryption and key management

| Layer | Control |
|---|---|
| In transit (public) | TLS 1.2+ (1.3 preferred), HSTS 1 year, no cleartext in the Android manifest |
| In transit (internal) | Loopback + internal token; mTLS upgrade for multi-host |
| At rest (DB) | Volume encryption at the provider; backups encrypted with pgBackRest AES-256 |
| At rest (objects) | R2 server-side encryption; originals private |
| Secrets at rest | Env files mode `600`; app-level sealed secrets for TOTP; no secrets in DB plaintext |
| JWT keys | Ed25519 private key file `600`; public JWKS; rotate every 6 months or on suspicion |
| Peppers | `NEXUS_PEPPER` in env; rotating requires rehashing on next login (device keys re-bind) |

### 6.1 Secret inventory (names only)

| Secret | Used by | Rotation |
|---|---|---|
| `NEXUS_DB_DSN` (password) | services | 90 days (coordinated) |
| `NEXUS_REDIS_PASSWORD` | services | 90 days |
| `NEXUS_JWT_PRIVATE_KEY` | BFF | 6 months |
| `NEXUS_PEPPER` | services | 12 months (migration plan) |
| `NEXUS_INTERNAL_TOKEN` | services | 30 days |
| `NEXUS_S3_ACCESS_KEY/SECRET` | services | 90 days |
| `NEXUS_FCM_SERVICE_ACCOUNT` | social/worker | on staff change |
| `NEXUS_SECRET_KEY` (AES for TOTP) | admin API | 12 months |
| `PGBACKREST_CIPHER_PASS` | backup | 12 months |
| `CLOUDFLARE_API_TOKEN` | CI/DNS automation | 90 days |

Rotation procedure (no secrets printed):

```bash
# 1. Generate the new value into the secret manager (never stdout).
# 2. Write it to the target env file atomically.
sudo install -m 600 -o nexus -g nexus /dev/null /etc/nexus/api.env.new
sudo vi /etc/nexus/api.env.new          # paste from secret manager
sudo mv /etc/nexus/api.env.new /etc/nexus/api.env
sudo systemctl restart nexus-bff nexus-social nexus-dating
# 3. Verify health, then revoke the old value.
```

---

## 7. Location privacy (township-only)

### 7.1 Hard rules

1. No `latitude`, `longitude`, `geography`, `geometry`, or PostGIS point columns on user/content/business tables.
2. No GPS permission in the app; no IP geolocation lookup.
3. Township is a controlled value from `ops.townships`, not free text.
4. Display distances are business-declared reach, not measured user distance.
5. Analytics aggregate at township or coarser only when the cohort is ≥ 20; otherwise roll up to region.

### 7.2 Re-identification controls

- Nearby feed returns posts in the viewer's township only; it does not accept a radius parameter.
- Public payloads never include a device model plus township plus exact time.
- Business "reach" is a configured marketing radius, not a measurement of any user.
- Staff views show township but not session IPs (only hashes).
- Data exports for analytics drop township when the group size is below 20.

### 7.3 Verification queries (CI / audit)

```sql
-- Must return zero rows: any geometry/coordinate column in app schemas.
SELECT table_schema, table_name, column_name, data_type
FROM information_schema.columns
WHERE table_schema IN ('identity','social','dating','market','ledger','ops')
  AND (column_name ~* '(lat|lon|lng|geo|coord|location_point)'
       OR data_type IN ('geometry','geography'));

-- Must return zero rows: free-text townships outside the reference table.
SELECT DISTINCT township FROM identity.users
WHERE township IS NOT NULL
  AND township NOT IN (SELECT name FROM ops.townships);
```

---

## 8. Media security

1. Presigned PUT only, 10-minute expiry, content-type and size pinned.
2. Completion re-checks the object with `HEAD`; mismatches are rejected and the object deleted.
3. Worker downloads, hashes, checks the vendor hash list, classifies, and **re-encodes** (drops EXIF/GPS).
4. Only the derivative is served (CDN); originals stay private.
5. Quarantined media is inaccessible via the API and CDN (derivative never created).
6. Image bombs: decode with dimension limits (max 12,000 px per side) and a memory cap.
7. SVG uploads are rejected (XSS vector).
8. Filenames are never used as keys; keys are server-generated UUIDs.

---

## 9. Trust & Safety: moderation and CSAM

### 9.1 Report taxonomy

`spam`, `harassment`, `hate`, `nudity`, `violence`, `scam`, `minor`, `self_harm`, `other`.

Priority:

- P1: `minor`, credible threats, CSAM, self-harm with intent.
- P2: harassment, hate, scam, non-consensual nudity.
- P3: spam, other.

### 9.2 Automated first pass

- Hash matching against a CSAM vendor list (PhotoDNA-compatible provider or Cloudflare CSAM Scanning Tool).
- Image classifier for nudity/violence (threshold tuned for low false negatives on nudity; human review for all hits).
- Text classifier for scams/hate as a triage signal, not an auto-ban.
- Any hash match: quarantine immediately, create P1 report, page on-call, legal hold.

### 9.3 CSAM escalation (must be rehearsed)

1. **Do not download, forward, or screenshot** the material outside the controlled review tool.
2. Quarantine the object; preserve the object key, hash, upload time, and account metadata in the legal-hold record.
3. Notify the owner/T&S lead immediately (P1 page).
4. Follow the applicable legal reporting channel for Myanmar; if unclear, consult counsel before any external transfer.
5. Suspend the account and device; preserve audit; do not delete evidence until the legal hold is released.
6. Record the decision and timeline in `evidence/incident-<date>.md` with no content copies.

### 9.4 Minor on Dating

- Any `minor` report on a dating profile → immediate hide + P1.
- If credible: suspend account, block device, preserve evidence.
- Repeat or severe cases: permanent ban and legal-hold review.
- Phase 2: liveness/age estimation vendor; until then, the self-declaration is backed by visible enforcement, not trusted silently.

### 9.5 Moderator wellbeing

- Blur by default; click-to-reveal with a reason.
- Rotation limits for graphic queues (max 2 h/day per reviewer).
- No personal devices; dashboard access only via Access + MFA.

---

## 10. Account deletion, export, and retention

### 10.1 Deletion

- In-app: Settings → Account → Delete account.
- Web: `https://nexus.mm/delete-account` (store requirement) with the same flow.
- 30-day grace; cancel anytime before completion.
- Completion anonymizes the user, deletes OAuth identities, devices, sessions, dating data, likes/comments; posts/messages become `[deleted]`.
- Financial records retained 5 years with a pseudonymous ID.
- Legal holds block completion and are visible to the owner.

### 10.2 Export

- Owner/admin can trigger a user data export; the user can request it via support.
- Export includes profile, posts, comments, messages (as participant), media links, orders.
- Delivered as a time-limited signed URL; the export is audited; the file is deleted after 7 days.

### 10.3 Retention summary

See Part 03 §13. Security-relevant points: IP hashes 30 days, logs 30 days (90 for security events), audit 24 months, reports 12 months, financial 5 years.

---

## 11. Application security controls

### 11.1 Input validation

- All inputs validated at the API boundary with explicit limits (lengths, enums, UUID format, timestamp bounds).
- No dynamic SQL; no `fmt.Sprintf` into queries.
- HTML is never rendered from user content in the app (Flutter text only); the dashboard escapes by default and forbids `dangerouslySetInnerHTML`.
- File type determined by content sniffing in the worker, not the client `Content-Type` alone.

### 11.2 Security headers (API)

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "no-referrer" always;
add_header Permissions-Policy "geolocation=(), camera=(), microphone=()" always;
```

Mobile clients do not need CORS. The dashboard has its own strict CSP (Part 07 §11).

### 11.3 SSRF and outbound

- The API makes outbound calls only to an allowlist: Google, Apple, FCM, R2, vendor moderation.
- No user-supplied URL is fetched by the server.
- Media URLs returned to clients are CDN URLs, never arbitrary.

### 11.4 Deserialization and parsing

- JSON decode with `DisallowUnknownFields` for internal APIs.
- GraphQL depth/complexity limits; aliases capped.
- Protobuf/gRPC not used at launch.

### 11.5 Dependency and supply chain

```bash
go run golang.org/x/vuln/cmd/govulncheck@latest ./...
go list -m -json all | go run github.com/google/osv-scanner/cmd/osv-scanner@latest --stdin
cd apps/dashboard && npm audit --omit=dev
```

- Pin GitHub Actions by commit SHA.
- Dependabot weekly; security updates within 7 days.
- Container images: digest-pinned, SBOM attached, signed with cosign in CI.
- No post-install scripts from untrusted packages; review new dependencies.

---

## 12. OWASP ASVS 4.0 mapping (Level 2 target)

| Chapter | Requirement | Implementation |
|---|---|---|
| V1 Architecture | Threat model, secure defaults | this part; deny-by-default |
| V2 Authentication | Password/OAuth, MFA for admin, anti-brute-force | OAuth + TOTP + lockout |
| V3 Session | Timeout, rotation, revocation | 15 min access, refresh rotation, denylist |
| V4 Access control | Deny by default, server-side checks | resolver + RLS + tests |
| V5 Validation | Input limits, safe parsing | §11.1 |
| V6 Cryptography | Approved algorithms, key management | Ed25519, AES-GCM, Argon2id |
| V7 Error/logging | No sensitive data, audit | §13 |
| V8 Data protection | Classification, minimization, retention | §5, §10 |
| V9 Communication | TLS, HSTS | §6 |
| V10 Malicious code | Integrity, dependency scanning | §11.5 |
| V11 Business logic | Anti-automation, limits, ledger | rate limits, idempotency |
| V12 Files | Upload validation, storage isolation | §8 |
| V13 API | GraphQL limits, authZ per field | Part 05 |
| V14 Config | Hardened defaults, no debug in prod | §14 |

---

## 13. Logging and detection

### 13.1 What to log

| Event | Fields | Alert |
|---|---|---|
| Auth success/failure | provider, result, ip_hash, ua_hash | 20 failures/5 min |
| Refresh reuse | user hash, family, ip_hash | any |
| Permission denied | actor, action, target type | spike > 50/min |
| Staff login | staff id, result, ip_hash | failure, new country |
| Money mutation | entry id, actor, amount | any adjustment > 10k |
| Moderation action | actor, action, target | P1 |
| Config change | key, before/after | any |
| Export/deletion | actor, target | any |
| Rate limit trips | key type | sustained |

Never log: tokens, passwords, message bodies, post bodies, emails, raw IPs, device keys.

### 13.2 Alerts (security)

| Alert | Condition | Severity |
|---|---|---|
| Refresh token reuse | any event | P1 |
| Staff login anomalies | 3 failures or new ASN | P1 |
| Mass deletion/export | > 100 records in 5 min | P1 |
| Ledger adjustment | any > 10k points | P1 |
| Auth failure spike | > 100/min global | P2 |
| WAF block spike | > 500/min | P2 |
| New admin IP | not in allowlist | P2 |
| Dependency CVE critical | scanner | P2 (7-day SLA) |

---

## 14. Production hardening checklist

- [ ] Debug endpoints disabled (`/debug/pprof` not registered in prod).
- [ ] GraphQL introspection off; playground off.
- [ ] `NEXUS_ENV=production` forces JSON logs, no verbose SQL.
- [ ] DB roles: runtime is not owner; RLS forced.
- [ ] Redis requires a password; not exposed publicly.
- [ ] Postgres listens on localhost or a private interface only.
- [ ] SSH: key-only, root login disabled (or restricted), fail2ban, non-default port optional.
- [ ] UFW: only 22/80/443 (and 443 via Cloudflare).
- [ ] Nginx hides version tokens; `server_tokens off`.
- [ ] Backups encrypted and restore-tested.
- [ ] Error pages do not reveal stack traces.
- [ ] File permissions: env `600`, binaries `755`, uploads not executable.
- [ ] Time sync (chrony) enabled; TLS certificate expiry monitored.

---

## 15. Incident response

### 15.1 Severity

| Sev | Definition | Response |
|---|---|---|
| P0 | Data breach, CSAM, full outage, money loss | Immediate page, owner leads, all hands |
| P1 | Account takeover wave, ledger mismatch, auth down | 15 min response |
| P2 | Abuse spike, single-account compromise, degraded feature | 1 h |
| P3 | Low-risk bug, policy question | Next business day |

### 15.2 Roles (single owner at launch)

- Incident commander: owner.
- Comms: owner.
- Scribe: on-call engineer (evidence file).
- External: counsel, pentest vendor, cloud provider support.

### 15.3 Steps

1. **Detect & declare** in the incident channel; start `evidence/incident-YYYYMMDD.md`.
2. **Contain:** revoke sessions/keys, disable the affected feature flag, block the attacker's device, isolate the host if needed.
3. **Preserve:** snapshot logs and DB state before changes; do not delete evidence.
4. **Eradicate:** patch the root cause; rotate exposed secrets.
5. **Recover:** restore from a verified backup if data integrity is affected; verify ledger and auth.
6. **Notify:** affected users if personal data was exposed; store/regulator per applicable law; document decisions.
7. **Review:** blameless postmortem within 5 business days; action items with owners and dates.

### 15.4 Playbooks

- **Suspected DB breach:** rotate DB credentials, revoke all sessions, force re-login, audit export, review access logs, notify per counsel.
- **Leaked signing key:** rotate upload key via Play Console (app signing key stays with Google), publish an update, revoke old artifacts.
- **Ledger mismatch:** freeze business posting and top-ups, run reconciliation, identify entries, correct with compensating entries after approval, publish a status note.
- **CSAM:** §9.3.
- **DDoS:** enable Cloudflare "Under Attack", tighten rate limits, scale BFF, communicate status.

---

## 16. Penetration test gate (S4)

Scope:

- Public API (auth, GraphQL, media), mobile app (Android), dashboard, infrastructure (external + limited internal).
- Multi-tenant/authZ bypass, IDOR, GraphQL abuse, upload, rate limits, session handling, business logic (points), privacy (location inference).

Rules of engagement:

- Staging environment with production-shaped synthetic data; no real user data.
- Test accounts provisioned per role; no destructive tests without approval.
- Window agreed in writing; emergency contact provided.
- Findings: CVSS + reproduction; critical/high fixed and retested before launch.

Exit criteria:

- Zero open critical/high.
- Medium findings have an owner and a date; accepted risks documented and signed by the owner.
- Retest report attached to `evidence/pentest-<date>.md`.

---

## 17. Privacy policy and store compliance

The published policy must cover, in plain Myanmar and English:

1. What we collect (OAuth subject, display name, township, content, device binding, usage events).
2. What we do **not** collect (GPS, contacts, precise location).
3. Why (provide the service, safety, payments, abuse prevention).
4. Sharing (hosting, CDN, push, moderation vendor; no sale of personal data).
5. Retention and deletion (30-day deletion, financial records 5 years).
6. Security measures (encryption, access control).
7. Children (app 13+, Dating 18+).
8. Contact and complaint path.
9. Changes and effective date.

Store forms must match the policy and the actual manifest:

- Play Data Safety: location = "No"; personal info = name, user IDs; photos = collected; messages = collected; data encrypted in transit; deletion available.
- Content rating: social networking, user-generated content, dating (18+ feature gated).
- Apple App Privacy labels mirror the same.

**Mismatch between the form and the binary is the most common rejection cause.** Verify permissions with `aapt dump permissions` before submitting.

---

## 18. Security acceptance checklist (release gate)

- [ ] AuthZ matrix tests green for all roles.
- [ ] No coordinate columns (query returns zero rows).
- [ ] Secrets scan clean (`gitleaks`/GitHub secret scanning).
- [ ] Dependency scan: no critical/high unpatched.
- [ ] RLS enabled and forced on sensitive tables.
- [ ] Ledger reconciliation zero mismatches for 7 consecutive days.
- [ ] Rate limits verified with a load test.
- [ ] Upload pipeline rejects SVG/oversize/EXIF-retained images.
- [ ] Admin MFA enforced; Cloudflare Access verified.
- [ ] Audit rows exist for every staff mutation in the test run.
- [ ] Backup restore drill passed within the last 30 days.
- [ ] Pentest critical/high closed (S4).
- [ ] Privacy policy live and linked in-app and in stores.
- [ ] Incident contact and escalation doc printed/shared with the on-call.

---

**Next:** [09-INFRASTRUCTURE-CICD.md](09-INFRASTRUCTURE-CICD.md)
