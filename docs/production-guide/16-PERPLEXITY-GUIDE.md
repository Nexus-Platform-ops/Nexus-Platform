# Perplexity Pro, Max နှင့် Enterprise ဖြင့် Nexus Production-Grade App လမ်းညွှန်

**ဗားရှင်း 1.1 · 2026-12-06**
**Target project:** Nexus — မြန်မာနိုင်ငံအတွက် social + local business app (Flutter Android + Go BFF + PostgreSQL/PostGIS + Redis + R2)
**သက်ဆိုင်သူ:** Nexus ကို တစ်ဦးတည်း တည်ဆောက်/လွှင့်တင်သူ (D-015)
**Perplexity plan:** `[TBD-SOON]` — သင့် account ရဲ့ usage စာမျက်နှာတွင် စစ်ပြီး ဖြည့်ရန် (G0 မပိတ်; G7 မတိုင်မီ)
**အခြေအနေ:** ဤစာအုပ်သည် လုပ်ပုံအစဉ် (process) အလွှာဖြစ်သည်။ နည်းပညာ canonical မဟုတ်ပါ။

> **ဦးစားပေး အစဉ် (AGENTS.md §0):**
> 1. လက်ရှိ တာဝန်ရှင်၏ တိကျသော ညွှန်ကြားချက်
> 2. `AGENTS.md`
> 3. `docs/production-guide/` (Part 00–15)
> 4. repo source, contracts, migrations
> 5. prototype HTML (UX ရည်ညွှန်းသာ)
>
> Gate, invariant, SLO, migration နံပါတ် ကွဲလျှင် **`AGENTS.md` + Part 13/03** ကို canonical ထားသည်။ ဤစာအုပ်က ထို canonical ကို ပြန်မရေးပါ။

---

## အကျဉ်းချုပ်

- **Plan ကို အလုပ်နဲ့ ရွေးပါ။** Nexus တွင် PII နှင့် points/payment ရှိသဖြင့် မူရင်းစာအုပ်၏ စည်းမျဉ်းက Enterprise ကို ညွှန်သည်။ သို့သော် တစ်ဦးတည်း owner ဖြစ်သဖြင့် ကုန်ကျစရိတ်နှင့် ဒေတာ အာမခံချက် ဆုံးဖြတ်ချက်ကို ရှင်သန်ရမည် — `[TBD-SOON]`။ Plan ကိန်းဂဏန်းများကို ဤစာအုပ်တွင် ခန့်မှန်း မထည့်ပါ။
- **DB contract ကို အရင်ချုပ်ပါ။** Schema ကို နောက်မှ ပြင်ရင် API, client, analytics အားလုံး လိုက်ပြင်ရသည်။ Nexus တွင် migration သည် **012 မှ စသည်** (`identity.schema_version = 11`)။
- **Phase 0–8 ကို G0–G8 သက်သေဖြင့် ဖြတ်ပါ။** Gate တစ်ခုစီတွင် commit SHA, CI run, output ရှိရမည်။
- **Computer ကို brief ၆ ပိုင်းနဲ့ ခိုင်းပါ။** Goal, scope, constraints, acceptance, evidence, stop conditions။
- **Credit ကို စောင့်ကြည့်ပါ။** Plan-first၊ ဖိုင်တိကျစွာ ညွှန်း၊ သေးသေး ပြင်ဆင်၊ ရလဒ်ကို ဖိုင်အဖြစ် သိမ်း။ ကိန်းဂဏန်း `[TBD-LATER]`။
- **လက်ရှိ အခြေအနေ:** ဤ workspace တွင် `backend/`, `apps/`, `contracts/` မရှိသေးပါ။ ထို့ကြောင့် code-level audit ကို **`BLOCKED: source not in workspace`** ဟု မှတ်ထားသည်။ Phase 0 baseline ကို source ရရှိမှသာ ဆက်လုပ်နိုင်သည်။

---

## မာတိကာ

**အပိုင်း A — စီစဉ်ခြင်း**
1. ဒီလမ်းညွှန်ကို ဘယ်လိုဖတ်မလဲ
2. Plan ရွေးချယ်ခြင်း
3. "Production grade" ဆိုတာ ဘာကို ဆိုလိုသလဲ

**အပိုင်း B — အဆင့် ၈ ဆင့်**
4. Phase 0 — Scope နှင့် ဆုံးဖြတ်ချက် ချုပ်ခြင်း
5. Phase 1 — Architecture နှင့် Database contract
6. Phase 2 — Backend နှင့် API contract
7. Phase 3 — Client app နှင့် Dashboard
8. Phase 4 — Security နှင့် Privacy
9. Phase 5 — Infrastructure နှင့် CI/CD
10. Phase 6 — QA နှင့် Release gates
11. Phase 7 — Play Store လွှင့်တင်ခြင်း
12. Phase 8 — လွှင့်တင်ပြီးနောက် လည်ပတ်ခြင်း

**အပိုင်း C — Perplexity ကို ခိုင်းနည်း**
13. Session, brief နှင့် prompt ပုံစံများ
14. Connector, Skill, Automation နှင့် သက်သေစနစ်
15. Enterprise governance နှင့် ဒေတာထိန်းချုပ်မှု
16. Credit နှင့် ကုန်ကျစရိတ် စီမံခန့်ခွဲခြင်း

**အပိုင်း D — ကိရိယာများ**
17. အန္တရာယ်စာရင်း နှင့် ရှောင်ရမည့်အလွဲများ
18. Checklist များ
19. နောက်ဆက်တွဲ ပုံစံများ (brief, evidence, gate, glossary, change log)
20. ကိုးကား

---

# အပိုင်း A — စီစဉ်ခြင်း

## 1. ဒီလမ်းညွှန်ကို ဘယ်လိုဖတ်မလဲ

### 1.1 ရည်ရွယ်ချက်

ဤစာအုပ်က "Perplexity ကို သုံးပြီး app တစ်ခု ဘယ်လိုတည်ဆောက်မလဲ" ထက် ပိုတိကျသည်။ **Computer ကို အသုံးပြုပြီး လူသုံးရန် အသင့်ဖြစ်သော (production-grade) app တစ်ခုကို အဆင့်လိုက် တည်ဆောက်၊ စမ်းသပ်၊ လွှင့်တင်၊ ထိန်းသိမ်း နည်း** ကို ဖော်ပြသည်။ ဤစာအုပ်ရဲ့ target က Nexus ဖြစ်သည်။

"Production grade" ဆိုတာ feature အများကြီး ရှိတာမဟုတ်ပါ။ လူသုံးတဲ့အခါ **ပျက်ရင် ပြန်ကောင်းနိုင်တယ်၊ ဒေတာ မပျက်ဘူး၊ ငွေ မလွဲဘူး၊ လုံခြုံရေး မပေါက်တယ်၊ သက်သေ ပြနိုင်တယ်** ဆိုတာကို ဆိုလိုသည်။

### 1.2 ဖတ်ရမည့်အစီအစဉ်

Nexus သည် တစ်ဦးတည်း owner၊ Android-first၊ source မပါသေးသော အခြေအနေဖြစ်သည်။

| သင့်အခြေအနေ | ဖတ်ရမည့်အပိုင်း |
|---|---|
| Phase 0 baseline ကို စတင်မည် | 1, 3, 4 နှင့် §18.4 |
| လက်ရှိ codebase ကို ဆက်တိုးမည် (source ရလာပြီးနောက်) | 3, 13, 14 နှင့် သက်ဆိုင်ရာ Phase |
| Launch ကို ပြင်ဆင်မည် | 10, 11, 12, 17, 18.3 |
| ဒေတာ/ဥပဒေ အာမခံချက် လိုအပ်သည် | 2, 8, 15 |

ရက် ၇ အတွင်း production လွှင့်လို့ မရပါ။ ပထမ ရက် ၇ သည် **အခြေခံအုတ်မြစ်** ကို ခိုင်မာအောင် လုပ်သော အစီအစဉ်သာ။

### 1.3 ပူးတွဲပါ guide နှင့် ချိတ်ဆက်မှု

| ပူးတွဲပါ Part | ဘယ်အဆင့်မှာ ဖတ်မလဲ | မှတ်ချက် |
|---|---|---|
| 00 — Index (စည်းမျဉ်း၊ ဆုံးဖြတ်ချက်၊ DoD) | Phase 0 မတိုင်မီ | Decision register က D-021/D-022 ကို ထိန်းသည် |
| 01 — Product & Architecture | Phase 0–1 | C4, ADR, topology |
| 02 — Development (repo, env, migration) | Phase 1–2 | Repo layout, commands |
| 03 — Database (DDL, role, RLS) | Phase 1 | DDL 012–019 |
| 04 — Backend | Phase 2 | Auth, feed, chat, media, ledger, outbox |
| 05 — API contract | Phase 2 | GraphQL SDL, error codes, pagination |
| 06 — Flutter app | Phase 3 | App architecture, offline, tier gating |
| 07 — Super Dashboard | Phase 3 | **Stack ကို Flutter Web ဟု ဖတ်ပါ (D-022)** |
| 08 — Security & Privacy | Phase 4 | Threat model, token, privacy |
| 09 — Infrastructure & CI/CD | Phase 5 | Nginx, systemd, Postgres, Redis, deploy |
| 10 — Operations runbooks | Phase 8 | SLO, A01–A30, RB-01–RB-24 |
| 11 — Monetization ledger | Phase 2 နှင့် 8 | Points, voucher, boost, reconciliation |
| 12 — Analytics & growth | Phase 8 | Events, KPI, privacy |
| 13 — QA & release gates | Phase 6 | **G0–G8 canonical** |
| 14 — App store launch | Phase 7 | Play, data safety, D-021 |
| 15 — Launch & post-launch | Phase 8 | T−21, war room, T+30 |
| 16 — ဤစာအုပ် | အစဉ်လိုက် | Process layer |

ဤစာအုပ်က **လုပ်ပုံ အစဉ်** ကို ပေးသည်။ ပူးတွဲပါ Part များက **အသေးစိတ် ဒီဇိုင်း** ကို ပေးသည်။ နှစ်ခု ကွဲရင် Part နှင့် repo ကို ဦးစားပေးပါ။

### 1.4 မူတစ်ခု

Computer က အလုပ်လုပ်ပေးတာ။ **ဆုံးဖြတ်ချက်၊ ဦးစားပေး နှင့် သက်သေ တာဝန် က သင့်ဆီမှာ** ရှိသည်။ ဒါကြောင့် ဤစာအုပ်ရဲ့ အဓိက လုပ်နည်းက "ကောင်းတဲ့ brief ပေးပြီး၊ သက်သေ တောင်းပြီး၊ gate တစ်ခုချင်း အတည်ပြု" ဆိုတာပါပဲ။

---

## 2. Plan ရွေးချယ်ခြင်း

### 2.1 Plan အလိုက် ကန့်သတ်ချက်များ

မူရင်းစာအုပ်တွင် Pro/Max/Enterprise Pro/Enterprise Max ကို နှိုင်းယှဉ်ထားသည်။ Plan နှင့် limit များ ပြောင်းလဲနိုင်သဖြင့် **ကိန်းဂဏန်းများကို ဤစာအုပ်တွင် မခန့်မှန်းပါ**။

