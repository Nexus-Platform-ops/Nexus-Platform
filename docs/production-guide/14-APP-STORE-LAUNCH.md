# Part 14 — App Store Launch (Google Play + App Store)

Version: 1.0 · Date: 2026-12-05
Depends on: Part 06 (Flutter build/signing), Part 09 (mobile CI), Part 11 (points economy), Part 13 (G8).
Owner: mobile lead + product owner. Store console actions are **owner-run** (no agent logs into Google/Apple dashboards); this part is the exact procedure and the copy to paste.

This part takes the signed build from CI and puts it in front of users: account setup, app content declarations, listing assets, testing tracks, staged rollout, iOS review preparation, deep links, push, updates, and rejection handling. It also flags the one compliance decision that must be settled **before** submission, because it can invalidate the launch plan.

---

## 0. The payments-policy gate (resolve before submission)

Nexus sells **Nexus Points** that are consumed in-app (boosts) and a verification service. Both stores have rules about how digital goods and in-app services may be sold.

**Google Play Payments policy** requires apps distributed on Play that sell digital goods or services consumed in the app to use **Google Play's billing system**. "Advertising/boost credits" bought in-app and spent in-app is the classic case this policy targets. **Apple App Store guideline 3.1.1** is stricter: digital features consumed in the app must use **In-App Purchase**, and apps may not direct users to buy outside the app (anti-steering).

The launch plan in Part 11 is *manual voucher settlement* ("Contact Nexus to buy Points"). If that CTA stays inside the store apps, a reviewer can reject on payments policy, and the "contact us to pay outside" flow can be treated as steering.

**Decision required (record in the decision register before G8):**

| Option | What it means | Cost / risk | Recommendation |
|---|---|---|---|
| **A. Store billing for points** | Implement Play Billing + StoreKit for bundles; server verifies purchase tokens/receipts; vouchers remain an offline/agent channel not promoted in-app | Development of two billing adapters, ~2–3 weeks; 15–30% store fee | **Recommended** for store distribution |
| **B. Sell only outside the apps** | Points purchasable on a web dashboard/sales call; apps only spend and show balance; no purchase CTA, no link | Lower fee, but Play/Apple may still view in-app consumption as requiring billing; anti-steering risk on iOS; weaker conversion | Acceptable only with written policy review and a payments-counsel opinion |
| **C. B2B "advertising services" positioning** | Argue boosts are advertising services sold to businesses, not digital content | Uncertain; reviewers apply policy case-by-case; rejection risk remains | Not sufficient alone |

If the owner chooses B or C, the store listing, in-app copy, and review notes must be reviewed by counsel, and the team must accept a rejection risk that can delay launch. If A is chosen, §10 defines the billing adapter contract that reuses the Part 11 ledger (the points credit is identical; only the funding step changes), and the manual voucher path continues for agents/offline.

**Do not submit a build whose purchase flow contradicts the chosen option.** A rejection costs days and a resubmission resets review position.

---

## 1. Store accounts and identifiers

### 1.1 Google Play

| Item | Value / action |
|---|---|
| Developer account | Prefer **organization** account (company documents, D-U-N-S). Personal accounts created after Nov 2023 must run closed testing with **12 testers for 14 continuous days** before production access. |
| Account verification | Identity + payments profile; organization verification can take days — start 3 weeks before launch |
| App ID (package) | `mm.nexus.app` (immutable once published) |
| Play App Signing | Enroll; Google holds the app signing key, we hold the **upload key** |
| Upload keystore | `CN=Golden Goal, O=NEXUS, C=MM`; SHA-256 `76cefa0bd66dbec47838d0b0770ea0942bf89881a8a9f00a461b04c7f689a79f`; backed up offline in two locations |
| API access | Service account with Play Developer API scope for CI uploads (`release.yml`/`mobile-release.yml`) |
| Target API level | Meet Play's current requirement (35+ at time of writing — verify in Console before each release) |

```bash
# Verify the upload keystore before every release (expected SHA-256 above)
keytool -list -v -keystore "$UPLOAD_KEYSTORE" -alias nexus-upload -storepass "$KEYSTORE_PASS" \
  | grep -i 'SHA256:'
# Verify the built artifact is signed by the expected upload cert
apksigner verify --print-certs build/app/outputs/bundle/release/app-release.aab | head
```

### 1.2 App Store

