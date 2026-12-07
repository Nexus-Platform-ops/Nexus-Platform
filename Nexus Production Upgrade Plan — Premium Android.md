Nexus Production Upgrade Plan — Premium Android
Priority: Complete
Platform: Android
Quality: Premium
Nexus ကို Production အဆင့်တင်ရာမှာ HTML Prototype ကို Android App အဖြစ် တိုက်ရိုက်ပြောင်းခြင်းမဟုတ်ဘဲ၊ Prototype ထဲက UX/Feature Specification ကို Flutter App ထဲမှာ ပြန်လည်တည်ဆောက်ပြီး Backend နဲ့ ချိတ်ဆက်ခြင်း ကို အခြေခံပါမယ်။

လက်ရှိဖိုင်တွေက အောက်ပါအချက်ကို ပြသနေပါတယ်။

02-DEVELOPMENT.md မှာ Go BFF, Social/Dating services, Worker, PostgreSQL, Redis, Flutter, React Dashboard, CI, migration နဲ့ release workflow တို့ကို သတ်မှတ်ထားပါတယ်။ ဒါပေမဲ့ Architecture ကို ဖော်ပြထားခြင်းက အဲဒီအစိတ်အပိုင်းအားလုံး အမှန်တကယ်ပြီးစီးပြီး အလုပ်လုပ်နေကြောင်း သက်သေမဟုတ်ပါ။ 
02-DEVELOPMENT.md

nexus-social-shell-v16.html က Design token, Light/Dark theme, screen layout, navigation, feed, chat, dating, business စတဲ့ UX အခြေခံတွေ ပါဝင်တဲ့ HTML prototype ဖြစ်ပါတယ်။ 
nexus-social-shell-v16.html

Prototype ထဲမှာ “Prototype only”, “demo only”, “not connected” လို့ ဖော်ပြထားတဲ့ action တွေ ရှိပါတယ်။ ဥပမာ Business contact, boost, device migration နဲ့ infrastructure preview တို့ကို Production feature အဖြစ် မယူဆရပါ။ 
nexus-social-shell-v16.min.html
 
nexus-social-shell-v16.html

ဒါကြောင့် အောက်ပါအစီအစဉ်ကို Audit → Gap Closure → Android Implementation → Performance → Security → Release အစဉ်အတိုင်း သွားပါမယ်။

1. Code Audit — Prototype v16
ဒီ Audit က Upload လုပ်ထားတဲ့ HTML ကို အခြေခံပြီး UX, interaction, state, integration အခြေအနေတွေကို စစ်ထားတာပါ။ Go/Flutter source code မပါသေးတဲ့အတွက် Backend နဲ့ Android app ရဲ့ line-by-line implementation audit ကိုတော့ မလုပ်နိုင်သေးပါ။ အဲဒါကို နောက်တစ်ဆင့်မှာ Repository source ရရှိတဲ့အခါ သီးခြားစစ်ရပါမယ်။

1.1 Prototype ထဲက ထိန်းသိမ်းသင့်တဲ့အရာများ
အပိုင်း

Audit ဆုံးဖြတ်ချက်

Brand & Design tokens

Retain — primary color, surfaces, semantic colors

Light / Dark theme

Retain — Flutter ThemeData သို့ ပြောင်း

Navigation & screen hierarchy

Retain — Flutter Router အဖြစ် ပြန်တည်ဆောက်

Feed / Composer

Retain UX, replace demo data

Chat

Retain UI, replace fake message lifecycle

Dating

Retain as a separate feature domain

Business pages

Retain discovery/profile UX, connect real business data

Myanmar localization

Retain key structure, complete missing translations

QA state controls

Remove from customer production build

HTML ထဲမှာ Design token, Theme, Screen transition နဲ့ common UI pattern တွေကို စုစည်းထားတာက Flutter implementation အတွက် အခြေခံကောင်းတစ်ခု ဖြစ်ပါတယ်။ 
nexus-social-shell-v16.html

1.2 Production မတိုင်မီ မဖြစ်မနေ ပြောင်းရမည့်အရာများ
P0 — Critical

Must replace
Fake chat lifecycle

Prototype မှာ setTimeout() နဲ့ reply အတုဖန်တီးပြီး offline ဖြစ်ရင် pending message ကို queue ထဲထည့်ထားပါတယ်။ Reconnect ဖြစ်တဲ့အခါ server ဆီ တကယ်ပို့တာမဟုတ်ဘဲ status ကို Sent အဖြစ် ပြောင်းထားတာပါ။ Production မှာ persistent local queue, server acknowledgement, retry, idempotency လိုအပ်ပါတယ်။ 
nexus-social-shell-v16.html

