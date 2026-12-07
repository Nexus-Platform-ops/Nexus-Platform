# Part 15 — Launch, First 30 Days & Steady-State Operations

Version: 1.0 · Date: 2026-12-05
Depends on: Parts 09–14. Final part of the guide.
Owner: product owner (decision authority) + engineering lead (execution) + T&S lead (safety).

This part is the countdown and the first month: what happens from T−21 to T+30, who decides, what is checked each hour on launch day, what support says to users, what the numbers must look like, what it costs, and when to scale. It ends with the handoff from "launch project" to "operating product".

> **Launch rule:** launch is a sequence of reversible steps, not one big switch. Every step has an observation window and a halt condition. Nothing advances on optimism; it advances on metrics and a named approver.

---

## 1. Launch shape

| Phase | When | Audience | Purpose | Exit condition |
|---|---|---|---|---|
| **P0 Internal** | T−21 → T−14 | Team + 5–10 friendly users | End-to-end reality check on real devices/networks | No S1/S2 for 3 days |
| **P1 Closed beta** | T−14 → T−7 | 50–150 users in **one township** | Real usage density in one area; support and moderation rehearsal | Crash-free ≥99.5%, P1 report SLA met, no payment/ledger drift |
| **P2 Release candidate** | T−7 → T−1 | Beta + store review | Freeze, store approval, final go/no-go | Build approved; G8 signed |
| **P3 Staged launch** | T0 → T+7 | 5% → 25% → 50% → 100% of store users | Controlled exposure; halt on regression | 7 days at 100% within SLO |
| **P4 Stabilize** | T+7 → T+30 | All users | Fix top issues, tune, measure | 30-day report accepted |

One-township beta is deliberate: Nearby and business reach only make sense with density, moderation is tractable, and support can be personal. Expanding township availability is a product decision after P4, not a launch-day default.

**Township rollout control.** `ops.remote_config` key `launch.townships` lists enabled township IDs; the app only offers those in onboarding/settings. Expanding is a config change reviewed by the product owner, announced in the ops channel, and monitored for 48h (feed density, report rate, support volume). Do not enable the whole country on day one.

---

## 2. Countdown: T−21 to T0

Each row has one owner and a verification. "Done" means evidence exists, not a verbal confirmation.

### T−21 to T−14 — Accounts, compliance, infrastructure

| # | Task | Owner | Verification |
|---|---|---|---|
| 1 | Play organization verification submitted (or personal account + 12-tester plan confirmed) | Owner | Console shows verified |
| 2 | Apple agreements/tax/banking complete | Owner | App Store Connect green |
| 3 | Payments option decided and recorded (§Part 14 §0) | Owner + Eng | Decision register entry |
| 4 | Privacy policy + deletion page live | Product | URLs return 200 without login |
| 5 | Production infrastructure provisioned (Part 09), backups + restore drill passed | Eng | RB-10 drill record |
| 6 | Monitoring, alerts routed to a real phone, status page live | Eng | Test page fires |
| 7 | Support channels created (in-app, email, Viber/Telegram), macros loaded | Product | Macro list §5 |
| 8 | On-call rotation staffed for T−7 → T+30 | Eng | Schedule published |
| 9 | Moderation staffing confirmed for P1 SLA (30 min) | T&S | Rota + runbook drill (RB-16) |
| 10 | Closed-beta tester list (15 for 12 slots) | Product | Sheet with opt-in tracker |

### T−14 to T−7 — Closed beta

| # | Task | Owner | Verification |
|---|---|---|---|
| 11 | Deploy production, beta cohort allowlisted | Eng | Smoke + cohort can sign in |
| 12 | Daily beta triage (crashes, reports, support) | Eng + Product | Triage notes per day |
| 13 | Device/network matrix spot-check in the field (2G/3G, low-end) | QA | Field notes |
| 14 | Ledger + reconciliation day-1 clean | Eng | Four checks empty |
| 15 | Moderation drill with a synthetic P1 report | T&S | Quarantine ≤ 30 min, audit present |
| 16 | Support response-time measurement begins | Product | Median < 4h business hours |
| 17 | Fix S1/S2 from beta; regression tests added | Eng | CI green |

### T−7 to T−1 — Release candidate and freeze