| အချက် | စစ်ရန် နေရာ | သင့် plan တန်ဖိုး |
|---|---|---|
| Computer အသုံးပြုခွင့် | Help Center — Computer အကြောင်း | `[TBD-LATER]` |
| Computer credit (လစဉ်/အပတ်စဉ်/bonus) | Help Center — credit စနစ်; account usage စာမျက်နှာ | `[TBD-LATER]` |
| Research / Create files & apps ကန့်သတ် | Help Center — plan နှိုင်းယှဉ်ချက် | `[TBD-LATER]` |
| File upload ကန့်သတ် | Help Center — plan နှိုင်းယှဉ်ချက် | `[TBD-LATER]` |
| ဒေတာ လေ့ကျင့်မှု (opt-out / မသုံး) | Help Center — plan အလိုက် data policy | `[TBD-SOON]` |
| SSO / SCIM / Audit Log | Help Center — Enterprise Pro/Max | `[TBD-LATER]` |
| ပူးပေါင်းလုပ်ဆောင်မှု | Help Center — Projects/Shared knowledge | `[TBD-LATER]` |

**စည်းမျဉ်း:** Plan တစ်ခုကို မရွေးမချင်း 2.2–2.3 ကို အခြေအနေအလိုက်သာ ဖတ်ပါ။ ကိန်းဂဏန်း လိုအပ်တိုင်း Help Center နှင့် usage စာမျက်နှာကို ပြန်စစ်ပါ။

### 2.2 လက်တွေ့ ဆိုလိုချက်

**Pro — စမ်းသပ်ရာမှ စတင်သူ**

- Computer ကို အပတ်စဉ် အသုံးပြုခွင့် အတွင်း သုံးရသဖြင့် **တစ်ကြိမ်တည်း အလုပ်ကြီး တစ်ခု** ကို အာရုံစိုက်ပါ။
- Production build တစ်ခုလုံးကို တစ်ဆက်တည်း မလုပ်ပါနှင့်။ Phase တစ်ခုစီ၊ session တစ်ခုစီ ခွဲပါ။
- Credit ကုန်ရင် task က ရပ်တန့်တယ်၊ ဖျက်မပစ်ဘူး။ ပြန်ဖွင့်ပြီး ဆက်လုပ်နိုင်တယ်။

**Max — တစ်ဦးတည်း ဒါပေမယ့် အလုပ်ကြီး**

- လစဉ် credit နဲ့ ရှည်လျားတဲ့ build လုပ်နိုင်သည်။ ဒါပေမယ့် **credit ဖြုန်းတီးတဲ့ အလုပ်** (repo တစ်ခုလုံး ထပ်ခါထပ်ခါ ဖတ်ခိုင်းတာ၊ ရှင်းလင်းချက် ရှည်ရှည် ထုတ်ခိုင်းတာ) ကို ရှောင်ပါ။
- Spending cap သတ်မှတ်ပါ။ မမျှော်လင့်တဲ့ ကုန်ကျမှု မဖြစ်စေရန် auto-refill ကို အစပိုင်းတွင် ပိတ်ထားပါ။

**Enterprise Pro / Enterprise Max — အဖွဲ့နှင့် ဒေတာ အာမခံချက်**

- ဒေတာကို လေ့ကျင့်မှု မသုံးခြင်း၊ SSO၊ connector ဗဟိုထိန်းချုပ်မှု၊ audit/retention တို့သည် အဖွဲ့နှင့် တည်ဆောက်ရာတွင် အရေးကြီးသည်။
- Nexus သည် လက်ရှိ **တစ်ဦးတည်း** ဖြစ်သဖြင့် Enterprise ၏ အဖွဲ့စွမ်းရည်များ မလိုအပ်သေးပါ။ သို့သော် PII/payment ကြောင့် ဒေတာ အာမခံချက်က အရေးကြီးသည်။

### 2.3 Plan အလိုက် အလုပ်အသွားအလာ

| အချက် | လမ်းညွှန်ချက် |
|---|---|
| တစ်ပြိုင်နက် session | `[TBD-LATER]` — plan ပေါ် မူတည် |
| အကြံပြုအစီအစဉ် | တစ်ပတ် ၁–၂ phase (တစ်ဦးတည်း) |
| သင့်လျော်တဲ့ connector | `[TBD-LATER]` — GitHub ကို မဖြစ်မနေ; ကျန် connector များ အသုံးပြု/မပြု ဆုံးဖြတ်ရန် |
| Review | ကိုယ်တိုင် checklist + second pass |
| သတိထားရန် | credit ကုန်မြန်၊ context ရှုပ် |

### 2.4 Plan က မပေးနိုင်တဲ့ အရာများ

ဘယ် plan မဆို အောက်ပါတို့ကို သင်ကိုယ်တိုင် စီစဉ်ရပါမည်။

- Production database, backup, monitoring အတွက် ကိုယ်ပိုင် account (VPS, R2, DNS)
- Android signing key, Play Console developer account
- လွတ်လပ်တဲ့ လုံခြုံရေး စမ်းသပ်မှု (penetration test)
- ဥပဒေရေးရာ စာရွက်စာတမ်း (privacy policy, terms, DPA) — မြန်မာ ဥပဒေ အကြံဉာဏ် `[TBD-BLOCKER]` (G7/G8)
- Domain, DNS, email, ငွေပေးချေမှု/ဘဏ်အကောင့်
- FCM/Firebase project, Cloudflare account

Computer က ဤအရာတွေအတွက် **ကုဒ်၊ config နှင့် runbook** ရေးပေးနိုင်တယ်။ ဒါပေမယ့် အကောင့်ဖွင့်တာ၊ လက်မှတ်ထိုးတာ၊ တာဝန်ခံဖို့ က သင့်တာဝန်ပါ။

### 2.5 ရွေးချယ်မှု စည်းမျဉ်း

| အခြေအနေ | ရွေးချယ်ရန် |
|---|---|
| ဒေတာက အတုအယောင် (synthetic) သာ | Pro သို့မဟုတ် Max |
| အသုံးပြုသူ PII, ငွေပေးချေမှု, ကျန်းမာရေး ဒေတာ | Enterprise သာ (မူရင်းစာအုပ် စည်းမျဉ်း) |
| အဖွဲ့ ၂ ဦးနှင့် အထက် | Enterprise Pro သို့မဟုတ် Enterprise Max |
| Audit Log / SCIM / Retention လိုအပ် | Enterprise Max |

**Nexus အခြေအနေ:** PII (hashed email), chat, dating, points/payment ရှိသည် → မူရင်းစည်းမျဉ်းအရ Enterprise။ သို့သော် တစ်ဦးတည်း owner ဖြစ်သဖြင့် ကုန်ကျစရိတ်နှင့် ဒေတာ အာမခံချက် ချိန်ညှိမှု လိုသည်။ **ဆုံးဖြတ်ချက်: `[TBD-SOON]`** — ဤဆုံးဖြတ်ချက်ကို `00-INDEX` decision register တွင် မှတ်တမ်းတင်ပါ။

---

## 3. "Production grade" ဆိုတာ ဘာကို ဆိုလိုသလဲ

### 3.1 မဏ္ဍိုင် ၇ ခု

| မဏ္ဍိုင် | မေးခွန်း | Nexus သက်သေ |
|---|---|---|
| Contract | API နှင့် DB ပုံစံ သတ်မှတ်ပြီးလား | `contracts/` SDL, Part 03 DDL, `schema_version` |
| Invariant | ချိုးဖောက်လို့ မရတဲ့ စည်းမျဉ်း ရှိလား | INV-01…INV-12 တစ်ခုစီအတွက် test |
| Evidence | "ပြီးပြီ" လို့ ဘယ်လို သက်သေပြမလဲ | commit SHA + CI run + `evidence/<item-id>.md` |
| Reversibility | ပျက်ရင် ဘယ်လို ပြန်မလဲ | rollback note, expand/contract |
| Observability | ပျက်နေတာ ဘယ်လို သိမလဲ | SLO, A01–A30, Part 10 runbook |
| Cost | ဘယ်လောက် ကုန်မလဲ | Part 15 cost model, capacity trigger |
| Compliance | ဥပဒေ/store လိုအပ်ချက် ပြည့်လား | Play data safety, privacy policy, D-021 |

### 3.2 ချိုးဖောက်လို့မရသော စည်းမျဉ်းများ

**Canonical စာရင်းသည် `AGENTS.md §3` (INV-01…INV-12) ဖြစ်သည်။** မူရင်းစာအုပ်ရဲ့ စည်းမျဉ်း ၁၀ ခုသည် ဤစာရင်း၏ အနှစ်ချုပ်သာ ဖြစ်သည်။ စာရင်း ၂ စုံ မထားရ။

| ID | စည်းမျဉ်း | ကျင့်သုံးသည့်နေရာ |
|---|---|---|
| INV-01 | Free tier composer တွင် Feeling, Photo, Nearby သာ | Client tier state + server `kind` allowlist |
| INV-02 | Business tier တွင် Business composer tab အမြဲ ရှိ | Explicit tier state |
| INV-03 | Free tier တွင် points UI လုံးဝ မရှိ | Server `tier` က UI ကို ထိန်း |
| INV-04 | Business post သည် Nearby တွင်သာ၊ For You တွင် မပါ | Query filter + DB guard + insert check |
| INV-05 | Business post ကုန်ကျမှု = `round(reach_km × 10)`; 0.4/0.8/1.5 km → 4/8/15 points | Server pricing function |
| INV-06 | လက်ကျန် မလုံလောက်ရင် posting ပိတ်၊ Contact Nexus ပြ | `POINTS_INSUFFICIENT` |
| INV-07 | Verification 10,000 MMK one-time; boost 50 points | Server entitlement |
| INV-08 | တည်နေရာကို township အဆင့်သာ | Township FK/string; geo column မရှိ |
| INV-09 | Groups, referrals, events နှစ် tier လုံး အခမဲ့ | Tier check မထည့် |
| INV-10 | ဖုန်းတစ်လုံး ↔ account တစ်ခု; 30 ရက်လျှင် 1 migration, 24h cancel | Device binding + DB constraint |
| INV-11 | Dating: openers 3, dormancy 7 ရက်, remote config | `ops.remote_config` |
| INV-12 | Dating အတွက် 18+ | Server attestation + gate |

System invariants (S-01…S-08): ledger double-entry, no GPS/lat/lng, token verification/rotation, schema isolation, admin audit, forward-only migration, no secrets, evidence-based done။ အသေးစိတ်ကို `AGENTS.md §3` တွင် ဖတ်ပါ။

### 3.3 Definition of Done

အလုပ်တစ်ခု ပြီးတယ်ဆိုတာ အောက်ပါ ၅ ချက်နဲ့ ပြည့်မီမှ ဖြစ်တယ်။ (AGENTS.md §12)

1. ကုဒ်/config က `main` ထဲ merge ဖြစ်ပြီး PR ချိတ်ထားတယ်။
2. သင့်လျော်တဲ့ အဆင့်မှာ test ရှိပြီး CI မှာ အောင်တယ်။
3. `docs/production-guide/evidence/<item-id>.md` ထဲ commit SHA, CI run URL, command, output, screenshot, timestamp ရှိတယ်။
4. Schema/infra/ငွေ/auth ထိရင် rollback note တစ်ပိုဒ် ရှိတယ်။
5. အပြောင်းအလဲရှိရင် doc ကို တစ်ခါတည်း ပြင်ထားတယ်။

**စည်းမျဉ်း:** local မှာ အောင်တာ သက်သေ မဟုတ်ဘူး။ chat ထဲ "အောင်ပါတယ်" ဆိုတာ သက်သေ မဟုတ်ဘူး။ commit SHA မပါတဲ့ screenshot က သက်သေ မဟုတ်ဘူး။

### 3.4 Stage gate များ

**Canonical gate သည် Part 13 ရဲ့ G0–G8 ဖြစ်သည်။** မူရင်းစာအုပ်ရဲ့ "G0 = scope, G1 = architecture…" ပုံစံသည် ဤစနစ်နှင့် မတူပါ။ Gate စနစ် ၂ ခု မထားရ။ "G9" ဟူသော gate မရှိပါ။