P0 — Critical

Must replace
Fake authentication and account actions

Google/Apple sign-in, logout, account deletion, device migration စတဲ့ action တွေကို Backend မှာ တကယ် verify/execute လုပ်ရပါမယ်။ Prototype toast ပြတာကို အောင်မြင်မှုအဖြစ် မယူဆရပါ။ 
nexus-social-shell-v16.html

P0 — Critical

Must replace
Business, Dating and Moderation demo actions

Business data, Boost, Dating match, Report/Block, age verification စတဲ့ action တွေကို database-backed service နဲ့ ချိတ်ဆက်ရပါမယ်။ လက်ရှိ prototype မှာ Business အတွက် fixed sample data နဲ့ demo interaction တွေရှိပါတယ်။ 
nexus-social-shell-v16.min.html

P1 — High

Needs redesign
Browser-only state and storage

localStorage, DOM manipulation, HTML string rendering တွေကို Flutter state management, secure storage, typed models နဲ့ အစားထိုးပါ။ HTML ကို WebView ထဲထည့်ပြီး အဓိက App အဖြစ် ထုတ်တာကို မရွေးသင့်ပါ။

P1 — High

Needs completion
Myanmar localization

Prototype ရဲ့ localization table မှာ Myanmar translation မပြည့်စုံတဲ့ key တွေ ရှိပါတယ်။ app_my.arb ထဲမှာ UI string အားလုံးကို complete လုပ်ပြီး font rendering, line wrapping, accessibility ကို Android device ပေါ်မှာ စမ်းသပ်ပါ။ 
nexus-social-shell-v16.html

အရေးကြီးတဲ့ဆုံးဖြတ်ချက်: Prototype ကို UX reference အဖြစ်သာ ထားပါ။ HTML code ကို Flutter production code အဖြစ် တိုက်ရိုက်အသုံးမပြုပါနှင့်။

2. Architecture Gap Analysis
02-DEVELOPMENT.md မှာ သတ်မှတ်ထားတဲ့ architecture ကို Production target အဖြစ် အသုံးပြုမယ်။ အဓိကအစိတ်အပိုင်းတွေက Go BFF, Social, Dating, Worker, PostgreSQL, Redis, Flutter, Dashboard နဲ့ GraphQL contracts ဖြစ်ပါတယ်။ 
02-DEVELOPMENT.md

Target Production Architecture
Nexus Android App — Flutter

UI · State · Local Cache · Secure Storage · Push

Go BFF — Public API

GraphQL · Auth REST · WebSocket · Rate Limits

Social Service

Feed · Posts · Chat · Growth

Dating Service

Profiles · Likes · Matches

Market / Ledger

Business · Boost · Points

Worker

Outbox · Scan · Push · Rollup

PostgreSQL

Source of truth

Redis

Cache / ephemeral

R2 + CDN

Media delivery

Gap ကို ဘယ်လိုပိတ်မလဲ
Priority

လိုအပ်ချက်

ပြီးမြောက်မှု သက်သေ

P0

Flutter ↔ BFF API connection

Android က real API data ရယူနိုင်

P0

Google/Apple authentication

Token verification + session test

P0

Database ownership and migrations

Fresh DB migration passes

P0

Chat delivery

Device နှစ်လုံးအကြား real-time test

P0

Feed pagination

Cursor pagination + duplicate-free test

P0

Media upload

Upload, scan, thumbnail, CDN flow

P1

Push notification

FCM device test

P1

Business verification

Claim, review, approval workflow

P1

Dating safety

Age gate, block, report, moderation

P1

Ledger and pricing

Double-entry and reconciliation tests

P1

Observability

Logs, metrics, traces, crash reporting

P2

Scaling and operations

Load test, backup restore, failover

02-DEVELOPMENT.md က migration version 011 မှ စပြီး 012 ကနေ ဆက်သွားဖို့၊ migration ကို forward-only ထားဖို့၊ destructive changes ကို expand/contract နှစ်ကြိမ် release လုပ်ဖို့ သတ်မှတ်ထားပါတယ်။ အဲဒီစည်းမျဉ်းတွေကို မပြောင်းဘဲ လိုက်နာရပါမယ်။ 
02-DEVELOPMENT.md