| # | Task | Owner | Verification |
|---|---|---|---|
| 18 | Code freeze for launch build; only S1/S2 | Eng | Branch protected |
| 19 | Upload to internal track; full E2E journeys on the exact build | QA | 8 journeys pass |
| 20 | Store listing assets final; screenshots from this build | Product | Console preview |
| 21 | Data safety / App Privacy answers reviewed by second person | Product + Eng | Signed checklist |
| 22 | Review account + review voucher tested from a clean device | QA | Login + business flow works |
| 23 | Submit to Play closed testing (if 12-tester rule applies, clock already running) and App Store review | Owner | Submission IDs |
| 24 | Go/no-go meeting (§3) | Owner | Signed decision |
| 25 | Launch-day rota and comms drafted | Eng + Product | War-room plan |

**Do not** submit a build that differs from the one tested; any change restarts steps 19–23 for the new build.

---

## 3. Go / no-go

A 30-minute meeting at T−1. The owner decides; the engineering lead has an effective veto on readiness (they must operate it). Go requires **all** of:

- [ ] G0–G8 closed with evidence (Part 13), including pentest remediation and load test.
- [ ] Store build approved, or submission in review with a healthy expectation and no policy risk open.
- [ ] Payments option implemented and matching the build.
- [ ] Backups verified by restore within 7 days; DR drill passed.
- [ ] Alerts reach a phone; on-call staffed for 30 days.
- [ ] Status page, support macros, and moderation rota live.
- [ ] Rollback rehearsed: server slot flip + store rollout halt + previous build installable.
- [ ] No open S1/S2; known issues accepted in writing.
- [ ] Launch comms approved (Myanmar reviewed).

**No-go triggers:** any unchecked box; an unresolved store policy risk; a P1 moderation gap; a restore drill failure; no on-call coverage for the first 72h.

If no-go, set a new date within 7 days, assign the blocking items, and re-run the meeting. Do not launch "and fix later" on safety, payments, or backups.

---

## 4. Launch runbook

### 4.1 T−24h

```bash
# Final health snapshot (record in the launch file)
cat /opt/nexus/current
curl -fsS https://api.nexus.mm/healthz
sudo -u postgres pgbackrest --stanza=nexus info | tail -5
$PG -c "select count(*) from ops.outbox where published_at is null;"
# Confirm the release candidate version is the one staged in the store
curl -fsS https://api.nexus.mm/version
```

- Confirm store build number = tested build number.
- Confirm the review/beta cohort can sign in.
- Confirm the on-call phone receives a test page.
- Freeze non-launch changes; the deploy pipeline is for the launch build only.

### 4.2 T0 — rollout steps

| Time | Action | Observation | Halt if |
|---|---|---|---|
| T0 | Play 5% / iOS phased start | 60 min: crash-free, 5xx, latency, signups, support | crash-free <99.5%, 5xx >2%, S1 |
| T0+2h | First support sweep; moderation queue check | P1 backlog 0, median first response | Any P1 > 30 min |
| T0+6h | Promote to 25% if clean | 4h window same metrics | Same |
| T0+24h | Promote to 50% | 12h window | Same |
| T0+48h | Promote to 100% | 24h window | Same |
| T+7d | Declare launched; move to stabilize | 7 days within SLO | — |

Promotion is owner-run in the consoles; the engineering lead confirms the metrics in the war-room channel before each promotion. A halt is not a failure; it is the plan working.

### 4.3 War room (T0 → T+72h)

| Role | Person | Responsibility |
|---|---|---|
| Incident commander | Eng lead | Owns decisions during incidents; runs the 2-hourly check |
| Metrics watch | On-call | Reads dashboards every 30 min, posts a one-line status |
| Support | Product/support | Answers users, tags issues, escalates patterns |
| Moderation | T&S | Watches reports, handles P1, escalates |
| Comms | Product owner | Status page, social channel, store review replies |

Check every 30 minutes for the first 6 hours, then every 2 hours: availability, p95 latency, crash-free sessions, signup→activation, outbox lag, P1 queue, support backlog, new error codes.

A one-line status format keeps the channel readable:

```text
14:30Z | 5xx 0.1% | p95 280ms | crash-free 99.7% | signups 41 | P1 0 | support 6 open | stable
```