| Gate | Theme (Part 13) | Exit criteria (အနှစ်ချုပ် — အပြည့်အစုံ Part 13 §9.1) |
|---|---|---|
| G0 | Foundations | CI (lint/vet/staticcheck/govulncheck/tests), fresh-DB migrate, dev compose, backup+restore drill, secret scan, staging ရှိ |
| G1 | Identity | Google+Apple verification (positive/negative), onboarding + ID race, refresh rotation + reuse burn, device bind + 30-day migration + 24h cancel, session revocation, auth rate limits, 2-device journey |
| G2 | Social core | Post 3 kinds, media + EXIF strip, For You excludes business posts, Nearby township, likes/comments, block/mute, report intake + P1 quarantine, feed load SLO, IDOR + upload abuse |
| G3 | Chat | Send idempotency, offline queue + exactly-once reconnect, WS auth, block enforcement, push on 2 platforms, dormancy job, 1,000-socket load SLO |
| G4 | Business & money | Tier gating, ledger invariants, pricing 4/8/15, double-spend, voucher issue/redeem, boost lifecycle, verification, receipts, day-1 reconciliation empty, dashboard money RBAC + audit, month-end dry run |
| G5 | Growth | Referral attribution server-side, group create, event interest, growth events, no PII in analytics, k≥20 suppression |
| G6 | Dating (flag) | 18+ gate, profile/photos, like/match canonical, 3 openers/7 days config-driven, dating isolation from social reports, moderation coverage, staffing confirmed |
| G7 | Hardening | Pentest + critical/high fixed/retested, 2× peak load, DR drill RTO 2h/RPO 15m, a11y + localization, dashboards/alerts live, on-call staffed, runbooks drilled |
| G8 | Launch | Store listings approved, staged rollout plan, status page, support macros, privacy policy published, go/no-go signed, rollback rehearsed |

**Dating deferral:** Part 13 အရ Dating (G6) ကို flag အောက်တွင် G8 ကျော်ထားနိုင်သည် — social launch ကို မပိတ်စေရ။ သို့သော် flag ကို G6 တွင် test ပြီးဖြစ်ရမည်၊ G7 evidence ဖိုင်ထဲ "deferred in writing" လက်မှတ်ထိုးရမည်၊ store listing တွင် dating ကို ကြော်ငြာမရ၊ dating surface လုံးဝ မရောက်နိုင်ရ။

**Phase → Gate အထောက်အပံ့ (gate အသစ် မဟုတ်):**

| ဤစာအုပ် Phase | Canonical gate သို့ ပံ့ပိုးသည် |
|---|---|
| Phase 0 (scope/decisions/baseline) | G0 |
| Phase 1 (architecture/DB) | G0 (fresh migrate), G1–G6 အတွက် contract အခြေခံ |
| Phase 2 (backend/API) | G1–G6 (domain အလိုက်) |
| Phase 3 (app/dashboard) | G2/G3/G6 client ဘက်, G7 build |
| Phase 4 (security/privacy) | G7 |
| Phase 5 (infra/CI) | G0, G7 |
| Phase 6 (QA) | Gate အားလုံး၏ exit evidence |
| Phase 7 (store) | G8 |
| Phase 8 (post-launch) | G8 ပြီးနောက် steady state |

Gate တစ်ခုကို မဖြတ်ဘဲ နောက်တစ်ခု မတက်ရ။ ၎င်းက နောက်ပိုင်း ပြန်ပြင်ရတဲ့ ကုန်ကျစရိတ်ကို အများဆုံး လျှော့ချသည့် နည်းလမ်းဖြစ်သည်။

---

# အပိုင်း B — အဆင့် ၈ ဆင့်

## 4. Phase 0 — Scope နှင့် ဆုံးဖြတ်ချက် ချုပ်ခြင်း

**ရည်ရွယ်:** ကုဒ် မရေးခင် "ဘာကို လုပ်မလဲ၊ ဘာကို မလုပ်ဘူးလဲ" ကို စာရွက်ပေါ်မှာ ချုပ်သည်။ ဤအဆင့်က ၁–၂ ရက် ကြာပြီး နောက်ပိုင်း ရက်သတ္တပတ်များစွာ ပြန်ပြင်ရတာကို တားသည်။

### 4.1 ထုတ်ကုန် ရမည့်အရာများ

မူရင်းစာအုပ်က `docs/00-BRIEF.md` … `05-RISKS.md` ကို အသစ်ရေးရန် ညွှန်သည်။ Nexus တွင် အချို့ရှိပြီးဖြစ်သဖြင့် **ထပ်မရေးဘဲ ရှိပြီးဖိုင်နှင့် map** လုပ်သည်။

| မူရင်း ဖိုင် | Nexus တွင် ရှိပြီး/အစားထိုး | လုပ်ရန် |
|---|---|---|
| `docs/00-BRIEF.md` | မရှိ; `AGENTS.md §1` + Upgrade Plan | Sprint 1 တွင် brief အပိုင်းကို `PRODUCTION-AUDIT.md` ထဲ ထည့် |
| `docs/01-PERSONAS.md` | `AGENTS.md §1` tier table | လိုအပ်သလောက် brief ထဲ ထည့် |
| `docs/02-INVARIANTS.md` | `AGENTS.md §3` + Part 13 | **ရှိပြီး** — ထပ်မရေး |
| `docs/03-DECISIONS.md` | `00-INDEX.md` decision register | **ရှိပြီး** — D-022 ကို ထည့်ရန် |
| `docs/04-NONGOALS.md` | `AGENTS.md §14` + Upgrade Plan | **ရှိပြီး** |
| `docs/05-RISKS.md` | Part 15 risk register + ဤစာအုပ် §17 | **ရှိပြီး** — ချိတ်ရန် |

**Sprint 1 တွင် ထုတ်ရမည့် ဖိုင်များ (Upgrade Plan):**

- `PRODUCTION-AUDIT.md` — repository inventory, ရှိ/မရှိ
- `ARCHITECTURE-GAP-ANALYSIS.md` — prototype screen → Flutter feature map; P0/P1/P2
- `IMPLEMENTATION-ROADMAP.md`
- `PERFORMANCE-BUDGET.md`
- `RELEASE-GATES.md`
- `docs/production-guide/evidence/phase0-baseline.md`

**လက်ရှိ blocker:** ဤ workspace တွင် `backend/`, `apps/`, `contracts/` မရှိပါ။ ထို့ကြောင့် code-level audit နှင့် baseline command များကို **`BLOCKED: source not in workspace`** ဟု evidence ထဲ မှတ်ပြီး၊ source ရရှိမှ ဆက်လုပ်ရမည်။ Baseline မရှိဘဲ feature code မစရ။

### 4.2 မရေးခင် ဖြေရမည့် မေးခွန်း ၁၀ ခု (Nexus အဖြေဖြင့်)

| # | မေးခွန်း | Nexus အဖြေ |
|---|---|---|
| 1 | app ကို ဘယ်အချိန်၊ ဘယ်လို အခြေအနေမှာ သုံးမလဲ | မြန်မာ mobile user; township အဆင့်; အားနည်းသော network |
| 2 | ငွေ ဘယ်လို စီးမလဲ | Prepaid points (voucher); boost; verification 10,000 MMK; PSP နောက်မှ; D-021 `[TBD-BLOCKER]` |
| 3 | ဒေတာ ဘယ်လောက် အရေးကြီးလဲ | Confidential: PII, chat, dating, points/payment |
| 4 | ဘယ်ဥပဒေ/ဈေးကွက် လိုအပ်ချက် | မြန်မာ ဥပဒေ `[TBD-BLOCKER]`; Google Play policy; D-021 |
| 5 | ပထမ ၁,၀၀၀ ဦး ဘယ်ကနေ လာမလဲ | `[TBD-LATER]` — growth plan မရှိသေး |
| 6 | ဘယ် platform အရင် | Android (iOS out of scope) |
| 7 | ပထမ ၃ လအတွင်း မလုပ်ရင် ရမလဲ | iOS; PSP code (D-021 မပြီးမချင်း); Dating public (staffing မပြီးမချင်း) |
| 8 | Support ကို ဘယ်သူ ဖြေမလဲ | Owner (တစ်ဦးတည်း) |
| 9 | ဘယ်အရာက ချိုးဖောက်လို့မရ | INV-01…INV-12, S-01…S-08 |
| 10 | ထူးခြားချက် vs commodity | Township-level local business + Myanmar-first UX |

### 4.3 Computer ကို ခိုင်းပုံ

```text
ဒီ session က Nexus ရဲ့ Phase 0 (scope နှင့် baseline) အတွက်။
ပထမ ဖတ်ပါ: AGENTS.md, docs/production-guide/00-INDEX.md,
docs/production-guide/13-QA-RELEASE-GATES.md။
ထို့နောက် အောက်ပါအတိုင်း ပြန်ပေးပါ — ကုဒ် မရေးပါနဲ့:
1) သင်နားလည်တဲ့ ရည်မှန်းချက် ၃ ကြောင်း
2) repository inventory: ရှိ/မရှိ ဖိုင် (backend/, apps/, contracts/, scripts/)
3) baseline command တစ်ခုစီရဲ့ အခြေအနေ (run နိုင်/blocked)
4) အန္တရာယ်/မသေချာမှု ၅ ခု
5) အဆင့် ၅ ဆင့်နှင့် တစ်ဆင့်စီရဲ့ သက်သေ
စည်းမျဉ်း:
- မသေချာတာ ရှိရင် ခန့်မှန်းမရေးဘဲ မေးပါ။
- ဆုံးဖြတ်ချက်တိုင်း D-xxx နံပါတ်နှင့်၊ အခြေအနေ သတ်မှတ်ပါ။
- Invariant တိုင်းကို စမ်းသပ်နိုင်တဲ့ ပုံစံနဲ့ ရေးပါ။
- ဒီအဆင့်မှာ ကုဒ် မရေးပါနဲ့။
```

**ဤအဆင့် ပြီးစီးရန် စံ:** မေးခွန်း ၁၀ ခု ဖြေပြီး၊ non-goals ရှင်းရှင်းလင်းလင်း ရှိပြီး၊ invariant တိုင်းအတွက် test နည်းလမ်း ရှိပြီး၊ baseline evidence ဖိုင် (blocked အချက်များ အပါ) ရှိပြီ။

---

## 5. Phase 1 — Architecture နှင့် Database contract

**ရည်ရွယ်:** ပြောင်းရခက်ဆုံးအရာ (schema) ကို အရင်ချုပ်။ DB ကို နောက်မှ ပြင်ရင် API, client, analytics, reporting အားလုံး လိုက်ပြင်ရသည်။ ထို့ကြောင့် **DB → service → contract → client** အစဉ်လိုက်ပါ။

### 5.1 ထုတ်ကုန် ရမည့်အရာများ

1. **C4 context နှင့် container ပုံ** — Flutter app, BFF, social/dating, Postgres, Redis, R2, worker, admin API, dashboard (Part 01)။
2. **Environment matrix** — local / CI / staging / production; deploy ခွင့်; URL ပုံစံ (Part 09)။
3. **Version matrix** — Go 1.27.x, Flutter 3.47.x (CI pin; local 3.50.x tolerated), Postgres 16, Redis 7, Node 22 (repo tooling သာ)။ Production host Go 1.22.2 — **ထိုနေရာတွင် build မလုပ်ရ**။
4. **ADR များ** — stack ရွေးချယ်မှု၊ service ခွဲမှု (Part 01)။
5. **DDL** — schema, table, column, constraint, index, trigger, role, RLS (Part 03)။
6. **Migration log** — **012 မှ စသည်**; applied file မပြင်ရ။
7. **Seed profiles** — local/staging အတုအယောင် ဒေတာ။