3. Implementation Order — တကယ်တည်ဆောက်မည့်အစဉ်
Feature အားလုံးကို တစ်ပြိုင်နက် မတည်ဆောက်ပါနှင့်။ Dependency အလိုက် အောက်ပါ Phase တွေကို လိုက်လုပ်ပါ။ Phase တစ်ခု မပြီးသေးရင် နောက် Phase ကို Production-ready လို့ မသတ်မှတ်ပါနဲ့။

Phase 0 — Repository & Baseline Audit

Start here
လုပ်ရန်:

Go, Flutter, Dashboard, contracts, migrations ရှိ/မရှိ စစ်ပါ။

scripts/preflight.sh ကို run လုပ်ပါ။

flutter analyze, flutter test, go test ./... ရလဒ်သိမ်းပါ။

Prototype screen တစ်ခုချင်းစီကို Flutter feature တစ်ခုနဲ့ mapping လုပ်ပါ။

လက်ရှိ test coverage, build failure, missing implementation ကို evidence/ ထဲ မှတ်တမ်းတင်ပါ။

ပြီးမြောက်မှု: Baseline report + feature inventory + blockers list။

Phase 1 — Production Foundation

လုပ်ရန်:

Flutter dev/staging/prod flavors ခွဲပါ။

API client, GraphQL client, WebSocket client, error handling တည်ဆောက်ပါ။

Secure token storage နဲ့ refresh flow ထည့်ပါ။

Router, theme, localization, app lifecycle ကို စနစ်တကျ ချိတ်ပါ။

Go BFF မှ /healthz, /readyz စစ်ပါ။

ပြီးမြောက်မှု: Android app က staging BFF ကို secure ချိတ်ဆက်နိုင်ရမယ်။

Phase 2 — Identity & Account Security

လုပ်ရန်:

Google/Apple identity token server verification။

Access token + refresh token rotation။

Device registration, session revocation။

Logout, account deletion, device migration workflow။

Rate limit, abuse protection, audit event။

ပြီးမြောက်မှု: Login, refresh, logout, revoke ကို integration test ဖြတ်ရမယ်။

Phase 3 — Social Core

လုပ်ရန်:

Feed + cursor pagination။

Post creation, image upload, edit/delete။

Like/comment/follow။

Profile, search, notification inbox။

Optimistic UI with rollback။

ပြီးမြောက်မှု: Feed ကို real backend data နဲ့ ပြသနိုင်ပြီး pagination နဲ့ refresh မှာ duplicate မဖြစ်ရ။

Phase 4 — Chat & Real-time

လုပ်ရန်:

WebSocket reconnect with backoff။

Local persistent message queue။

Message idempotency key။

Server ACK, delivered, read state။

Offline send, retry, duplicate prevention။

FCM push notification။

ပြီးမြောက်မှု: Android device နှစ်လုံးနဲ့ online/offline test အောင်မြင်ရမယ်။

Phase 5 — Business & Revenue

လုပ်ရန်:

Business profile, claim, verification။

Business post, contact, discovery။

Boost campaign, pricing, Points ledger။

Transaction history, reconciliation။

Admin approval, refund/adjustment audit။

ပြီးမြောက်မှု: Business တစ်ခုက verification ဖြတ်ပြီး Boost လုပ်နိုင်၊ ledger ကို reconcile လုပ်နိုင်ရမယ်။

Phase 6 — Dating, Safety & Moderation

လုပ်ရန်:

Dating opt-in, age verification။

Like, match, chat permission။

Block/report/appeal။

Moderation dashboard workflow။

Abuse prevention, privacy rules။

ပြီးမြောက်မှု: Age/safety policy မဖြတ်နိုင်တဲ့ account တွေ Dating feature ကို မသုံးနိုင်ရ။

Phase 7 — Premium Android UX & Performance

လုပ်ရန်:

Image caching, thumbnails, lazy loading။

Skeleton, empty, error, offline state။

Myanmar font and layout QA။

Low-memory / low-end Android device test။

App startup, scrolling, navigation profiling။

ပြီးမြောက်မှု: သတ်မှတ်ထားတဲ့ performance budget ကို physical Android device ပေါ်မှာ ဖြတ်ရမယ်။

Phase 8 — Staging, Security & Release

လုပ်ရန်:

Full regression + integration tests။

Load test, security scan။

Backup restore test။

Android signed AAB build။

Staged rollout, monitoring, rollback procedure။

ပြီးမြောက်မှု: Release evidence အားလုံးပြည့်စုံပြီး Go/No-Go ဆုံးဖြတ်ချက်ချနိုင်ရမယ်။