### 4.4 First-hour specific checks

1. Real sign-in from a clean device on cellular (not office Wi-Fi).
2. Onboarding with a taken ID, then an available one.
3. Post a photo; see it in For You on a second account.
4. Send a chat message; receive it; toggle airplane mode and back.
5. Business: redeem a real voucher, post at 0.8 km, confirm Nearby-only, check the ledger.
6. Report a post; confirm quarantine and audit.
7. Theme switch + reload; township change persists.
8. Kill the app mid-upload; relaunch; no duplicate post.

---

## 5. Support operations

### 5.1 Channels and SLAs

| Channel | Use | First response | Resolution target |
|---|---|---|---|
| In-app "Help" (mailto/deep link) | All users | 4 business hours | 2 business days |
| support@nexus.mm | Account, payments, deletion | 4 business hours | 2 business days |
| Viber/Telegram (business owners) | Sales, points, verification | 2 business hours | 1 business day |
| Status page | Incidents | Immediate | — |
| Store review replies | Public issues | 24h | — |

Business hours: 09:00–18:00 Asia/Yangon, Mon–Sat at launch. Safety reports are 24/7 through the in-app path and are not subject to business hours.

### 5.2 Macros (Myanmar + English)

**Login / no guest mode**

> ဤအက်ပ်တွင် Google သို့မဟုတ် Apple ဖြင့်သာ ဝင်ရောက်နိုင်ပါသည်။ ဖုန်းတစ်လုံးလျှင် အကောင့်တစ်ခုသာ ဖွင့်နိုင်ပါသည်။ / Sign-in is Google or Apple only; one phone supports one account.

**Custom ID taken**

> ထို ID ကို အသုံးပြုပြီး ဖြစ်ပါသည်။ အခြား ID တစ်ခု ရွေးပါ။ / That ID is taken. Please choose another.

**Device blocked**

> ဤဖုန်းတွင် အခြားအကောင့် ချိတ်ဆက်ထားပါသည်။ သင့်အကောင့်ဖြစ်ပါက "လက်ရှိ အကောင့်ကို အသုံးပြုရန်" ကို နှိပ်ပါ။ မဟုတ်ပါက ပံ့ပိုးကူညီရေးထံ ဆက်သွယ်ပါ။ / This phone is linked to another account. If it is yours, tap "Use existing account"; otherwise contact support.

**Points not credited**

> သင့် voucher ကုဒ်နှင့် ငွေပေးချေမှု အချိန်ကို ပေးပို့ပါ။ ၁ ရက်အတွင်း စစ်ဆေးပေးပါမည်။ / Send your voucher code and payment time; we will check within one business day. (Never ask for a password.)

**Photo upload failed**

> အင်တာနက် ချိတ်ဆက်မှု ကို စစ်ဆေးပြီး ထပ်မံ ကြိုးစားပါ။ မရပါက ဓာတ်ပုံအရွယ်အစားကို လျှော့ပါ။ / Check your connection and retry; if it persists, try a smaller photo.

**Report received**

> တိုင်ကြားမှုကို လက်ခံရရှိပါသည်။ လုံခြုံရေးအဖွဲ့က ၃၀ မိနစ်အတွင်း စစ်ဆေးပါမည်။ / Your report is received; our safety team reviews within 30 minutes.

**Account deletion**

> ဆက်တင် → အကောင့် → အကောင့်ဖျက်ရန် မှ ဖျက်နိုင်ပါသည်။ ဝက်ဘ်မှလည်း https://nexus.mm/account/delete တွင် တင်နိုင်ပါသည်။ / Delete in Settings → Account → Delete, or request at the URL.

**Points/boost policy**

> Boost သည် သင့် township အတွင်း Nearby တွင် ၃ ရက် ပေါ်ထွက်ပါသည်။ ပို့စ် ဖယ်ရှားခံရပါက Points ပြန်အမ်းပါသည်။ / A boost pins your post in Nearby within your township for 3 days; if the post is removed by us, points are refunded.

### 5.3 Ticket handling rules