### 5.2 Schema စည်းမျဉ်းများ

| အချက် | ရွေးချယ်ရန် | အကြောင်းရင်း |
|---|---|---|
| Primary key | UUIDv7 | အစဉ်လိုက်၊ leak နည်း |
| အချိန် | `timestamptz` UTC | DST/zone အမှား မဖြစ် |
| ငွေ/points | `bigint` | float အမှား မဖြစ် |
| Enum | `text` + `CHECK` | နောက်ပိုင်း တိုးရလွယ် |
| Schema ခွဲခြင်း | `identity`, `social`, `dating`, `market`, `ledger`, `ops` | ပိုင်ဆိုင်မှု ရှင်း |
| Role | `nexus_owner`, `nexus_app`, `nexus_moderator`, `nexus_social`, `nexus_dating` | least privilege |
| RLS | user/tenant-scoped ဇယား | query အမှား ကို DB က ကာကွယ် |
| တည်နေရာ | township FK/string သာ | **latitude/longitude/geography မရှိ** |
| Soft delete | လိုအပ်တဲ့ ဇယားသာ | ရှာဖွေရေး/ကုန်ကျမှု မတိုး |

### 5.3 Migration မူဝါဒ

- **Forward-only**။ ပြီးသား migration ဖိုင်ကို ဘယ်တော့မှ မပြင်ရ။ Applied migration ကို ပြင်ရင် သမိုင်း ပျက်သည်။
- အပြောင်းအလဲကို **expand → backfill → switch read → contract** အစဉ်နှင့် လုပ်ပါ။
- Production တွင် `down` မရှိ။ Code ကို rollback လုပ်ပါ၊ applied migration ကို မဖျက်ပါ။
- Production တွင် migration run မလုပ်ခင် backup ရှိကြောင်း စစ်ပါ။
- Migration တိုင်းတွင် rollback note သို့မဟုတ် "ရှေ့ဆက် ပြင်နည်း" ကို ရေးထားပါ။

### 5.4 Computer ကို ခိုင်းပုံ

```text
Phase 1: Nexus database contract ကို ချုပ်မယ်။
ဒီအဆင့်မှာ ကုဒ် မရေးပါ။ ထုတ်ပေးရန်:
1) schema တစ်ခုစီရဲ့ တာဝန် တစ်ပိုဒ် (identity, social, dating, market, ledger, ops)
2) DDL အပြည့် (constraint, index, trigger, role, RLS ပါ)
3) migration အစီအစဉ် (012…n) နှင့် expand/contract ရှင်းလင်းချက်
4) စမ်းသပ်ရန် SQL ၁၀ ခု (အောင်ရမည့်၊ ပျက်ရမည့် case)
5) ဒေတာ ထိန်းသိမ်းမှု/ဖျက်မှု မူဝါဒ
စည်းမျဉ်း: latitude/longitude/geography column မပါရ။ ငွေ float မသုံးရ။
ပြီးရင် ကျွန်တော် docker မှာ run ပြီး ရလဒ် ပြန်ပေးမယ်။
```

**ဤအဆင့် ပြီးစီးရန် စံ:** အလွတ် DB ကနေ migration 012…n အားလုံး error မရှိ run တယ်။ ဖျက်ပြီး ပြန် run လည်း အတူတူ ဖြစ်တယ်။ RLS/constraint test အောင်တယ်။

**လက်ရှိ blocker:** source/migrations မရှိသေးသဖြင့် run မလုပ်နိုင်ပါ။ `BLOCKED: source not in workspace` ဟု မှတ်ပါ။

---

## 6. Phase 2 — Backend နှင့် API contract

### 6.1 အစဉ်

1. Domain service တစ်ခုစီ: `identity → social → dating → market → ledger`
2. GraphQL contract (schema-first, `contracts/`)
3. Worker (outbox, notification, retention, media scan)
4. Admin API (သီးသန့်၊ loopback + Cloudflare Access)

### 6.2 မရှိမဖြစ် ဒီဇိုင်း စည်းမျဉ်းများ

| အချက် | မှန်ကန်တဲ့ ပုံစံ | မှားတဲ့ ပုံစံ |
|---|---|---|
| Mobile API | GraphQL BFF တစ်ခုတည်း | endpoint အမြောက်အမြား |
| Auth/media/health | REST သာ | အားလုံး GraphQL |
| ငွေ | server ledger + idempotency key | client balance ကို ယုံ |
| Event | outbox table (transaction အတွင်း) | တိုက်ရိုက် publish |
| Error | stable code + message | stack trace ပြ |
| Pagination | cursor `(created_at, id)` | offset ကြီး |
| Token | 15 မိနစ် access + rotating refresh | ရာသက်ပန် token |
| Rate limit | Redis, route အလိုက် | မရှိ |
| Log | request ID, user ID hash | PII အကုန် |

### 6.3 ငွေ/point အတွက် အထူးစည်းမျဉ်း

- လက်ကျန်ကို **တိုက်ရိုက် UPDATE မလုပ်ရ**။
- ရွှေ့မှုတိုင်း double-entry posting၊ ပေါင်းချုပ် = 0။
- ငွေရွှေ့မှု mutation တိုင်းတွင် `Idempotency-Key` (UUIDv7) လိုအပ်၊ ၂၄ နာရီ သိမ်း။
- လက်ကျန် အနုတ် မဖြစ်ရ။
- Reconciliation job နေ့စဉ်/အပတ်စဉ် run။
- Nexus ကိန်းဂဏန်း: reach 0.4/0.8/1.5 km → 4/8/15 points; boost 50 points; verification 10,000 MMK one-time။

### 6.4 စမ်းသပ်မှု အဆင့်

| အဆင့် | ဘာကို စစ်မလဲ |
|---|---|
| Unit | pricing, permission, state machine, cursor |
| Integration | DB + service၊ transaction rollback |
| Contract | GraphQL schema vs client query |
| E2E | auth → post → feed → chat |
| Load | feed concurrent test (Part 13 k6) |
| Race | `-race` ဖြင့် CI; double-spend `-count=50` |

**ဤအဆင့် ပြီးစီးရန် စံ:** contract v1 freeze၊ generated client ရ၊ error catalog ရ၊ load baseline မှတ်ထားပြီး၊ CI မှာ unit+integration အားလုံး အောင်။

---

## 7. Phase 3 — Client app နှင့် Dashboard

### 7.1 Mobile app (Flutter)

| အလွှာ | လိုအပ်ချက် |
|---|---|
| Configuration | flavor (dev/stg/prod)၊ env အလိုက် base URL |
| Secure storage | token ကို Keychain/Keystore၊ plain SharedPreferences မဟုတ် |
| API | GraphQL codegen၊ typed error |
| Offline | queue + retry + conflict rule |
| Push | FCM၊ token rotation |
| Deep link | app link + `assetlinks.json` (Play signing cert) |
| Tier gating | **server က ပေးတဲ့ tier** ကနေ ဆင်းသက်၊ local flag မဟုတ် |
| Localization | အားလုံး ARB (Myanmar first, English fallback)၊ hardcoded string မရှိ |
| Font | မြန်မာ font ကို bundle၊ golden test ကို Linux CI တွင်သာ |
| Location | GPS/lat/lng မရှိ; township သာ |
| Test | widget, golden, integration |

သမိုင်းဝင် သတိပေးချက် (Nexus prototype): tier ကို CSS/visibility နဲ့ ဖျောက်တာ၊ prototype ရဲ့ localStorage logic ကို production ထဲ ကူးတာကို မလုပ်ရ။ **Prototype က UX ရည်ညွှန်းသာ၊ ကုဒ် မဟုတ်။**

### 7.2 Dashboard

- Stack သည် **Flutter Web** (`apps/dashboard`) — D-022။ React/Vite/npm/Playwright မဟုတ်။
- တစ်ဦးတည်း ပိုင်ရှင် မော်ဒယ် ဖြစ်ရင်တောင် role scaffolding ထားပါ။
- ရေးမှုတိုင်း audit: actor, before, after, reason, request ID။
- Dashboard က DB ကို တိုက်ရိုက် မရေးရ။ Admin API ကနေသာ။
- ငွေ/ပမာဏ ပြောင်းတဲ့ လုပ်ဆောင်ချက်တွင် အတည်ပြုချက် ၂ ဆင့်။
- Dashboard ကို internet ပေါ် ဖွင့်ရင် Cloudflare Access / VPN နောက်မှာ ထားပါ။
- မှတ်ချက်: Part 07 တွင် React/Vite လက်ကျန် ရှိနေဆဲဖြစ်သည်။ D-022 ကို `00-INDEX` နှင့် Part 07 တွင် မှတ်တမ်းတင်ရန် လိုအပ်သည်။

**ဤအဆင့် ပြီးစီးရန် စံ:** signed build ရ၊ အဓိက device ၃ မျိုးမှာ run၊ golden test အောင်၊ tier gating test အောင်၊ မြန်မာ/English string အားလုံး ARB ထဲ။

---

## 8. Phase 4 — Security နှင့် Privacy

### 8.1 Threat model (ရိုးရှင်းသော STRIDE)

| အန္တရာယ် | ဥပမာ | ကာကွယ်နည်း |
|---|---|---|
| Spoofing | token ခိုးသုံး | device binding, refresh rotation |
| Tampering | point balance ပြင် | server ledger, constraint |
| Repudiation | admin လုပ်ပြီး ငြင်း | audit log |
| Information leak | township မှ precise location ဆွဲ | no geo column, k≥20 aggregate |
| DoS | feed spam | rate limit, quota |
| Elevation | free user က business action | server-side tier check |

### 8.2 Secret စီမံခန့်ခွဲမှု

- Secret ကို **chat/prompt ထဲ ဘယ်တော့မှ မထည့်ပါ**။ Computer ကို "ဒီ key ကို env ကနေ ဖတ်ပါ" လို့ ခိုင်းပါ။
- `NEXUS_*` env သို့မဟုတ် `/etc/nexus/*.env` (mode 0600)။ Required secret မရှိရင် service boot မလုပ်ရ။ Default မထားရ။
- `.env` ကို repo ထဲ မထည့်၊ `.gitignore` စစ်။ CI secret masking ဖွင့်။ Debug လုပ်တဲ့အခါတောင် token မပရင့်။
- Key rotation ကို runbook ထဲ ရေး။
- Secret ပေါက်ကြားရင် ရပ်၊ ထပ်မပြ၊ ပေါက်ကြားလမ်းကြောင်းကို report လုပ်။

### 8.3 PII အနည်းဆုံး ထားခြင်း

- Identity core: OAuth subject + display name + township။
- Email ကို hash လုပ်; ဖုန်းနံပါတ် မသိမ်း; display name က nickname သာ။
- Analytics တွင် content မပါရ; သေးငယ်တဲ့ aggregate (ဥပမာ ၂၀ ဦးအောက်) ကို ဖျောက်။
- ဖျက်ရန် တောင်းဆိုမှုကို သတ်မှတ်ထားတဲ့ ကာလအတွင်း ဆောင်ရွက်၊ သက်သေ သိမ်း။
- Dating ဒေတာကို social report နှင့် join မလုပ်ရ။

### 8.4 Content နှင့် moderation

