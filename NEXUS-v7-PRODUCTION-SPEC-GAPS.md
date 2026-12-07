# Nexus v7 — Production Spec Gap Report

Version: 1.0 · Date: 2026-12-03
Prototype: `nexus-social-shell-v7.html` (v6 + A1 guest removal, A2 onboarding, A3 device limit)
Scope: five open specs (B1–B5) required before Sprint 0 build. Owners are roles, to be assigned names at the freeze meeting.

## Summary

| # | Gap | Decision needed | Recommended default | Owner |
|---|---|---|---|---|
| B1 | Device ID reset / phone migration | Self-serve monthly re-login vs support-mediated unlock | Self-serve **1 migration / 30 days** with Google re-auth + 24h cancel window; support beyond that | Trust & Safety Lead + Eng Lead |
| B2 | Dating openers & chat dormancy | Freeze 3 vs 5 openers; 7 vs 14 days dormancy | **3 openers / 7 days** until usability data says otherwise; freeze from 5-user test | Product Lead + T&S Lead |
| B3 | Backend & cloud | Firebase vs Node/Postgres; S3 vs R2 | **Firebase Auth + Firestore + FCM; Cloudflare R2 + Images** for media | Eng Lead |
| B4 | Myanmar UI localization | Full Myanmar copy; English fallback policy | Ship **Myanmar-first UI** with the 40-string seed table below; English as fallback language | Design Lead + Product Lead |
| B5 | Moderation & safety | Admin dashboard scope; 18+ verification method | **Self-declare 18+ for MVP** + report/ban tooling; KYC (liveness/ID) in Phase 2 | Trust & Safety Lead |

---

## B1 — Device ID reset / phone migration

**Current prototype state**
- Settings → Devices is display-only ("This phone · Pixel 8", count 2). No unbind, no reset, no server identity.
- The v7 device-limit screen (`#device-blocked`) shows the policy but has no real check.

**Decision needed**
- Allow a Google re-login on a new phone **once per month**, or require **support-mediated unlock** for every migration?
- What happens to the old phone (immediate sign-out vs grace period)?
- Is migration counted per account, per device, or per Google identity?

**Recommended default**
1. **Self-serve migration, 1 per rolling 30 days.** The user signs in with the same Google account on the new phone; the server moves the device binding.
2. **24-hour cancel window:** the old device receives a push + in-app banner ("This account moved to a new phone — cancel"), and can cancel within 24h. After 24h the old device is signed out.
3. **Second migration inside 30 days → support-mediated.** Support verifies via Google re-auth, account history and a short review; every unlock is logged.
4. Store `device_id`, `account_id`, `bound_at`, `migrated_at`, `migration_count_30d`; rate-limit per Google subject and per device fingerprint.

**Trade-off**
- Self-serve reduces support cost and is expected by users, but enables account sharing / ban evasion (sold accounts, rented phones). The 30-day cap plus cancel window keeps the abuse surface small.
- Support-only is safer but expensive at Myanmar volumes and creates a growth bottleneck.

**Done when**: API contract for device binding + cancel window exists; admin can view migrations; migration events are auditable.

---

## B2 — Dating parameters (openers & dormancy)

**Current prototype state**
- Settings → Dating shows toggles for **3 vs 5 openers** and **7 vs 14 days** dormancy. Toggles only fire a toast; no server value, no freeze.

**Decision needed**
- Which values are frozen for production? Do they differ by gender or by mutual-like status? Are they configurable remotely?

**Recommended default**
- **3 openers before a reply is required.** Lower pressure, less spam, better safety for women; aligns with the prototype default.
- **Chat rests after 7 days** without a reply. Removes stale matches, limits lingering access, keeps the Dating tab intentional.
- **Remote config** (Firestore document) so values can change without an app release; no per-gender defaults for MVP.
- Freeze only after the 5-user test in `NEXUS-v1-USABILITY-TEST.md` records the preference; if the test disagrees, re-open with evidence.

**Trade-off**
- 3 openers can feel restrictive for shy users; 5 increases conversation starts but also low-effort spam.
- 7 days protects attention but may feel abrupt; 14 days is friendlier but leaves dead chats visible.

**Done when**: values are stored server-side, shown in the Dating settings from the server, and covered by the freeze sign-off sheet.

---

## B3 — Backend & cloud infrastructure

**Current prototype state**
- One HTML file; all state in `localStorage`; simulated auth, chat, feed, reports. No accounts, sync, push or media.

**Decision needed**
- Tech stack: Firebase Auth + Firestore vs Node.js + PostgreSQL (managed).
- Image storage: AWS S3 vs Cloudflare R2; image processing/CDN.