- Never ask for a password, OTP, or full voucher code in chat. For vouchers, ask for the last 4 characters and the payment time; look up by hash server-side via the dashboard.
- Tag every ticket with an issue code (login, onboarding, device, upload, chat, points, verification, safety, deletion, other) so patterns surface in the daily standup.
- A ticket pattern (≥5 in a day) becomes an incident candidate or a backlog item, not just individual replies.
- Safety-related tickets bypass normal queuing and go to T&S immediately; do not discuss details in public channels.

---

## 6. First 30 days: metrics and review cadence

### 6.1 Targets (directional, not promises)

| Metric | T+7 target | T+30 target | Source |
|---|---|---|---|
| Crash-free sessions | ≥ 99.5% | ≥ 99.7% | Crash SDK |
| API availability | ≥ 99.5% | ≥ 99.5% | Prometheus |
| p95 GraphQL latency | < 400 ms | < 350 ms | Prometheus |
| Signup → onboarding completion | ≥ 80% | ≥ 85% | Analytics |
| 24h activation (post or like) | ≥ 35% | ≥ 45% | Analytics |
| D7 retention (beta cohort) | ≥ 25% | ≥ 30% | Analytics |
| P1 time-to-action | ≤ 30 min | ≤ 30 min | `ops.reports` |
| Reports per 1k DAU | baseline | flat or down | Analytics |
| Paying businesses (if beta includes businesses) | ≥ 10 | ≥ 25 | Ledger |
| Ledger reconciliation exceptions | 0 | 0 | RB-11 queries |
| Support median first response | < 4h | < 4h | Helpdesk |

Targets for retention are calibrated on the beta cohort, which is friendly and dense; treat them as an upper bound for the broader launch and re-baseline at T+30.

### 6.2 Cadence

- **Daily (T0 → T+14):** 15-minute standup on the eight launch metrics, open S1/S2, P1 queue, support themes. Decisions recorded in the launch log.
- **Weekly (T+15 → T+30):** product/business review: retention, business funnel, points consumed, cost, top issues, next week's fixes.
- **T+30:** written launch report (§9) and a decision on expansion (townships, dating flag, PSP).

### 6.3 Decision rules

| Signal | Action |
|---|---|
| Crash-free < 99.5% for 24h | Halt rollout, fix, hotfix, resume at previous % |
| Activation < 25% after 2 weeks | Stop feature work; run onboarding research; likely a UX or trust problem |
| D7 < 15% | Investigate content density and notification value before spending on acquisition |
| P1 SLA missed twice in a week | Add moderation capacity before any growth push |
| Support volume > 50/day per agent | Fix the top 3 causes before scaling |
| Points liability rising, consumption flat | Review reach value/pricing with businesses; do not discount blindly |
| Reports per 1k DAU doubling week over week | Treat as a safety incident (RB-17) |

---

## 7. Operating cost model

Illustrative monthly USD, self-hosted (Part 09). Convert to MMK at the rate on the day; do not hardcode an exchange rate in plans.

| Item | Launch (~5k MAU) | 10k MAU | 100k MAU |
|---|---|---|---|
| App server (VPS) | $48 | $96 | $400–800 (2–4 nodes + LB) |
| PostgreSQL (managed or VPS + replica) | $48 | $96 + replica $48 | $600–1,200 |
| Redis | $12 | $24 | $80–150 |
| Object storage R2 (media) | $2–5 | $10–20 | $100–200 (egress $0) |
| Cloudflare (Pro/Free) | $0–20 | $20 | $200+ (Business if needed) |
| Monitoring host / SaaS | $0 (self-hosted) | $24 | $100–300 |
| Backups (R2) | $5 | $10 | $60 |
| Domain, email, misc | $15 | $15 | $50 |
| **Infra subtotal** | **~$130–190** | **~$330–400** | **~$1,600–3,000** |
| Store fees | $25 once + $99/yr | — | — |
| Support/moderation labor | not included | not included | dominant cost at scale |

Revenue comparison (business side only): if 1% of MAU are paying businesses at ~15,000 MMK/month, then 10k MAU ≈ 100 businesses ≈ 1.5M MMK/month. At an indicative 4,500 MMK/USD that is ~$330 — roughly break-even on infrastructure before labor. At 100k MAU with 1,000 businesses ≈ 15M MMK ≈ ~$3.3k, ahead of infra but still sensitive to support costs. **The business must be modeled with real conversion data from P4, not these assumptions.** The point of the table is that infrastructure is not the constraint; conversion and support are.