- အပ်လုဒ်တိုင်း hash match → classifier → လူစစ် queue။
- တားမြစ်ထားတဲ့ content ကို quarantine၊ အသုံးပြုသူကို အသိပေး၊ ဥပဒေအရ တာဝန်ရှိသူကို အစီရင်ခံ။ **မြန်မာ ဥပဒေ တာဝန်: `[TBD-BLOCKER]` (G7/G8)**
- အသက် ၁၈ နှစ်အောက် ဝင်ခွင့်မရတဲ့ ဝန်ဆောင်မှုကို server gate နဲ့ ကာကွယ်။
- Report → action SLA ကို စာရွက်ပေါ်မှာ သတ်မှတ်။

### 8.5 ဖြစ်ရပ် တုံ့ပြန်မှု (incident response)

1. ဖော်ထုတ်: alert / အသုံးပြုသူ report
2. ခွဲခြား: ဘယ်ဒေတာ၊ ဘယ်သူ၊ ဘယ်လောက်
3. ထိန်းချုပ်: token revoke, feature off, account lock
4. ရှင်းလင်း: patch, restore
5. အသိပေး: ဥပဒေ/store SLA အတွင်း
6. သင်ခန်းစာ: postmortem ၅ ရက်အတွင်း

Runbook: Part 10 — RB-15 (security incident), RB-16 (account deletion), RB-17 (CSAM)။

**ဤအဆင့် ပြီးစီးရန် စံ:** threat model ရ၊ secret scan အောင်၊ dependency scan အောင်၊ pentest ရက်ချိန်းရပြီး၊ privacy policy နှင့် terms ထုတ်ဝေပြီး။ ဥပဒေအကြံပေး/DPA owner က `[TBD-BLOCKER]` ဖြစ်နေစဉ် G7/G8 ကို မဖြတ်ရ။

---

## 9. Phase 5 — Infrastructure နှင့် CI/CD

### 9.1 Environment စည်းမျဉ်း

| ပတ်ဝန်းကျင် | ဒေတာ | Deploy ခွင့် |
|---|---|---|
| Local | အတုအယောင် | developer |
| CI | ယာယီ | automation |
| Staging | အတုအယောင် (production ဒေတာ မရ) | release manager |
| Production | အစစ် | အတည်ပြုထားသူ |

- Staging က production နဲ့ **တူညီတဲ့ image digest** ကို run ရ။
- Production ကို API/dashboard/migration ကလွဲပြီး တိုက်ရိုက် မရေးရ။
- Backup မရှိဘဲ ဖျက်တဲ့ အလုပ် မလုပ်ရ။

### 9.2 CI/CD အနည်းဆုံး လိုအပ်ချက်

1. `ci.yml` — lint, unit, integration, race, secret scan, generated-code diff
2. `release.yml` — image build, size gate, registry push
3. `mobile-release.yml` — tag မှ signed AAB
4. Deploy — blue/green (D-016)၊ health check အောင်မှ traffic လွှဲ
5. Rollback — အရင် digest ကို ပြန်လွှဲ၊ ၁၀ မိနစ်အတွင်း

**Commands (AGENTS.md §6.7 အတိုင်း):**

```bash
# repo root
bash scripts/preflight.sh
(cd backend && gofmt -l . && go vet ./... && go test ./... -race -count=1)
(cd apps/mobile && flutter analyze --fatal-infos && flutter test)
(cd apps/dashboard && flutter analyze --fatal-infos && flutter test)
bash scripts/check-generated.sh
```

Flutter release build:

```bash
cd apps/mobile
flutter build appbundle --release --flavor prod \
  --build-name=1.0.0 --build-number=<n> \
  --dart-define=API_URL=https://api.nexus.mm/graphql
```

Dashboard (Flutter Web):

```bash
cd apps/dashboard
flutter build web --release --base-href=/admin/ \
  --dart-define=ADMIN_API_URL=https://admin.nexus.mm/graphql
```

**မလုပ်ရ:** `npm`, React app, Playwright (D-022)။ Script မရှိရင် Phase 0 blocker အဖြစ် မှတ်ပါ — output ကို ခန့်မှန်း မရေးပါ။

### 9.3 Observability

| အလွှာ | အနည်းဆုံး |
|---|---|
| Uptime | external check ၁ မိနစ် |
| Metric | request rate, error rate, p95, CPU/RAM/disk, DB connection |
| Log | structured JSON, request ID |
| Trace | slow query / slow endpoint |
| Alert | SLO ချိုးရင် page၊ ၅ မိနစ်အတွင်း တုံ့ပြန် |
| Dashboard | business + system တစ်မျက်နှာတည်း |

Alert တိုင်းတွင် runbook ရှိရမည်။ Alert အသစ် ထည့်တိုင်း runbook မပါရင် မထည့်ရ။

### 9.4 Website/app ထုတ်ဝေခြင်း — Nexus တွင် အသုံးမဝင်

မူရင်းစာအုပ်တွင် `pplx.app` သို့မဟုတ် Vercel ဖြင့် web app ထုတ်ဝေနည်းကို ဖော်ပြသည်။ **Nexus အတွက် ဤအပိုင်းသည် N/A** — Nexus သည် Android app + ကိုယ်ပိုင် VPS/Nginx/Cloudflare + R2 ဖြစ်သည်။ Mobile app store build, signing, push, backup, compliance တို့ကို pplx.app/Vercel က အစားထိုးမရ။

နောက်ပိုင်း web surface တစ်ခု ထည့်လျှင်သာ ဤအပိုင်းကို ပြန်ဖွင့်ပါ။

**ဤအဆင့် ပြီးစီးရန် စံ:** staging မှာ prod digest deploy အောင်၊ rollback drill လုပ်ပြီး အချိန် မှတ်၊ backup restore drill အောင်၊ alert တစ်ခု တကယ် လက်ခံရကြောင်း စမ်းပြီး။

---

## 10. Phase 6 — QA နှင့် Release gates

### 10.1 စမ်းသပ်မှု ပိရမစ်

| အလွှာ | ဘယ်လောက် | ဘာကို ဖမ်းမလဲ |
|---|---|---|
| Unit | အများဆုံး | logic, pricing, permission |
| Integration | အလယ် | DB, transaction, queue |
| Contract | အလယ် | schema vs client |
| E2E | နည်း | အဓိက user journey ၅–၁၀ |
| Manual | gate တိုင်း | UX, device, network edge |

### 10.2 RED → GREEN စည်းကမ်း

Bug တစ်ခုကို ပြင်တိုင်း—

1. ပျက်နေတဲ့ test တစ်ခု အရင် ရေးပါ (RED)၊ output ကို သိမ်းပါ။
2. ပြင်ပါ။
3. test အောင် (GREEN)၊ output ကို သိမ်းပါ။
4. နှစ်ခုလုံးကို evidence ထဲ ထည့်ပါ။

ဤသည်က "ပြင်ပြီး" ဆိုတာ ဟုတ်မဟုတ် ကို ပြနိုင်တဲ့ တစ်ခုတည်းသော နည်းလမ်းဖြစ်သည်။

### 10.3 Gate တစ်ခုစီမှာ စစ်ရမည့်အချက်

- **Function:** အဓိက journey အားလုံး အောင်
- **Security:** auth bypass, IDOR, rate limit, secret scan
- **Performance:** p95 သတ်မှတ်ချက် အတွင်း
- **Accessibility:** screen reader, contrast, touch target
- **Localization:** မြန်မာ/English အပြည့်၊ truncation မရှိ
- **Recovery:** backup restore, rollback
- **Store:** data safety form နှင့် ကုဒ် ကိုက်

### 10.4 Evidence ဖိုင် ပုံစံ

`docs/production-guide/evidence/<item-id>.md` ထဲ—

```markdown
# <item-id>

- item / PR:
- commit: <sha>
- ci_run: <url>
- artifact: <sha256>
- commands: <copy-paste>
- output: <raw, secret masked>
- tests added:
- screenshots: <path, device>
- rollback: <one paragraph>
- docs updated:
- date: <ISO 8601>
```

**ဤအဆင့် ပြီးစီးရန် စံ:** gate တိုင်းအတွက် evidence ဖိုင် ရှိ၊ CI green၊ ကျန်ရှိတဲ့ known issue ကို ရေးထားပြီး လက်ခံနိုင်တဲ့ ဆုံးဖြတ်ချက် ရှိ။

---

## 11. Phase 7 — Play Store လွှင့်တင်ခြင်း

Nexus သည် **Android-only** ဖြစ်သည်။ iOS ကို owner ပြန်ဖွင့်မချင်း မလုပ်ရ။

### 11.1 Google Play

| အဆင့် | လိုအပ်ချက် |
|---|---|
| Developer account | identity verification ပြီး |
| App record | `applicationId` ကို ပထမ upload မတင်ခင် သေချာ (နောက်ပြောင်းလို့မရ) |
| Closed testing | tester ၁၂ ဦး၊ ၁၄ ရက် ဆက်တိုက် — **လက်ရှိ စည်းမျဉ်းကို ထပ်စစ်ပါ** |
| Data safety | ကုဒ်နှင့် တကယ် ကိုက်ရမယ် |
| Content rating | အမှန် ဖြည့် |
| Signing | upload key + Play App Signing; upload cert SHA-256 ကို စစ်ပါ |
| Rollout | 5% → 20% → 50% → 100%၊ crash စောင့်ကြည့် |
| Billing | digital goods အတွက် Play Billing လိုအပ် (D-021) |

### 11.2 Apple App Store — N/A

iOS သည် လက်ရှိ non-goal ဖြစ်သည် (AGENTS.md §14)။ ဤအပိုင်းကို **N/A** ဟု မှတ်ပြီး iOS ပြန်ဖွင့်မှသာ သက်ဝင်စေရန်။

### 11.3 လွှင့်တင်မီ ကာလ

Nexus ၏ canonical countdown သည် Part 15 ရဲ့ **T−21** ဖြစ်သည်။ (မူရင်းစာအုပ်က T−14 ကို ဖော်ပြသည်။)

| ရက် | အလုပ် |
|---|---|
| T−21 | code freeze စတင်၊ G7 စစ် |
| T−14 | store asset အားလုံး အသင့် |
| T−10 | data safety/rating form ပြီး |
| T−7 | staged rollout plan၊ support macro |
| T−3 | backup + restore စမ်း၊ on-call သတ်မှတ် |
| T−1 | go/no-go စာရွက် လက်မှတ် |
| T−0 | လွှင့်၊ alert စောင့်၊ ၂ နာရီတစ်ခါ စစ် |

**ဤအဆင့် ပြီးစီးရန် စံ:** D-021 ပိတ်ပြီး၊ app က store မှာ live၊ rollout 100% ရောက်၊ crash-free သတ်မှတ်ချက် အတွင်း၊ support channel ဖွင့်ပြီး၊ store review မှာ ပြဿနာ မရှိ။ D-021 မပိတ်သေးရင် G8 ကို **NO-GO** ဟု သတ်မှတ်ရမည်။

---

## 12. Phase 8 — လွှင့်တင်ပြီးနောက် လည်ပတ်ခြင်း

### 12.1 SLO

Nexus တွင် **release target** နှင့် **ပထမနှစ် floor** ကို ခွဲထားသည်။ Canonical ကို Part 13/AGENTS.md မှ ယူသည်။

| Metric | Release target (canonical) | ပထမနှစ် floor (မူရင်းစာအုပ်) |
|---|---|---|
| API p95 | ≤ 300 ms | < 400 ms |
| Crash-free sessions | ≥ 99.8% | > 99.0% |
| Availability | SLO ကို Part 10 တွင် သတ်မှတ် | 99.5% |
| Cached first feed render | ≤ 500 ms | — |
| Cold / warm startup | ≤ 2.5 s / ≤ 1.2 s | — |
| Scroll | 60 FPS target | — |
| Thumbnail | ≤ 1 s | — |
| Chat local send feedback | ≤ 100 ms | — |
| Duplicate messages after retry | 0 | — |
| Payment reconciliation | နေ့စဉ် 100% | နေ့စဉ် 100% |
| Report response | ၂၄ နာရီအတွင်း | ၂၄ နာရီအတွင်း |