**Recommended default (MVP)**
- **Firebase Auth** — native Google and Apple providers, no OTP/SMS, aligns with the 1 Gmail = 1 account rule. Custom claims carry `account_id` and `device_id`.
- **Firestore** — real-time listeners for chat, offline persistence for Myanmar's variable connectivity, security rules per account. Model: `users`, `devices`, `posts`, `chats/{chatId}/messages`, `dating`, `reports`, `blocks`.
- **Cloud Functions** — device binding, custom-ID uniqueness (transaction on `customIds/{id}`), rate limits, report fan-out, moderation hooks.
- **FCM** — push for chat, dating matches, migration alerts.
- **Media on Cloudflare R2 (S3-compatible) + Cloudflare Images/CDN** — zero egress fees, cheaper than S3 at social-media volumes, global edge for Myanmar users.
- **Region**: Singapore (`asia-southeast1`) for Firestore/Functions; R2 APAC. Revisit if data-residency requirements tighten.

**Trade-off**
- Firebase is fastest for a small team and covers auth/real-time/push, but Firestore pricing and query limits bite at scale, and vendor lock-in is real. Keep IDs and schemas portable; export to BigQuery for analytics.
- Node + PostgreSQL gives SQL moderation/reporting and predictable cost, but requires building auth, real-time and offline sync — months of work before beta.

**Done when**: environments exist (dev/stage/prod), security rules reviewed, custom-ID transaction tested, media upload path proven, cost estimate at 10k/100k MAU documented.

---

## B4 — Myanmar UI localization

**Current prototype state**
- UI copy is English; only bottom-tab labels are Myanmar. Language switch shows a "coming in build" notice.

**Decision needed**
- Full Myanmar-first UI vs bilingual toggle at launch? Who owns copy review? How are dynamic/error strings handled?

**Recommended default**
- **Myanmar-first at launch**, English as the fallback language for missing keys. Keep product terms that users already know (Dating, ID, Push) where translation would confuse.
- All strings in a single locale file (`my.json`, `en.json`), no hardcoded copy in components.
- Tone: plain, polite, second person; avoid transliteration when a common Myanmar term exists. Line-height 1.75 for Noto Sans Myanmar; never truncate Myanmar with `text-overflow: ellipsis` without testing ascenders/descenders.

**Seed copy table (40 strings)**

| Key | English | Myanmar | Where |
|---|---|---|---|
| settings.title | Settings | ဆက်တင်များ | Settings header |
| privacy.title | Privacy & security | ကိုယ်ရေးကိုယ်တာနှင့် လုံခြုံရေး | Privacy header |
| account.title | Account | အကောင့် | Settings group |
| account.logout | Log out | အကောင့်မှ ထွက်ရန် | Settings item |
| account.devices | Devices | စက်များ | Settings item |
| device.thisPhone | This phone | ဤဖုန်း | Devices row |
| theme.title | Theme | အပြင်အဆင် | Settings item |
| theme.light | Light | အလင်း | Theme toggle |
| theme.dark | Dark | အမှောင် | Theme toggle |
| language.title | Language | ဘာသာစကား | Settings item |
| notify.title | Notifications | အသိပေးချက်များ | Settings group |
| notify.push | Push notifications | Push အသိပေးချက်များ | Settings item |
| privacy.blocked | Blocked accounts | ပိတ်ထားသော အကောင့်များ | Privacy item |
| privacy.dm | Who can message me | ဘယ်သူက မက်ဆေ့ချ် ပို့နိုင်သလဲ | Privacy item |
| privacy.location | Location privacy | တည်နေရာ ကိုယ်ရေးကိုယ်တာ | Privacy item |
| account.delete | Delete account | အကောင့်ဖျက်ရန် | Settings danger item |
| dating.title | Dating | ချိန်းတွေ့ခြင်း | Privacy / Dating |
| dating.age | Dating is 18+ only | ချိန်းတွေ့ခြင်းကို အသက် ၁၈ နှစ်နှင့်အထက်သာ အသုံးပြုနိုင်သည် | Age gate |
| dating.enable | Turn on Dating | Dating ဖွင့်ရန် | Dating empty state |
| dating.openers | Openers before a reply | ပြန်ကြားမီ စကားဖွင့်ခွင့် အရေအတွက် | Dating settings |
| dating.rest | Chat rests after | ချတ် ရပ်နားချိန် (ရက်) | Dating settings |
| register.title | Create your account | သင့်အကောင့်ကို ဖန်တီးပါ | Onboarding header |
| register.name | Display name | ပြသမည့်အမည် | Onboarding field |
| register.id | Custom ID | ကိုယ်ပိုင် ID | Onboarding field |
| register.checking | Checking availability… | ရရှိနိုင်မှု စစ်ဆေးနေသည်… | Inline state |
| register.available | Available | ရရှိနိုင်ပါသည် | Inline state |
| register.taken | Taken | အသုံးပြုပြီး ဖြစ်ပါသည် | Inline state |
| register.create | Create Account | အကောင့် ဖန်တီးရန် | Primary CTA |
| register.wrong | Wrong account? Use another account | အကောင့် မှားနေပါသလား? အခြားအကောင့် အသုံးပြုရန် | Onboarding footer |
| device.blockedTitle | This phone is already linked to another account | ဤစက်တွင် အခြားအကောင့်တစ်ခု ဖွင့်လှစ်ထားပြီး ဖြစ်ပါသည် | Device limit |
| device.support | Contact Support | ပံ့ပိုးကူညီရေးထံ ဆက်သွယ်ရန် | Device limit CTA |
| device.existing | Use existing account | လက်ရှိ အကောင့်ကို အသုံးပြုရန် | Device limit CTA |
| common.onePhone | One phone, one account | ဖုန်းတစ်လုံး၊ အကောင့်တစ်ခု | Welcome policy |
| error.generic | Something went wrong. Try again. | တစ်ခုခု မှားယွင်းသွားပါသည်။ ထပ်မံ ကြိုးစားပါ။ | Error states |
| error.offline | You're offline | သင်သည် အော့ဖ်လိုင်း ဖြစ်နေပါသည် | Offline state |
| error.online | Back online | အွန်လိုင်း ပြန်ရောက်ပါပြီ | Toast |
| safety.report | Report | တိုင်ကြားရန် | Post menu |
| safety.block | Block | ပိတ်ရန် | Post menu |
| safety.mute | Mute | အသံပိတ်ရန် | Post menu |
| common.save | Save | သိမ်းရန် | Sheets |
| common.cancel | Cancel | ပယ်ဖျက်ရန် | Sheets |
| common.continue | Continue | ဆက်လုပ်ရန် | Auth |