3.1 Android project structure ကို ဒီလိုထားပါ
02-DEVELOPMENT.md ထဲက apps/mobile/lib/app, core, features, graphql, l10n ဖွဲ့စည်းပုံကို ဆက်ထိန်းပြီး feature အတွင်း data/domain/presentation ခွဲပါ။ 
02-DEVELOPMENT.md


text
apps/mobile/
├── lib/
│   ├── app/
│   │   ├── bootstrap/
│   │   ├── router/
│   │   └── theme/
│   ├── core/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── cache/
│   │   ├── errors/
│   │   ├── network/
│   │   ├── storage/
│   │   └── widgets/
│   ├── features/
│   │   ├── auth/
│   │   │   ├── data/
│   │   │   ├── domain/
│   │   │   └── presentation/
│   │   ├── feed/
│   │   ├── composer/
│   │   ├── chat/
│   │   ├── profile/
│   │   ├── business/
│   │   ├── dating/
│   │   ├── growth/
│   │   └── settings/
│   ├── graphql/
│   └── l10n/
├── test/
├── integration_test/
└── android/
    ├── app/
    └── fastlane/
Feature တစ်ခုချင်းစီမှာ UI ကို API နဲ့ တိုက်ရိုက်မချိတ်ပါနှင့်။ Repository interface မှတစ်ဆင့် ချိတ်ပါ။ ဒါဆို Cache, Offline mode, Mock testing နဲ့ Backend ပြောင်းလဲမှုတွေကို ထိန်းချုပ်ရလွယ်ပါတယ်။

4. Performance Optimization — Premium Android
Performance ကို “မြန်တယ်လို့ ခံစားရခြင်း” နဲ့ “တိုင်းတာလို့ရတဲ့ မြန်နှုန်း” နှစ်မျိုးလုံးနဲ့ တည်ဆောက်ပါ။

4.1 အဓိက UX optimization
Feature

Production implementation

App launch

Minimal bootstrap, defer non-critical calls

Feed

Cursor pagination, cached first page

Images

Thumbnail-first, CDN, memory/disk cache

Scrolling

Lazy list, stable keys, avoid unnecessary rebuild

Chat

Local-first render, persistent outbox

Navigation

Predictable route state, avoid duplicate screen fetch

Forms

Debounced validation, prevent duplicate submit

Offline

Clear offline banner, queued actions, retry

Myanmar text

Correct font metrics, wrapping, fallback fonts

Feed အတွက် recommended request flow

App ဖွင့်လျှင် local cached feed ကို အရင်ပြပါ။

Background မှာ API ကို refresh လုပ်ပါ။

Cursor နဲ့ နောက်ထပ် posts တွေ ဆွဲပါ။

ပုံအတွက် thumbnail ကို အရင်တင်ပါ။

Full-resolution image ကို user ကြည့်မယ့်အချိန်မှ load လုပ်ပါ။

Like/Follow ကို optimistic update လုပ်ပြီး API failure ဖြစ်ရင် rollback လုပ်ပါ။

Chat အတွက် recommended message lifecycle


mermaid

flowchart TD
    A["User taps Send"] --> B["Save to local outbox"]
    B --> C["Render pending message"]
    C --> D{"WebSocket available?"}
    D -->|Yes| E["Send with idempotency key"]
    D -->|No| F["Keep queued"]
    F --> G["Reconnect with backoff"]
    G --> E
    E --> H{"Server ACK?"}
    H -->|Yes| I["Mark sent"]
    H -->|No| J["Retry safely"]
    J --> E
    I --> K["Delivered / Read updates"]
4.2 Performance budget — စတင်သတ်မှတ်မည့် Target
အောက်ပါကိန်းဂဏန်းတွေဟာ Nexus အတွက် အဆိုပြုထားတဲ့ Release targets ဖြစ်ပြီး လက်ရှိ App ရဲ့ တိုင်းတာပြီးသား performance မဟုတ်ပါ။

Metric

Premium target

Cached first feed render

≤ 500 ms

Critical API p95

≤ 300 ms

Cold app startup

≤ 2.5 sec

Warm app startup

≤ 1.2 sec

Scroll frame rate

60 FPS target

Crash-free sessions

≥ 99.8%

Image thumbnail display

≤ 1 sec on normal test network

Chat local send feedback

≤ 100 ms

Duplicate message after retry

0

ဒီ Target တွေကို Android physical device, network profile နဲ့ test dataset ကို တိတိကျကျ သတ်မှတ်ပြီးတိုင်းပါ။ Myanmar ရဲ့ mobile network အခြေအနေကို ထည့်တွက်ပြီး weak network test ကိုလည်း လုပ်ရပါမယ်။