Floor သည် အနိမ့်ဆုံး လက်ခံနိုင်တဲ့ အဆင့်သာ။ Release ကို floor နဲ့ မဖြတ်ရ။

### 12.2 Alert နှင့် runbook

Part 10 တွင် A01–A30 နှင့် RB-01–RB-24 ရှိသည်။ Alert တိုင်းတွင် **ဘယ်သူ၊ ဘယ်လို စစ်၊ ဘယ်လို ပြန်** ရှိရမည်။ Alert အသစ် ထည့်တိုင်း runbook မပါရင် မထည့်ရ။

### 12.3 လစဉ် လုပ်စရာ

1. Cost review (infra, credit `[TBD-LATER]`, store fee)
2. Security patch + dependency update
3. Backup restore drill
4. Access review
5. Reconciliation (ledger vs voucher/bank/PSP)
6. Incident postmortem ပြန်ဖတ်
7. Capacity trigger စစ် (MAU, DB size, p95)
8. Store review ပြန်ဖတ်

### 12.4 Capacity trigger

D-016 အရ တစ် VPS ပေါ် blue/green နှင့် Postgres တူတူ ထားသည်။ **MAU ၅၀,၀၀၀ ကျော်ရင် သို့မဟုတ် single-point-of-failure review ရှိရင်** ခွဲထားဖို့ ပြန်စဉ်းစားရမည်။

**ဤအဆင့် ပြီးစီးရန် စံ:** SLO ၃၀ ရက် ဆက်တိုက် ပြည့်မီ၊ alert တိုင်းတွင် runbook ရှိ၊ လစဉ် ops calendar လည်ပတ်ပြီး၊ backup restore drill နှစ်ကြိမ် အောင်ပြီး။

---

# အပိုင်း C — Perplexity ကို ခိုင်းနည်း

## 13. Session, brief နှင့် prompt ပုံစံများ

### 13.1 Session စီမံခန့်ခွဲမှု

| စည်းမျဉ်း | အကြောင်းရင်း |
|---|---|
| အလုပ်တစ်ခု = session တစ်ခု | context မရှုပ်ရ၊ credit မကုန်ရ |
| session အစမှာ context pack ထည့် | ထပ်ခါထပ်ခါ ရှင်းပြရတာ လျော့ |
| session အဆုံးမှာ handoff note တောင်း | နောက် session က ဆက်လုပ်နိုင် |
| ရှည်လွန်းရင် အပိုင်းခွဲ | မှားယွင်းမှု လျော့၊ ပြန်စစ်ရလွယ် |
| ဖြစ်ရပ်တစ်ခုကို session တစ်ခုတည်းမှာသာ ထားပါ | ရှာရလွယ်၊ audit လုပ်ရလွယ် |

**Context pack** ထဲ ထည့်ရန်—

1. စီမံကိန်း တစ်ပိုဒ် (Nexus — မြန်မာ social + business, tier ၂ ခု)
2. လက်ရှိ အခြေအနေ (branch, ပြီးသွားတာ, ပိတ်နေတာ)
3. ဒီ session ရဲ့ ရည်မှန်းချက် တစ်ကြောင်း
4. မပြောင်းရတဲ့ စည်းမျဉ်း (INV-01…12, S-01…08)
5. သက်ဆိုင်ရာ ဖိုင်/ဖိုဒါ လမ်းကြောင်း
6. "ဘာကို မလုပ်ရ" စာရင်း

### 13.2 Brief ရဲ့ အပိုင်း ၆ ခု

1. **Goal** — ဘာကို ရမလဲ (တိုင်းတာနိုင်တဲ့ ပုံစံ)
2. **Scope** — ဘာပါ၊ ဘာမပါ
3. **Constraints** — stack, version, စည်းမျဉ်း, ဖိုင်တည်နေရာ
4. **Acceptance tests** — ဘယ် test အောင်ရမလဲ
5. **Evidence** — ဘယ်သက်သေ ပြရမလဲ
6. **Stop conditions** — ဘယ်အခြေအနေမှာ ရပ်ပြီး မေးရမလဲ

### 13.3 Prompt ပုံစံများ

**က) စီမံကိန်း စတင်ခြင်း**

```text
ဒီ session က Nexus ရဲ့ Phase [n] အတွက်။
ပထမ ဒီ repo ကို ဖတ်ပါ: AGENTS.md, docs/production-guide/00-INDEX.md,
docs/production-guide/[သက်ဆိုင်ရာ].md။
ပြီးရင် အောက်ပါအတိုင်း ပြန်ပေးပါ — ကုဒ် မရေးပါနဲ့:
1) သင်နားလည်တဲ့ ရည်မှန်းချက် ၃ ကြောင်း
2) အန္တရာယ်/မသေချာမှု ၅ ခု
3) အဆင့် ၅ ဆင့် နဲ့ တစ်ဆင့်စီရဲ့ သက်သေ
4) မေးခွန်း (ရှိရင်) — အများဆုံး ၃ ခု
ပြီးမှ ကျွန်တော် အတည်ပြုမယ်။
```

**ခ) Database အလုပ်**

```text
Nexus schema ကို ချုပ်မယ်။ ပေးရန်: DDL အပြည့်၊ constraint/index/RLS၊
migration အစီအစဉ် (012 မှ စ)၊ စမ်းသပ် SQL ၁၀ ခု (အောင်/ပျက် case)။
စည်းမျဉ်း: forward-only၊ geo column မရှိ၊ ငွေ bigint၊ UUIDv7။
ဖိုင်တွေကို backend/migrations/ ထဲမှာ နံပါတ်စဉ်နဲ့ ရေးပါ။
ပြီးရင် ဘာကြောင့် ဒီလို ရွေးချယ်တာလဲ ဆိုတာ ၅ ကြောင်း ရှင်းပါ။
```

**ဂ) Feature တစ်ခု**

```text
Goal: [တိကျတဲ့ ရလဒ်]
Scope in: [ဖိုင်/အလွှာ]
Scope out: [မထိရ]
Constraints: [stack/version/စည်းမျဉ်း]
Acceptance: [test အမည်များ]
Evidence: diff, test output, CI run, screenshot
အလုပ်လုပ်ပုံ: ပထမ ပျက်နေတဲ့ test ရေး (RED)၊ ပြီးမှ ကုဒ်ပြင် (GREEN)။
တစ်ကြိမ်ကို ဖိုင် ၅ ခုထက် မကျော်ပါ။ ကျော်ရင် ရပ်ပြီး မေးပါ။
```

**ဃ) Bug ပြင်ခြင်း (log ပါ)**

```text
ဒီ failure log ကို ဖတ်ပါ: [log]
၁) အမြစ်အကြောင်း တစ်ကြောင်း
၂) ဘယ်ဖိုင်/လိုင်း
၃) အနည်းဆုံး ပြင်ချက်
၄) ဒီ bug ကို ဖမ်းမယ့် test
ပြီးမှ ပြင်ပါ။ မသေချာရင် ခန့်မှန်းမပြင်ဘဲ မေးပါ။
```

**င) Review**

```text
ဒီ diff ကို review လုပ်ပါ။ ရှာရန်:
- INV-01…12 / S-01…08 ချိုးဖောက်မှု
- secret/PII ပါဝင်မှု
- transaction/idempotency လွတ်မှု
- error handling နဲ့ rollback
- test လုံလောက်မှု
ပြီးရင် blocker / should-fix / nit ဆိုပြီး ၃ မျိုး ခွဲပါ။
```

**စ) Release gate**

```text
G[n] အတွက် သက်သေ စုမယ်။ ဒီစာရင်းကို ဇယားနဲ့ ပြန်ပေးပါ:
အချက် | လိုအပ်ချက် | လက်ရှိ | သက်သေ | ကွာဟချက်
အားလုံး ပြည့်မီမှ "GO" လို့ ပြောပါ။ တစ်ခုတောင် မပြည့်ရင် "NO-GO" နဲ့
ဘာလိုအပ်လဲ ရေးပါ။ ခန့်မှန်းချက်နဲ့ မဖြည့်ပါနဲ့။
```

### 13.4 ခိုင်းတဲ့အခါ လိုက်နာရမည့် စည်းကမ်း ၁၀ ချက်

1. အလုပ်ကြီးကို "အရင် plan ဆွဲပါ" လို့ ခိုင်း။
2. တစ်ကြိမ်ကို ပြောင်းလဲမှု သေးသေး ထားခိုင်း။
3. "diff ပြ" လို့ ခိုင်း၊ "ဖိုင်တစ်ခုလုံး ပြန်ရေး" မခိုင်း။
4. Command တိုင်းကို run ပြီး output တောင်း။
5. "မသေချာရင် မေးပါ" ကို brief တိုင်းမှာ ထည့်။
6. Version ကို pin လုပ်ပြီး၊ "နောက်ဆုံး version" လို့ မခိုင်း။
7. Repo က စာရွက်စာတမ်းနဲ့ ကွဲရင် **repo ကို ယုံ**၊ ကွာဟချက်ကို report လုပ်ခိုင်း။
8. Secret ကို prompt ထဲ မထည့်။
9. သက်သေ မပါရင် "ပြီးပြီ" ကို လက်မခံ။
10. ဆုံးဖြတ်ချက် ပြောင်းခိုင်းရင် အကြောင်းရင်း ရေးခိုင်း။

---

## 14. Connector, Skill, Automation နှင့် သက်သေစနစ်

### 14.1 Connector များ

| Connector | အသုံးဝင်ပုံ | Nexus တွင် အခြေအနေ |
|---|---|---|
| GitHub | branch, PR, CI run ဖတ်တာ | မဖြစ်မနေ; write scope ကန့်သတ် |
| Linear | issue → branch → PR | `[TBD-LATER]` — အသုံးပြု/မပြု |
| Slack | release အသိပေး၊ incident channel | `[TBD-LATER]` |
| Notion | spec, runbook | `[TBD-LATER]` — source of truth မရှုပ်ရ |
| Vercel | web app deploy | **N/A** — Nexus က VPS |
| Snowflake/Databricks | analytics | **N/A** — လက်ရှိ မရှိ |

Enterprise တွင် admin က connector ကို ဗဟိုက ထိန်းချုပ်သည်။ Nexus က တစ်ဦးတည်းဖြစ်သဖြင့် **least privilege** ကို ကိုယ်တိုင် ကျင့်သုံးပါ။

### 14.2 Skill နှင့် Plugin

- သင့် stack အတွက် `SKILL.md` ရေးပြီး ထပ်ခါထပ်ခါ လုပ်တဲ့ အလုပ်ကို skill ဖြစ်စေ။
- Skill ထဲမှာ invariant နဲ့ review checklist ကို ထည့်ထားရင် output က ပိုတည်ငြိမ်တယ်။
- Plugin/skill limit ကိန်းဂဏန်းများ (skill အရေအတွက်၊ ဖိုင်အရေအတွက်၊ MB၊ MCP အရေအတွက်) ကို **ဤစာအုပ်တွင် မခန့်မှန်းပါ** — Help Center တွင် စစ်ပါ။ `[TBD-LATER]`

### 14.3 Automation