| Item | Value / action |
|---|---|
| Program | Apple Developer Program (organization), agreements + tax/banking complete |
| Bundle ID | `mm.nexus.app` (must match Android for link consistency, though not required) |
| Team ID | Recorded in App Store Connect; used in AASA |
| Certificates | Distribution cert + provisioning via App Store Connect API key in CI (no manual Xcode on Windows) |
| Build pipeline | macOS CI runner: `flutter build ipa --export-method app-store`, upload with `fastlane pilot` |
| App record | Name, SKU `NEXUS-MM-001`, primary language English (U.S.), additional Myanmar |
| Age rating | 17+ (UGC + dating) — confirm via questionnaire |
| Encryption | `ITSAppUsesNonExemptEncryption = false` (standard TLS only) |

No local Xcode exists on the primary workstation (Windows). All iOS builds, archives, and uploads happen on the macOS CI runner; a local simulator is optional and not a gate.

---

## 2. App content declarations (Play Console → App content)

Complete every section; an incomplete declaration blocks review.

### 2.1 Privacy policy and deletion

- **Privacy policy URL:** `https://nexus.mm/privacy` — public, no login, covers device binding, township-level location, retention, analytics, deletion, contact.
- **Account deletion URL:** `https://nexus.mm/account/delete` — public web form (or instructions) that works without the app, plus the in-app path Settings → Account → Delete.
- Both pages must match the app's actual behavior (Part 08 §privacy policy). A mismatch is a common rejection cause.

### 2.2 Data safety (Play) — mapping to reality

| Play category | Collected? | Purpose | Shared? | Notes |
|---|---|---|---|---|
| Personal info → Email address | Yes | Account management | No (processors under contract only) | Stored as a hash in `oauth_identities`; declare "collected" because it is obtained at sign-in |
| Personal info → Name | Yes (display name) | Account, profile | No | User-chosen nickname, not legal name |
| Photos and videos | Yes | App functionality (posts, dating photos, verification evidence) | No | User-initiated upload |
| Messages | Yes | App functionality (chat) | No | In-app chat only |
| App activity → Other actions | Yes | Analytics, personalization | No | Events in Part 12, no content |
| Device or other IDs | Yes | Account security (device binding), fraud prevention | No | Device key hash, not advertising ID |
| Location → Approximate | **No** | — | — | No location permission is requested; township is a self-entered profile field, not device-derived. If a reviewer asks, explain this distinction in the review notes |
| Financial info | No (card data never touches us) | — | — | Purchases handled by store billing or offline agent |
| Contacts / Calendar / SMS | No | — | — | Never requested |

Other declarations: **no ads**, **no news app**, **not designed for children**, **target audience 18+**, **financial features: in-app purchases** (if option A), **government app: no**. Encrypted in transit: **yes**. Users can request deletion: **yes**.

### 2.3 Content rating (IARC questionnaire)

Answer truthfully: user-generated content (yes), users can interact (yes), shares user location (no), digital purchases (yes/no per option), dating/romance (yes), mature language possible in UGC (yes), moderation/reporting in place (yes). Expected result: **Mature 17+ / 18+**. Do not under-declare; a rating correction after launch is visible and slow.

### 2.4 App access (reviewer credentials)

Login is required, so provide review credentials in **App access → All functionality is restricted**:

- A dedicated **review account** created in production (not staging), with a pre-completed profile, no personal data, and a stable password stored in the console field (this is a store-managed secret, not a repo secret).
- Steps: "Sign in with Google using the provided account" — but Google sign-in with a provided password is awkward for reviewers. Provide an **email/password review path** if supported, or a review-only sign-in code. If only Google/Apple are supported, supply a Google test account with 2FA disabled and explicit instructions; test the flow yourself from a clean device before submitting.
- If Business features are part of the review, ensure the review account has business mode available or document that it requires a voucher code, and provide a **review voucher** valid for the review period (single-use, logged).

---

## 3. Listing assets and copy

| Asset | Spec | Notes |
|---|---|---|
| App icon | 512×512 PNG, 32-bit, no alpha | Use the custom Nexus logo PNG; never a Material icon |
| Feature graphic | 1024×500 PNG/JPEG | Logo + one line; no device frame required |
| Phone screenshots | 2–8, 1080×1920 (16:9) or 1080×2400 | Real app screens, Light theme primary; include Myanmar UI |
| 7" / 10" tablet | Optional | Skip unless tablet layouts are tested |
| Short description | ≤80 chars | "Myanmar's local social app — share, chat, and discover nearby." |
| Full description | ≤4,000 chars | Features, safety, privacy; no superlatives, no "best", no competitor claims |
| Title | ≤30 chars | "Nexus — Myanmar Social" |
| Category | Social | Tags: social, local, chat |
| Contact | support@nexus.mm, https://nexus.mm | Monitored |
| Privacy policy | URL above | Required |