4.3 Backend optimization
PostgreSQL query တိုင်းမှာ EXPLAIN ANALYZE စစ်ပါ။

Feed query ကို index + cursor pagination နဲ့ optimize လုပ်ပါ။

N+1 query ကို GraphQL batching/DataLoader နဲ့ ကာကွယ်ပါ။

Redis ကို cache အဖြစ်သာ သုံးပါ။ Money/Points ရဲ့ source of truth မဖြစ်စေပါနှင့်။

Upload, image scanning, push notification တွေကို Worker မှာ အလုပ်လုပ်စေပါ။

API timeout, connection pool, bounded concurrency ကို သတ်မှတ်ပါ။

p95 latency, error rate, queue delay ကို monitor လုပ်ပါ။

5. Security & Business Readiness
Premium grade ဆိုတာ UI လှပရုံမဟုတ်ပါ။ User account, private messages, Dating data, business money flow တို့ကို ကာကွယ်နိုင်ရပါမယ်။

Security checklist


JWT signing key ကို secret manager/secure deployment secret ထဲထားရန်။

Refresh token rotation နဲ့ reuse detection။

Admin RBAC နှင့် moderator permission separation။

API input validation နှင့် rate limiting။

Media upload type/size validation + malware scanning။

Private data ကို logs ထဲ မထည့်ရန်။

User block/report/appeal ကို backend enforced လုပ်ရန်။

Account deletion/data retention policy ကို တိကျစွာ အကောင်အထည်ဖော်ရန်။

Points/Boost အတွက် double-entry ledger, idempotency, reconciliation။

Database backup ကို အမှန်တကယ် restore ပြန်လုပ်နိုင်ကြောင်း စမ်းသပ်ရန်။
02-DEVELOPMENT.md မှာ secrets များကို default မပေးရ၊ required secret မရှိရင် service boot မလုပ်ရ၊ generated code ကို CI မှာ diff စစ်ရ၊ schema compatibility နဲ့ secret scan ကို CI ထဲထည့်ရမယ်လို့ ဖော်ပြထားပါတယ်။ အဲဒီစည်းမျဉ်းတွေကို Production gate အဖြစ်ထားပါ။ 
02-DEVELOPMENT.md

6. Production Release Gates — Go / No-Go
ဒီအပိုင်းက Production တင်ခွင့်ပေးမယ့် အဆုံးအဖြတ်စံနှုန်းပါ။ Gate တစ်ခုခု fail ဖြစ်ရင် Release ကို ရပ်ထားပါ။

Release Gate Checklist

0/9 verified

G1 — Code quality

Go tests, vet, race checks; Flutter analyze/tests; Dashboard lint/typecheck/build; generated code diff မရှိ


G2 — Database

Fresh DB migration pass; checksum validation pass; rollback/expand-contract plan ရှိ


G3 — Android build

Release flavor build; signing မှန်ကန်; install/upgrade test pass


G4 — Authentication

Google/Apple verify; refresh rotation; logout/revoke; unauthorized access blocked


G5 — Core features

Feed, post, upload, chat, business, Dating, report/block integration tests pass


G6 — Performance

API p95, startup, scroll FPS, memory, weak-network budget pass


G7 — Security

Secret scan, dependency scan, permission checks, abuse/rate-limit tests pass


G8 — Operations

Health/ready checks, logs/metrics, backup restore, alert and rollback rehearsal pass


G9 — Release evidence

CI run, test report, build artifact, commit SHA, known issues, approval recorded

ဒီ checklist က ကိုယ်တိုင် စစ်ဆေးမှတ်သားရန်ဖြစ်ပြီး Nexus ရဲ့ လက်ရှိ Gate အောင်မြင်မှုကို မဖော်ပြပါ။

6.1 CI မှာ မဖြစ်မနေ run ရမည့် commands
02-DEVELOPMENT.md မှာ သတ်မှတ်ထားတဲ့ preflight flow ကို အခြေခံပါ။ 
02-DEVELOPMENT.md


bash
# Go backend
cd backend
gofmt -l .
go vet ./...
go test ./...

# Flutter Android app
cd apps/mobile
flutter pub get
flutter analyze --fatal-infos
dart format --output=none --set-exit-if-changed lib test
flutter test
flutter build appbundle --release

# Dashboard
cd apps/dashboard
npm ci
npm run lint
npm run typecheck
npm run test
npm run build