ထပ်ခါထပ်ခါ လုပ်ရတဲ့ အလုပ်ကို အချိန်ဇယား/trigger နဲ့ ခိုင်းနိုင်တယ်။ ဥပမာ—

- နေ့စဉ် မနက်: CI failure စစ်ပြီး အကျဉ်းချုပ်
- အပတ်စဉ်: open PR စာရင်း + review လိုအပ်
- လစဉ်: cost/usage report + dependency update PR
- Release မတိုင်မီ: gate checklist ဖြည့်

Automation တိုင်းတွင် **output ကို ဘယ်သူ ဖတ်မလဲ** နှင့် **မှားရင် ဘယ်လို ရပ်မလဲ** ကို သတ်မှတ်ပါ။

### 14.4 သက်သေ စနစ်

| သက်သေ | လက်ခံ | မလက်ခံ |
|---|---|---|
| Code | merge commit + PR | "ရေးပြီးပါပြီ" |
| Test | CI run URL + SHA | local screenshot |
| UI | screenshot + device + SHA | screenshot သီးသန့် |
| Deploy | digest + health check | "deploy လုပ်ပြီး" |
| Security | scan report + ticket | "စစ်ပြီး" |

---

## 15. Enterprise governance နှင့် ဒေတာထိန်းချုပ်မှု

**အခြေအနေ: N/A (လက်ရှိ)** — Nexus သည် တစ်ဦးတည်း owner ဖြစ်ပြီး Perplexity plan က `[TBD-SOON]` ဖြစ်သည်။ Enterprise မဟုတ်ရင် ဤအပိုင်းကို မလိုအပ်ပါ။ Enterprise ဖြစ်လာရင် အောက်ပါအတိုင်း ကျင့်သုံးပါ။

### 15.1 Seat နှင့် role

| Role | ဘယ်သူ | ဘာရနိုင် |
|---|---|---|
| Owner | ပိုင်ရှင် | billing, plan, org settings |
| Admin | IT/lead | seat, connector, retention, audit |
| Builder | dev | Computer, Projects, repo connector |
| Reviewer | QA/lead | read, review, gate sign-off |
| Viewer | stakeholder | Projects read only |

### 15.2 ဒေတာ ကာကွယ်မှု

| ထိန်းချုပ်ချက် | လိုအပ်ချက် |
|---|---|
| လေ့ကျင့်မှု မသုံး | မဖြစ်မနေ |
| SSO | အဖွဲ့ ၂ ဦးအထက် |
| SCIM | `[TBD-LATER]` |
| Audit log | `[TBD-LATER]` |
| Custom retention | `[TBD-LATER]` |

**အရေးကြီး:** session ဖိုင်များကို အချိန်ကန့်သတ်ထားသည်။ **အရေးကြီးတဲ့ spec/DDL ကို session ဖိုင်အပေါ် မမှီခိုပါနှင့်** — repo ထဲ commit လုပ်ပါ။

### 15.3 လစဉ် governance အလုပ် (Enterprise ဖြစ်မှ)

1. Audit log ပြန်ဖတ်
2. Seat နှင့် role ပြန်စစ်
3. Connector scope ပြန်စစ်
4. Retention setting စစ်
5. Credit pool အသုံး အကျဉ်းချုပ်
6. Published site visibility စစ်
7. Offboarding

### 15.4 ဒေတာ အမျိုးအစား ခွဲခြားမှု

| အမျိုးအစား | ဥပမာ | ဘယ် plan |
|---|---|---|
| Public | marketing copy | အားလုံး |
| Internal | spec, roadmap | Pro/Max ကိုယ်ပိုင်၊ Enterprise မှာ shared |
| Confidential | Nexus PII, revenue, chat, dating | Enterprise သာ |
| Restricted | secret, signing key, payment credential | **Computer ဆီ ဘယ်တော့မှ မပို့** |

---

## 16. Credit နှင့် ကုန်ကျစရိတ် စီမံခန့်ခွဲခြင်း

### 16.1 Credit ဘယ်လို ကုန်သလဲ

- Credit က **Computer task** အတွက်သာ ကုန်တယ်။ သာမန် Search/Ask က မကုန်ဘူး။
- Task ရဲ့ ရှုပ်ထွေးမှုအလိုက် ကုန်ကျမှု ကွာတယ်။ အတိအကျ ကြိုတွက်လို့ မရပါ။
- Credit ကုန်ရင် task က ရပ်တန့်တယ်၊ ဖျက်မပစ်ဘူး။ ပြန်ဖွင့်ပြီး ဆက်နိုင်တယ်။
- သင့် usage ကို account usage စာမျက်နှာတွင် စစ်နိုင်တယ်။ **သင့် plan ရဲ့ တန်ဖိုးများ: `[TBD-LATER]`**

### 16.2 ကုန်ကျမှု လျှော့နည်း

| နည်း | သက်သာမှု |
|---|---|
| အလုပ်ကြီးကို plan-first | မှားတဲ့ လမ်းကြောင်း မလျှောက် |
| ဖိုင်တိကျစွာ ညွှန်း | repo တစ်ခုလုံး ဖတ်တာ လျော့ |
| တစ်ကြိမ်ကို ပြောင်းလဲမှု သေး | ပြန်လုပ်ရတာ လျော့ |
| Output ကို ဖိုင်/artifact အဖြစ် သိမ်း | ထပ်ရှာရတာ လျော့ |
| Fact အတွက် Search သုံး | Computer မလိုအပ် |
| Session ကို ရှည်လွန်းအောင် မထား | context ထပ်ဖတ်တာ လျော့ |
| Credit cap သတ်မှတ် | မမျှော်လင့်တဲ့ ကုန်ကျမှု မဖြစ် |

### 16.3 Budget ပုံစံ

| အလုပ် | အကြံပြုချက် |
|---|---|
| သုတေသန/plan | session အနည်းငယ်၊ ရလဒ် ဖိုင်အဖြစ် |
| Build တစ် sprint | session ၅–၁၀၊ တစ်ခုစီ တိကျ |
| Testing/QA | session ၂–၃၊ output စုစည်း |
| Launch week | အမြင့်ဆုံး၊ ဒါပေမယ့် automate လုပ်ထား |

Session အရေအတွက်များသည် အကြံပြုချက်သာ။ Credit ကိန်းဂဏန်း `[TBD-LATER]`။

---

# အပိုင်း D — ကိရိယာများ

## 17. အန္တရာယ်စာရင်း နှင့် ရှောင်ရမည့်အလွဲများ

### 17.1 Nexus ထိပ်တန်း အန္တရာယ် ၁၀

| # | အန္တရာယ် | ကာကွယ်နည်း |
|---|---|---|
| 1 | D-021 — store billing မပိတ်သေး (launch ပိတ်) | ဆုံးဖြတ်ချက် ပိတ်ပြီး adapter/CTA ကို ကိုက်ညီအောင် လုပ် |
| 2 | တရားမဝင် content အပ်လုဒ် (CSAM အပါ) | hash + classifier + လူစစ် + escalation; ဥပဒေတာဝန် `[TBD-BLOCKER]` |
| 3 | ငွေ/points ledger လွဲမှား | double-entry, idempotency, reconciliation |
| 4 | အသက်မပြည့်သူ Dating ဝင်ရောက် | server gate, report category, suspend |
| 5 | အကောင့် မျှဝေသုံး / migration abuse | device binding, 30-day limit |
| 6 | တည်နေရာ ပြန်ဖော်ထုတ် | coordinate မရှိ, k≥20 aggregate |
| 7 | ဆာဗာ တစ်ခုတည်း ပျက် (D-016) | backup, restore drill, upgrade trigger |
| 8 | Store ပယ်ချ (data safety မကိုက်) | form နှင့် ကုဒ် ကိုက်အောင် စစ် |
| 9 | မြန်မာ font/localization ပြဿနာ | Linux CI golden, device review |
| 10 | Key/secret ပေါက်ကြား | secret scan, least privilege, rotation |

**ထပ်ဆောင်း:** single-owner bus factor (runbook နှင့် handoff မှတ်တမ်း)၊ ငွေပေးချေမှု အငြင်းပွား (receipt, voucher audit, dual control)၊ အားနည်းသော Myanmar network (offline-first, retry)။

### 17.2 ရှောင်ရမည့် အလွဲ ၁၂ ချက်

1. Computer ကို "app တစ်ခုလုံး ရေးပါ" လို့ တစ်ကြိမ်တည်း ခိုင်းတာ
2. Test မရှိဘဲ "ပြီးပြီ" လို့ လက်ခံတာ
3. Local မှာ အောင်တာကို သက်သေ အနေနဲ့ သုံးတာ
4. Secret ကို prompt/screenshot ထဲ ထည့်တာ
5. Prototype ကုဒ်ကို production ထဲ ကူးတာ
6. Tier/permission ကို client မှာ ဆုံးဖြတ်တာ
7. Migration ကို ပြီးမှ ပြင်တာ
8. Backup မစမ်းဘဲ "ရှိတယ်" လို့ ယူဆတာ
9. Monitor/alert မရှိဘဲ launch လုပ်တာ
10. Store form ကို ကုဒ်နဲ့ မကိုက်ဘဲ ဖြည့်တာ
11. Credit ကို မတိုင်းဘဲ အလုပ်ကြီး စတာ
12. Connector/secret scope ကျယ်ကျယ် ပေးတာ

---

## 18. Checklist များ

### 18.1 ပထမနေ့

- [ ] Plan နှင့် credit ကို စစ် (`[TBD-SOON]` ဖြည့်)
- [ ] Repo, branch protection, CI အခြေခံ ဖွင့်
- [ ] `AGENTS.md` ရှိကြောင်း စစ် (ရှိပြီး)
- [ ] Brief/non-goals ကို ရှိပြီးဖိုင်နှင့် ချိတ်
- [ ] Invariant စာရင်း (INV-01…12) ချုပ်
- [ ] Secret သိမ်းနည်း သတ်မှတ်
- [ ] Environment matrix ရေး
- [ ] Gate G0 စတင်

### 18.2 Sprint တစ်ခု

- [ ] Sprint brief (၆ အပိုင်း)
- [ ] ပထမ test (RED)
- [ ] ကုဒ် + test (GREEN)
- [ ] CI green
- [ ] Evidence ဖိုင်
- [ ] Rollback note
- [ ] Doc update
- [ ] Gate သက်သေ

### 18.3 လွှင့်တင်မီ

- [ ] G0–G8 အားလုံး ဖြတ်
- [ ] Pentest + remediation
- [ ] Privacy policy, terms, DPA (`[TBD-BLOCKER]` owner)
- [ ] Backup restore drill
- [ ] Rollback drill
- [ ] On-call + runbook
- [ ] Store asset + data safety
- [ ] D-021 ပိတ်ပြီး
- [ ] Go/no-go လက်မှတ်

### 18.4 ပထမ ၇ ရက် အစီအစဉ်

**အခြေအနေ:** ရက် ၄–၅ သည် source (`backend/`, `apps/`, `contracts/`) ထည့်ပြီးမှ run နိုင်သည်။ Source မရှိသေးရင် ထိုရက်များကို "source ထည့်ပြီးမှ run နိုင်" ဟု evidence ထဲ မှတ်ပြီး၊ ရက် ၆–၇ ကို ဆက်လုပ်ပါ။

| ရက် | ရလဒ် | Gate |
|---|---|---|
| ၁ | brief, personas, non-goals | G0 စတင် |
| ၂ | invariants, decisions (D-022 ထည့်), risks | G0 |
| ၃ | architecture ပုံ, environment matrix, version matrix | G0 |
| ၄ | DDL + migration (012+) — **source ထည့်ပြီးမှ run နိုင်** | G0 |
| ၅ | baseline: preflight, go test, flutter analyze/test — **source ထည့်ပြီးမှ run နိုင်** | G0 |
| ၆ | feature inventory + prototype→Flutter mapping | G0 |
| ၇ | `evidence/phase0-baseline.md` + gate review | G0 |