**Trade-off**
- Myanmar-first is the right product decision but needs a native reviewer; shipping English-first is faster but weakens the "Myanmar-first" promise.

**Done when**: `my.json` is complete, reviewed by a native speaker, and the prototype copy table is signed off.

---

## B5 — Content moderation & safety

**Current prototype state**
- Report/block/mute only show demo toasts; no persistence. 18+ is self-declared in a sheet. No admin tooling.

**Decision needed**
- Admin dashboard scope for MVP?
- 18+ policy: self-declare, ID upload, or third-party KYC/liveness?
- Reporting obligations for illegal content (especially CSAM) and data-retention limits.

**Recommended default (MVP)**
- **18+ self-declaration + explicit risk acceptance**, backed by:
  - a clear Dating ToS and age warning at enable time;
  - report categories that include "minor" with priority routing;
  - rapid suspension on credible minor reports;
  - no ID/KYC upload in MVP (ID collection raises breach risk, storage cost and legal exposure).
- **Admin dashboard (minimum)**:
  1. Report inbox with priority, content preview, reporter/reported history;
  2. Remove content / suspend account / ban device-account link;
  3. User lookup by custom ID and device;
  4. Audit log for every action (who, what, when, reason);
  5. Appeal flag / reviewer notes.
- **Moderation pipeline**: hash-match known CSAM (PhotoDNA or vendor), image/text classifiers as a second pass, human review queue for reports. Zero-tolerance escalation path with law-enforcement contact.
- **Phase 2**: third-party liveness/age estimation for Dating (vendor, not raw ID storage), optional verification badge.

**Compliance risks**
- Myanmar has no comprehensive data-protection statute yet (draft bill); treat personal data minimization as mandatory anyway. Avoid storing ID images unless legally required.
- CSAM must be handled under applicable reporting duties; do not retain copies beyond the legal requirement.
- Dating for minors is a severe safety and reputational risk; the self-declare MVP must be paired with visible enforcement and a fast-report path.
- Publish a privacy policy covering device binding, retention (e.g., reports 12 months, messages per policy) and deletion.

**Trade-off**
- Self-declare is cheap and private but weak against determined minors. KYC is stronger but expensive, invasive and creates a honeypot; defer until Dating metrics justify it.

**Done when**: admin MVP is specified, report taxonomy is fixed, escalation runbook exists, and the 18+ risk acceptance is signed by the Product and T&S leads.

---

## Assumptions

- Launch market is Myanmar; low-end Android and variable connectivity are the baseline.
- Google and Apple sign-in are the only identity providers (no phone OTP, no guest).
- Dating remains 18+ and separate from the social profile.
- The 5-user usability test is the gate for B2 values and the overall freeze; no Sprint 0 scaffolding before sign-off.