Screenshot set (in order): onboarding ID check, Home feed with a local post, Nearby with township pill and a business post, composer with 3 tabs, business composer with points quote, chat thread, safety settings (block/report), dark theme. Capture on a 1080×1920 device with demo data only; no real names, no real phone numbers, no location beyond township.

Localization: default `en-US`; add `my-MM` listing with translated short/full description. Keep product terms (Nexus, Points) untranslated.

---

## 4. Build, sign, and upload

### 4.1 Android

```bash
# CI (mobile-release.yml) — versionCode must be monotonic
flutter build appbundle --release --flavor prod \
  --build-name=1.0.0 \
  --build-number=$((10000 + GITHUB_RUN_NUMBER)) \
  --dart-define=API_URL=https://api.nexus.mm/graphql \
  --dart-define=SENTRY_DSN="$SENTRY_DSN"

# Local verification of the AAB (optional, no upload)
bundletool build-apks --bundle=build/app/outputs/bundle/release/app-release.aab \
  --output=/tmp/nexus.apks --ks="$UPLOAD_KEYSTORE" --ks-key-alias=nexus-upload \
  --ks-pass=env:KEYSTORE_PASS
bundletool install-apks --apks=/tmp/nexus.apks
```

CI uploads to the **internal** track first via the Play Developer API, then promotes to closed testing. Never upload manually from a laptop; the CI artifact is the only artifact reviewed.

Version rule: `versionCode = 10000 + CI run number` (monotonic, never reused); `versionName` semantic (`1.0.0`, `1.0.1`, `1.1.0`). A hotfix increments patch and versionCode.

### 4.2 iOS

```bash
# macOS CI only
flutter build ipa --release --flavor prod \
  --build-name=1.0.0 --build-number=$((10000 + GITHUB_RUN_NUMBER)) \
  --dart-define=API_URL=https://api.nexus.mm/graphql \
  --export-method app-store

fastlane pilot upload --ipa build/ios/ipa/Nexus.ipa --skip_wait_for_build_processing
```

TestFlight: internal testers first (team), then external (requires Apple beta review for the first build). External testing is optional; production review is the gate.

---

## 5. Testing tracks and the 12-tester rule

### 5.1 Play track plan

| Track | Who | Duration | Purpose |
|---|---|---|---|
| Internal | Team (≤100) | Continuous | Smoke each build |
| Closed | 12+ external testers (real Google accounts) | **14 continuous days** for personal accounts | Satisfy production-access requirement; collect crash/UX data |
| Open (optional) | Public opt-in | 1–2 weeks | Wider soak before production |
| Production | Staged rollout | 5% → 25% → 50% → 100% | Real traffic with halt criteria |

Track the 12 testers in a sheet: email, opt-in date, device, last active. The 14-day clock only counts while **12 testers remain opted in**; a tester leaving can reset the requirement. Recruit 15 to have margin, and remind them to open the app during the window.

Closed-test feedback is triaged like production: S1/S2 block the production rollout; S3/S4 go to backlog. The track's crash reports and ANRs are reviewed daily.

### 5.2 Production staged rollout

Start at **5%** for 24–48h. Halt if any of:

- crash-free sessions < 99.5% (Android vitals) or crash rate > 1%,
- ANR rate > 0.5%,
- a new S1/S2 bug in reviews or support,
- API 5xx correlated with the new version,
- rating drop > 0.3 stars in 48h.

Promote 5 → 25 → 50 → 100 with the same observation window. Halt is immediate in Console (owner-run); the previous version is already available to users who have not updated, and the server supports the previous two app versions (Part 05 compatibility policy).

### 5.3 iOS phased release

App Store Connect phased release: 1 day at 1%, 2%, 5%, 10%, 20%, 50%, 100% over 7 days. Pause anytime. The same halt criteria apply; iOS crash data arrives via TestFlight/App Store Connect and the crash SDK.

---

## 6. Deep links and universal links

### 6.1 Android App Links