### 18.5 အပတ်စဉ်

- [ ] CI failure စစ်
- [ ] Open PR review
- [ ] Dependency/security patch
- [ ] Cost/credit usage
- [ ] Incident/postmortem
- [ ] Backup status

---

## 19. နောက်ဆက်တွဲ ပုံစံများ

### 19.1 Sprint brief ပုံစံ

```markdown
# Sprint <n> — <အမည်>

## Goal
<တိုင်းတာနိုင်တဲ့ ရလဒ် ၁ ကြောင်း>

## Scope in
- <ဖိုင်/အလွှာ/feature>

## Scope out
- <မထိရ>

## Constraints
- Stack/version: <...>
- Invariants: <INV-xx>
- ဖိုင်တည်နေရာ: <...>

## Acceptance tests
- [ ] <test အမည်> — <ဘာကို စစ်>

## Evidence
- commit SHA, CI run, test output, screenshot

## Stop conditions
- ဖိုင် ၅ ခုထက် ကျော်
- schema/contract ပြောင်းရ
- secret လိုအပ်
- မသေချာတဲ့ လိုအပ်ချက်
```

### 19.2 Evidence ပုံစံ

```markdown
# <item-id>

- item / PR:
- commit: <sha>
- ci_run: <url>
- artifact: <sha256>
- commands: <copy-paste>
- output: <raw, secret masked>
- tests added:
- screenshots: <path, device>
- rollback: <one paragraph>
- docs updated:
- date: <ISO 8601>
```

### 19.3 Gate စာရွက် နှင့် Gate တစ်ခုစီရဲ့ သက်သေ

| Gate | လိုအပ်ချက် | သက်သေ | ဆုံးဖြတ်ချက် |
|---|---|---|---|
| G0 — Foundations | brief, decisions, baseline | `evidence/phase0-baseline.md`, preflight output, fresh-migrate log, secret scan | GO / NO-GO |
| G1 — Identity | Google+Apple verification, refresh rotation/reuse burn, device bind + migration, onboarding | verification test output, reuse-burn test, 2-device journey | |
| G2 — Social core | posts/media/EXIF, For You/Nearby rules, block/mute, report quarantine | feed SLO test, IDOR test, upload-abuse test | |
| G3 — Chat | offline queue, exactly-once reconnect, WS auth, push, dormancy | idempotency replay, 1,000-socket load test, FCM device test | |
| G4 — Business & money | tier gating, pricing, double-spend, voucher/boost, receipts, reconciliation | ledger invariant test, `-count=50` double-spend, day-1 reconciliation, month-end dry run | |
| G5 — Growth | referral attribution, groups, events, analytics privacy | referral test, k≥20 suppression test, event catalog check | |
| G6 — Dating (flag) | 18+ gate, match rules, openers/dormancy, isolation, staffing | gate tests, config-driven test, moderation coverage, staffing note | |
| G7 — Hardening | pentest, 2× load, DR drill, a11y/localization, alerts/on-call | pentest closure, load report, RTO 2h/RPO 15m drill, a11y report | |
| G8 — Launch | Play approval, rollout, status page, privacy policy, go/no-go | store approval, rollout plan, signed go/no-go, rollback rehearsal | |

### 19.4 ဝေါဟာရ

| ဝေါဟာရ | အဓိပ္ပာယ် |
|---|---|
| BFF | mobile အတွက် တစ်ခုတည်းသော API အလွှာ |
| Invariant | ချိုးဖောက်လို့မရတဲ့ စည်းမျဉ်း (INV-xx) |
| System invariant | ကုဒ်တိုင်းအတွက် စည်းမျဉ်း (S-xx) |
| Outbox | transaction ထဲမှာ event ရေးပြီး နောက်မှ ပို့တဲ့ ပုံစံ |
| RLS | Postgres row-level security |
| Expand/contract | schema ပြောင်းနည်း (အသစ်ထည့် → ဖြည့် → ဖတ်ပြောင်း → အဟောင်းဖျက်) |
| Idempotency key | တူတူ request ကို တစ်ကြိမ်သာ သက်ရောက်စေ |
| SLO | ဝန်ဆောင်မှု အရည်အသွေး ရည်မှန်းချက် |
| Gate | နောက်အဆင့် မတက်ခင် ဖြတ်ရမည့် စစ်ဆေးမှု |
| D-021 | Store points purchase policy — open |
| D-022 | Dashboard = Flutter Web |

### 19.5 မူရင်းမှ ပြောင်းလဲမှု အနှစ်ချုပ်

| မူရင်း | ဤစာအုပ်တွင် | အကြောင်းရင်း |
|---|---|---|
| နမူနာ project အဖြစ် Nexus | Target project အဖြစ် Nexus; သမိုင်းဝင် ရည်ညွှန်းသာ ချန် | အသုံးပြုသူ အတည်ပြု |
| Plan ကိန်းဂဏန်း ဇယား | `[TBD-LATER]` + Help Center ညွှန် | ခန့်မှန်း မရ |
| Invariant ၁၀ | INV-01…12 (AGENTS.md) | Canonical |
| Gate themes G0–G8 | Part 13 ရဲ့ G0–G8 + Phase→Gate mapping | Gate ၂ စနစ် မထားရ |
| `docs/00-BRIEF.md` စု | ရှိပြီးဖိုင် နှင့် map | Doc နှစ်စုံ မဖြစ်ရ |
| Migration 001…n | 012+ | `schema_version = 11` |
| pplx.app/Vercel | N/A (VPS/Nginx/Cloudflare) | Android + ကိုယ်ပိုင် infra |
| Apple section | N/A | Android-only |
| SLO 99.5%/400ms/99.0% | Release target 99.8%/300ms + first-year floor | Canonical |
| T−14 | T−21 | Part 15 |
| Dashboard generic | Flutter Web (D-022) | Owner directive |
| "G9" | မရှိ | Canonical G0–G8 |

### 19.6 TBD registry

အမျိုးအစား အဓိပ္ပာယ်:

- `[TBD-BLOCKER]` — လက်ရှိ gate ကို ပိတ်ထားသည်; မဖြေမချင်း ဆက်မလုပ်ရ။
- `[TBD-SOON]` — နောက် phase ၁–၂ အတွင်း ဖြေရမည်; ယခု gate ကို မပိတ်သေးပါ။
- `[TBD-LATER]` — launch မတိုင်မီ သို့မဟုတ် launch ပြီးမှ ဖြေလျှင်ရသည်; gate မပိတ်ပါ။

| ID | အချက် | Tier | ဘယ် gate ကို ပိတ်သလဲ | ဖြေရှင်းရန် |
|---|---|---|---|---|
| T-01 | Perplexity plan ရွေးချယ်မှု (Pro/Max/Enterprise) | `TBD-SOON` | G0 မပိတ်; G7 (data assurance) မတိုင်မီ | usage/Help Center စစ်ပြီး ဆုံးဖြတ် |
| T-02 | Plan credit/limit/session/plugin ကိန်းဂဏန်း | `TBD-LATER` | Gate မပိတ်; budget ခန့်မှန်းမှု | Help Center |
| T-03 | Plan data-training policy | `TBD-SOON` | G7 — Confidential data ကို Computer ဆီ ပို့နိုင်မှု | Enterprise/opt-out စစ် |
| T-04 | D-021 (A/B/C) | `TBD-BLOCKER` | G8 — store submission | ဆုံးဖြတ် + counsel |
| T-05 | မြန်မာ ဥပဒေ / CSAM reporting တာဝန် | `TBD-BLOCKER` | G7 + G8 | ဥပဒေအကြံပေး |
| T-06 | Privacy policy/DPA ပိုင်ရှင် | `TBD-BLOCKER` | G8 — privacy policy published | owner သတ်မှတ် |
| T-07 | `backend/`, `apps/`, `contracts/` source | `TBD-BLOCKER` | G0 — baseline run | source ထည့် |
| T-08 | ပထမ ၁,၀၀၀ user growth plan | `TBD-LATER` | Gate မပိတ်; G8 launch plan | ရေး |
| T-09 | Play 12 tester/14 day လက်ရှိ စည်းမျဉ်း | `TBD-SOON` | G8 မတိုင်မီ | Play Console/Help Center |
| T-10 | Enterprise connector/retention matrix | `TBD-LATER` | Gate မပိတ်; Enterprise ဖြစ်မှ | plan ရွေးပြီးမှ |
| T-11 | D-022 ကို 00-INDEX/Part 07 တွင် မှတ်တမ်းတင်ခြင်း | `TBD-SOON` | G0 doc consistency | ဖိုင် ၂ ခု ပြင် |
| T-12 | Physical Android device + network profile | `TBD-SOON` | G1 (2-device journey) + G7 evidence | device သတ်မှတ် |
| T-13 | Connector အသုံးပြုမှု (Linear/Slack/Notion) | `TBD-LATER` | Gate မပိတ် | ဆုံးဖြတ် |

T-07 သည် inline tag မဟုတ်ဘဲ blocker note အဖြစ် ရှိသည်; registry တွင် ပြည့်စုံစေရန် ထည့်ထားသည်။

---

## 20. ကိုးကား

**Perplexity plan နှင့် ကန့်သတ်ချက်** (လင့်များသည် ပြောင်းလဲနိုင်သည် — လက်ရှိ Help Center ကို စစ်ပါ)

- Which Perplexity Subscription Plan is right for you?
- What is Computer?
- How credits work on Perplexity
- How Credits Work for Enterprise organizations — Member Guide
- What is Enterprise Pro?
- What is Enterprise Max?

**Computer နှင့် ထုတ်ဝေခြင်း**

- Computer for Enterprise
- Publishing your website to the web
- What are Artifacts?
- Create or upload a custom plugin
- How to use Computer Skills

**Nexus စီမံကိန်း စာရွက်စာတမ်းများ**

- `AGENTS.md` — build/test/review စည်းမျဉ်း၊ INV-01…12၊ S-01…08၊ DoD
- `docs/production-guide/00-INDEX.md` — စည်းမျဉ်း၊ ဆုံးဖြတ်ချက် မှတ်တမ်း (D-021, D-022)
- `docs/production-guide/01`–`15` — အဆင့်တစ်ခုစီရဲ့ အသေးစိတ်
- `Nexus Production Upgrade Plan — Premium Android.md` — Phase 0–8
- `nexus-social-shell-v16.html` — UX ရည်ညွှန်း (ကုဒ် မဟုတ်)

---

## ပြောင်းလဲမှု မှတ်တမ်း

| ဗားရှင်း | ရက် | ပြောင်းလဲမှု |
|---|---|---|
| 1.0 | 2026-12 | မူရင်း — Perplexity production guide အထွေထွေ |
| 1.1 | 2026-12-06 | Nexus အတွက် ပြင်ဆင်: Android-only, Flutter Web dashboard, G0–G8 canonical, migration 012+, SLO ခွဲခြား, D-021 conditional, source blocker မှတ်တမ်း, TBD registry |

---

*ဤစာအုပ်ကို ပြင်တဲ့အခါ Part 2 ရဲ့ plan ကိန်းဂဏန်းများကို လက်ရှိ Help Center နှင့် ပြန်စစ်ပါ။ Nexus ၏ နည်းပညာ canonical သည် `AGENTS.md` နှင့် `docs/production-guide/13-QA-RELEASE-GATES.md` ဖြစ်သည်။*