Cost controls: R2 lifecycle rules (delete orphaned media after 24h), media size caps, 90-day analytics retention with Parquet cold storage, log retention 14 days hot, right-size before scaling horizontally, and review the bill monthly against Part 10 §7.3.

---

## 8. Scaling triggers

Act on a trigger, not on a feeling. Each action is reversible and staged.

| Trigger (sustained 1 week unless noted) | Action | Owner |
|---|---|---|
| CPU > 60% at p95 load | Vertical resize first (one step), then second node + LB | Eng |
| p95 latency > 300 ms with CPU < 50% | Query/index work; check N+1 and feed query plan | Eng |
| DB connections > 70% of max | Pool tuning; then read replica for feed reads | Eng |
| Read QPS > 500 or analytics impacting OLTP | Add streaming replica; route reads; move analytics to rollups only | Eng |
| Redis memory > 70% | Increase memory or split cache vs rate-limit instances | Eng |
| Media storage growth > 50 GB/month | Lifecycle rules, image variant limits, review retention | Eng |
| `posts` > 10M rows or feed query > 100 ms | Partition by month; archive cold posts | Eng |
| Outbox lag > 30 s at normal volume | Scale worker; optimize batch; check downstream | Eng |
| Support tickets > 50/day/agent | Fix top causes; add staff before growth spend | Product |
| Any SLO burn > 50% of monthly budget | Freeze features on that service; reliability sprint | Eng |
| 5xx spike > 1% for 10 min | Incident (RB-01); pause rollout | On-call |

Horizontal scaling requires the app to be stateless (it is: sessions in DB/Redis, media in R2, no local disk state) and Nginx upstream updated to list nodes. Do this in staging first (Part 09 blue/green already exercises two slots).

---

## 9. T+30 launch report

`docs/launch/launch-report-YYYY-MM.md`:

```markdown
# Launch report — <month>

## Outcome
- Launched <date>; reached 100% on <date>; 30-day window ended <date>.
- Availability <x>% | p95 <x>ms | crash-free <x>%
- Users: <n> signups, <n> WAU, <n> WAP; activation <x>%, D7 <x>%
- Business: <n> verified, <n> paying, <n> PTS consumed, revenue <MMK>

## Incidents
| ID | Sev | Duration | Impact | Root cause | Action items (status) |

## Top support themes
1. … (<n> tickets) — fix/owner

## Safety
- Reports <n>, P1 <n>, median time-to-action <x> min, suspensions <n>.

## Cost
- Infra actual <USD> vs model; per-MAU <USD>; R2 growth <GB>.

## Decisions
- Expand townships? Dating flag? PSP? (yes/no + rationale)

## Next 30 days
- Top 5 priorities with owners.
```

Accepted by the owner in writing; it is the evidence that P4 is complete and the product moves to steady state.

---

## 10. Steady-state operations calendar

| Rhythm | Tasks | Reference |
|---|---|---|
| Daily | Health snapshot, outbox/jobs, backup freshness, P1 queue, support themes | Part 10 §7.1 |
| Weekly | `pgbackrest verify`, alert review, beta/launch metrics, top support causes, on-call handover | Part 10 §7.2 |
| Monthly | Restore drill, index/bloat review, slow queries, cost review, dependency/CVE review, financial close, access review | Part 10 §7.3, Part 11 §9 |
| Quarterly | DR exercise, load test at 2× peak, full access review, game day, runbook refresh, privacy/analytics audit | Part 10 §7.4, §13 |
| Per release | Gate evidence, staged rollout, post-release metrics check | Part 13, Part 14 |

**Change freeze windows:** major Myanmar holidays, the first 72h after any launch promotion, and during an open SEV1/2.

---

## 11. Post-launch roadmap and handoff

### 11.1 First 90 days after launch (suggested order)