Host `https://nexus.mm/.well-known/assetlinks.json` (no redirects, `Content-Type: application/json`):

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "mm.nexus.app",
    "sha256_cert_fingerprints": [
      "<PLAY_APP_SIGNING_CERT_SHA256_FROM_CONSOLE>",
      "76:CE:FA:0B:D6:6D:BE:C4:78:38:D0:B0:77:0E:A0:94:2B:F8:98:81:A8:A9:F0:0A:46:1B:04:C7:F6:89:A7:9F"
    ]
  }
}]
```

**Critical:** once Play App Signing is enabled, the certificate users' devices see is Google's **app signing** cert, not the upload cert. The fingerprint above in angle brackets must be copied from Play Console → App integrity → App signing key certificate. Including only the upload key breaks App Links in production while working in internal testing (which uses the upload cert). Include both.

Verify after install:

```bash
adb shell pm get-app-links mm.nexus.app
# expect: verified
curl -s https://nexus.mm/.well-known/assetlinks.json | jq .
```

### 6.2 iOS Universal Links

`https://nexus.mm/.well-known/apple-app-site-association` (no extension, `application/json`):

```json
{
  "applinks": {
    "apps": [],
    "details": [{
      "appID": "<TEAM_ID>.mm.nexus.app",
      "paths": ["/p/*", "/u/*", "/b/*", "/invite/*"]
    }]
  }
}
```

Paths mirror Android: posts, profiles, business pages, invite links. Test with `swcutil` on a device or by tapping a link in Notes; the simulator is unreliable for AASA.

### 6.3 Fallback

Every link host serves an HTML fallback with store badges and a web preview where safe (post preview without private data). A link opened without the app must not 404.

---

## 7. Push notifications

| Platform | Setup | Storage |
|---|---|---|
| Android | FCM project; `google-services.json` injected in CI (not committed); notification channel `messages`/`matches`/`system` | Device token in `identity.devices.push_token` |
| iOS | APNs auth key `.p8` + Key ID + Team ID uploaded to FCM (or direct APNs from the Go worker); `aps-environment` entitlement | Same table |

Permission is requested **after** the first meaningful action (e.g., after sending a first message), never at launch. Denied permission must not block any feature. Server-side, a failed token marks the device `push_enabled=false`; token refresh updates the row. Deep link payload opens the relevant screen.

Notification copy is localized; no message content in the notification body by default (privacy), only "New message from <display name>". Dating notifications are generic ("New match") and never reveal profile details on the lock screen.

---

## 8. In-app updates and minimum version

The server exposes `AppConfig { minSupportedVersion, latestVersion, updateUrl }`. On launch and resume:

- `version < minSupportedVersion` → blocking screen "Update to continue" with store link (the app is unusable until updated; used only for security/data-format breaks).
- `version < latestVersion` → dismissible prompt (Android: Play Core flexible/immediate update; iOS: store link).

Set `minSupportedVersion` to the oldest version the API still supports (N−2). Raising it is a production change requiring the owner's approval and a support macro (users on old versions may be locked out).

---

## 9. Review preparation and rejection handling

### 9.1 Review notes (paste into both consoles)

```text
Nexus is a Myanmar-first local social app. Sign-in is Google or Apple only; there is no
guest mode by design (one phone = one account). After sign-in, onboarding requires a
display name and a unique custom ID.

Review account: <email>, password <in the console field>. The account is pre-onboarded.
Business features: tap Settings > Business Mode to enable, then the + button shows a
Business tab. A review voucher code is provided below; redeem it under Business > Points.
Review voucher: NX-REVIEW-XXXX (valid until <date>, single use).

Location: the app requests NO device location permission. "Township" is a self-entered
profile field used to scope Nearby; no GPS coordinates are collected or stored.

Payments: <choose one>
  A) Points are purchased through Google Play Billing / In-App Purchase.
  B) Points are sold to businesses offline by our sales team; the app only displays the
     balance and lets the business spend it. There is no purchase flow in the app.

Safety: every post and message has Report/Block. Reports with a minor-safety category are
routed to a human within 30 minutes. Account deletion is available in-app and at
https://nexus.mm/account/delete.
```

### 9.2 Common rejection causes and fixes

| Guideline | Cause | Fix |
|---|---|---|
| Play payments / Apple 3.1.1 | Buying points in-app outside store billing | Choose option A or remove the purchase path (§0) |
| Apple 1.2 (UGC) | No report/block, no moderation contact, no filtering | Ensure report/block on every surface, published contact, moderation runbook; mention in notes |
| Apple 4.8 | Third-party login without an equivalent privacy option | Apple sign-in is offered alongside Google (already required) |
| Apple 5.1.1 | Privacy policy missing or mismatched | Policy URL live, matches data safety answers |
| Play data safety mismatch | Declared "no location" while collecting township | Explain township is self-entered profile data; keep answers consistent |
| Crashes on launch (2.1) | Reviewer device/OS not tested | Test on a clean device with release build; check ProGuard/R8 rules; verify no debug-only API |
| Account deletion | No web deletion path | Publish the URL and link it in-app |
| Minimum functionality (4.2) | App looks like a prototype | Ship complete flows: onboarding, feed, post, chat, business; no "coming soon" placeholders |
| Screenshot mismatch | Screenshots show features not in build | Capture from the submitted build |
| Dating without safeguards | 18+ gate or moderation unclear | Document age gate, report path, blocking in review notes |