# Repository root
bash scripts/check-generated.sh
bash scripts/preflight.sh
မှတ်ချက်: flutter build appbundle --release အတွက် release signing configuration ကို အရင်ပြင်ဆင်ထားရပါမယ်။ အထက်ပါ command က အကြံပြုထားတဲ့ release check ဖြစ်ပြီး လက်ရှိ environment မှာ အောင်မြင်ပြီးသား မဟုတ်ပါ။

စာတမ်းမှာ လက်ရှိ developer environment က Android emulator မရှိဘဲ Windows/Chrome target နဲ့ USB device ကို အသုံးပြုထားကြောင်းလည်း ဖော်ပြထားပါတယ်။ Physical Android device test ကို အစီအစဉ်ထဲမှာ မဖြစ်မနေ ထည့်ပါ။ 
02-DEVELOPMENT.md

6.2 Production rollout
Staging environment မှာ internal QA။

Internal Android testers နဲ့ real device test။

Limited rollout။

Crash, API latency, login failure, chat delivery, payment/ledger metrics စောင့်ကြည့်။

Error rate တက်လာရင် rollout ရပ်ပြီး rollback။

Stable ဖြစ်မှ rollout တိုးပါ။

Production release မှာ app version, backend version, schema version တို့ကို အတူတကွ မှတ်တမ်းတင်ထားပါ။ Database migration ကို app rollback လုပ်ရုံနဲ့ ပြန်ဖျက်လို့ရမယ်လို့ မယူဆပါနှင့်။

7. အခုချက်ချင်း စတင်ရမည့် အလုပ်
ကျွန်တော် အကြံပြုတဲ့ ပထမဆုံး Sprint က Phase 0 + Phase 1 ဖြစ်ပါတယ်။ အရင်ဆုံး project တကယ်ဘယ်အဆင့်ရောက်နေပြီလဲ သိရမယ်။ မရှိသေးတဲ့ code ကို ရှိနေသလိုယူဆပြီး implementation ဆက်မလုပ်သင့်ပါ။

Sprint 1 — Production Foundation Audit

First implementation milestone

Repository structure နှင့် source files inventory

Flutter feature-by-feature code audit

Go BFF/API contract audit

PostgreSQL migration/schema audit

GraphQL operation/generated code audit

HTML Prototype → Flutter feature mapping

CI baseline report

P0/P1/P2 implementation tickets
Sprint 1 ရဲ့ Output

PRODUCTION-AUDIT.md

ARCHITECTURE-GAP-ANALYSIS.md

IMPLEMENTATION-ROADMAP.md

PERFORMANCE-BUDGET.md

RELEASE-GATES.md

နောက်တစ်ဆင့်အတွက် လိုအပ်တဲ့ Source Code
လက်ရှိ Upload ထဲမှာ HTML Prototype နှစ်ဖိုင်နဲ့ 02-DEVELOPMENT.md ကိုသာ စစ်နိုင်ခဲ့ပါတယ်။ Code-level audit ကို တကယ်စတင်ဖို့ Nexus repository source ကိုလည်း လိုအပ်ပါတယ်။

အရင်ဆုံး အောက်ပါ Project structure ပါတဲ့ ZIP ကို Upload လုပ်ပါ။


text
nexus/
├── backend/
├── apps/mobile/
├── apps/dashboard/
├── contracts/
├── deploy/
├── scripts/
├── .github/
├── go.work
└── docs/
.env, private keys, service-account JSON, signing keystore/password စတဲ့ secrets တွေကို ZIP ထဲ မထည့်ပါနှင့်။ .env.example လို sample configuration တွေကိုသာ ထည့်ပါ။

ကျွန်တော့်ရဲ့ အဓိကဆုံးဖြတ်ချက်က Nexus ကို Flutter Native Android + Go BFF + PostgreSQL + Redis + R2/CDN အခြေခံနဲ့ တည်ဆောက်ပြီး၊ ပထမဆုံး Feed, Authentication, Chat ကို Production-ready ဖြစ်အောင်လုပ်ကာ Business/Dating/Revenue features တွေကို အဆင့်လိုက် တိုးချဲ့သွားဖို့ပါ။

Repository ZIP ရလာတာနဲ့ ပထမဆုံးလုပ်ရမယ့်အလုပ်က အဲဒီ source code ကို တကယ်ဖတ်ပြီး P0 Critical ပြဿနာတွေကို ဖော်ထုတ်ခြင်းဖြစ်ပါတယ်။