1. **Stabilize (T+0 → T+30):** reliability, top support causes, onboarding conversion, moderation SLA. No new features beyond fixes.
2. **Density (T+30 → T+60):** expand to 2–3 adjacent townships with beta playbooks; measure feed density and retention per township; fix cold-start empty states.
3. **Monetization depth (T+45 → T+75):** PSP/store billing (Part 14 option A), boost performance measurement, verification volume, bundle experiment (Part 12).
4. **Dating decision (T+60):** enable the flag only if moderation staffing and P1 SLA are proven for 30 days; otherwise keep off and publish no dating claims.
5. **Growth loops (T+60 → T+90):** referral measurement, group/event density, invite conversion experiment.
6. **Phase 2 safety:** evaluate liveness/age estimation for Dating (Part 08 B5 Phase 2) only with evidence of need.

### 11.2 Handoff package

The operating team needs, and this guide provides:

- Architecture and ADRs (Parts 01, 03, 04, 05).
- Runbooks and alert catalog (Part 10).
- Money procedures and close (Part 11).
- Metrics definitions and dashboards (Part 12).
- Gate evidence and test suites (Part 13).
- Store procedures (Part 14).
- This launch and steady-state plan.

What must be created during the build (not by this guide) and kept current: `docs/ops/handover.md`, the on-call schedule, the password manager entries (owner-run), `docs/launch/reviews.md`, `docs/finance/<month>-close.md`, and `docs/analytics/events.md`.

### 11.3 Decision log discipline

Every product or technical decision that changes scope, money, privacy, or safety gets an entry in the decision register (Part 00) with: date, decision, alternatives considered, rationale, owner, and review date. The register is the memory of the project; chat history is not.

---

## 12. Launch risk register

| Risk | Likelihood | Impact | Trigger / early signal | Mitigation | Owner |
|---|---|---|---|---|---|
| Store rejection (payments/UGC) | Medium | High (delay) | Review status, policy citation | Payments option decided early; report/block everywhere; review notes precise | Product |
| Payments rejection specifically | Medium | High | Same | Option A implemented or purchase removed; counsel review for B/C | Owner |
| Moderation incident (minor/CSAM) | Low | Severe | P1 report, external complaint | 24/7 path, quarantine, legal hold, escalation drill, staffing | T&S |
| Provider outage (Cloudflare/R2) | Medium | Medium | 5xx from provider, status page | Cached media, retry UX, status comms | Eng |
| Data loss | Low | Severe | Backup/restore anomaly | Verified backups, PITR, drills | Eng |
| Low activation / retention | Medium | High | Activation <25% at 2 weeks | Onboarding research, density focus, no acquisition spend until fixed | Product |
| Support overload | Medium | Medium | >50 tickets/day/agent | Macros, self-serve help, fix top causes, add staff | Product |
| Ledger discrepancy | Low | High | Reconciliation non-empty | Invariant tests, daily checks, RB-11 | Eng |
| Account takeover / token leak | Low | Severe | Reuse alerts, anomaly | Rotation, family burn, RB-14, 2FA for staff | Eng |
| Township privacy complaint | Low | High | User report, press | No GPS by design, k≥20 reports, clear copy | Product |
| Store account suspension | Low | Severe | Policy email | Compliance review, appeals, keep web fallback | Owner |

---

## 13. Definition of done

1. Launch happened in the staged sequence with each promotion backed by metrics; halts (if any) documented.
2. First 72h ran from the war room with 30-minute checks and a written log.
3. Support SLAs met for the first 30 days; macros used and updated from real tickets.
4. All eight launch metrics are in the dashboard and the daily standup used them.
5. The T+30 report is written and accepted by the owner, including a decision on township expansion, dating, and payments.
6. Cost actuals are recorded and compared to the model; scaling triggers are scheduled if thresholds are near.
7. The steady-state calendar is in the team's calendar tool, with named owners for each rhythm.
8. The decision log and handoff package are current.

Evidence: `docs/launch/launch-log.md`, `docs/launch/launch-report-YYYY-MM.md`, the war-room notes, and the accepted G8 evidence file.

---

## Closing note — how this guide is meant to be used

Parts 00–02 get the team building. Parts 03–07 define the system's contract: data, backend, API, app, dashboard. Parts 08–12 make it safe, operable, financially sound, and measurable. Parts 13–15 prove it and take it live.

Do not read it front to back once. Use it as the source of truth at each gate: implement a part, produce its evidence, close the gate, move on. When reality contradicts the guide, update the guide in the same PR as the code — a stale runbook is worse than no runbook, because it is trusted.