**Rejection procedure:** read the cited guideline and the reviewer message; reproduce; fix and resubmit with a reply that quotes what changed (build number, screen); appeal only when the rejection misapplies policy, and include evidence (screens, policy text). Keep a log in `docs/launch/reviews.md` with date, guideline, cause, fix, resubmission build, outcome. Do not argue with reviewers in the submission notes.

---

## 10. Store billing adapter (if option A is chosen)

The ledger does not change: a purchase credits the same wallet with the same idempotency discipline. Only the funding event differs.

```go
type StoreBilling interface {
    // VerifyPurchase validates the purchase token/receipt with Google/Apple and returns
    // a normalized result. Must be called server-side; never trust the client.
    VerifyPurchase(ctx context.Context, productID, token string) (Purchase, error)
    // Acknowledge marks the purchase consumed/acknowledged within the store's deadline.
    Acknowledge(ctx context.Context, p Purchase) error
}

type Purchase struct {
    Provider      string // "googleplay" | "appstore"
    ProductID     string // pts_100 | pts_300 | pts_1000
    TransactionID string // store-unique; idempotency key source
    PurchasedAt   time.Time
    AmountMMK     int    // from the product catalog, not the client
    Valid         bool
}
```

Flow: client completes store purchase → sends token/receipt to `confirmStorePurchase` → server verifies with the store API → inserts `market.payment_events(provider, provider_event=transactionID)` `ON CONFLICT DO NOTHING` → credits wallet with `idempotency_key='store:'||transactionID` → acknowledges the purchase (Google requires acknowledgment within 3 days; Apple: finish the transaction) → returns balance. Refunds arrive via RTDN/App Store Server Notifications; handle with a compensating entry (Part 11 §8), never by editing the wallet.

Store fees (15–30%) must be reflected in bundle pricing or accepted as a margin reduction; do not raise in-app prices above the web/agent price in a way that violates parity rules — confirm current policy before pricing.

---

## 11. Launch checklist (both stores)

**Accounts and access**

- [ ] Play organization account verified (or personal account + 12 testers/14 days planned)
- [ ] App Store agreements, tax, banking complete
- [ ] Play App Signing enrolled; app signing SHA-256 recorded
- [ ] CI service account can upload to internal track
- [ ] iOS distribution cert + API key working on macOS runner

**Compliance**

- [ ] Payments option chosen and build matches it (§0)
- [ ] Privacy policy and deletion URLs live and accurate
- [ ] Data safety / App Privacy answers reviewed against the data map
- [ ] Content rating questionnaire complete (18+/17+)
- [ ] Target audience 18+; no child-directed features
- [ ] Review account + review voucher ready and tested from a clean device

**Product**

- [ ] All G0–G8 gates closed (Part 13)
- [ ] No placeholder or "coming soon" surfaces in the reviewed build
- [ ] Report/block on every UGC surface; moderation staffing live
- [ ] Account deletion works in-app and on the web
- [ ] Deep links verified with the Play signing cert
- [ ] Push works on both platforms after permission grant
- [ ] Min-version gate tested

**Store presence**

- [ ] Icon, feature graphic, 8 screenshots (real build), Myanmar listing
- [ ] Short/full description within limits, no superlatives
- [ ] Support email monitored; website live

**Rollout**

- [ ] Internal smoke passed
- [ ] Closed testing (12 testers, 14 days) complete if required
- [ ] Staged rollout plan and halt criteria agreed
- [ ] Rollback: previous build available; server supports N−2
- [ ] On-call and status page active (Part 10)

---

## 12. Definition of done

1. Both apps are approved and live in production tracks with a completed staged rollout.
2. The payments decision is recorded and the shipped build's purchase flow matches it.
3. Data safety / App Privacy declarations match the implemented data map, verified by a second reviewer.
4. App Links verify with the Play app signing certificate; Universal Links work from a real device.
5. Push delivers on both platforms with permission granted after first action; denial does not block features.
6. A rejected-build log exists and every rejection has a documented fix.
7. Versioning, min-version, and N−2 server compatibility are proven by installing the previous two builds against production.

Evidence: `docs/launch/store-submissions.md` (dates, build numbers, review outcomes), `docs/launch/reviews.md`, and the signed G8 file (Part 13).
