# Part 06 — Flutter Application

**Depends on:** 05
**Feeds:** 13, 14

The client is a Flutter app targeting Android first (Myanmar market), with iOS built when a macOS runner is available. This part defines the architecture, the tier-gated UX contract, and the build/signing path that produces a store-ready artifact.

---

## 1. Stack and principles

| Concern | Choice | Why |
|---|---|---|
| State | Riverpod (`flutter_riverpod`) | Testable, no BuildContext coupling, good async support |
| Navigation | `go_router` | Deep links, typed routes, guards |
| API | `graphql_flutter` + `graphql_codegen` | Typed operations from the contract |
| Storage (secrets) | `flutter_secure_storage` | Keystore/Keychain for refresh token + device key |
| Storage (cache) | `shared_preferences` (theme) + `drift` (offline queue) | Non-sensitive prefs vs durable queue |
| Images | `cached_network_image` | Disk cache, placeholders |
| Push | `firebase_messaging` | FCM |
| Auth | `google_sign_in`, `sign_in_with_apple` | Native providers |
| Media | `image_picker` (Android Photo Picker) + `flutter_image_compress` | No broad storage permission |
| L10n | `flutter_localizations` + ARB | Myanmar-first |
| Errors | `freezed` result types + centralized mapper | No raw exceptions in UI |

Principles:

1. **Server is truth for tier, points, and permissions.** The client only renders what the server returns.
2. **No location permission is requested.** The app must not declare `ACCESS_FINE_LOCATION` or `ACCESS_COARSE_LOCATION`.
3. **Offline-first for chat and drafts**, online-required for money.
4. **Every screen has loading, empty, error, and offline states.**
5. **No hardcoded user-facing strings.** ARB only.

---

## 2. Project structure

```text
apps/mobile/lib/
├── main_dev.dart
├── main_stg.dart
├── main_prod.dart
├── app/
│   ├── app.dart                 # MaterialApp.router, theme, locale
│   ├── router.dart              # go_router + guards
│   ├── bootstrap.dart           # DI overrides, crash handler, Firebase init
│   └── theme/
│       ├── tokens.dart          # colors, spacing, radii, typography
│       └── theme.dart           # light + dark ThemeData
├── core/
│   ├── env.dart                 # dart-define config
│   ├── graphql_client.dart      # links, auth, retry, errors
│   ├── token_store.dart
│   ├── device_key.dart
│   ├── secure_store.dart
│   ├── api_error.dart
│   ├── connectivity.dart
│   └── analytics.dart
├── features/
│   ├── auth/                    # welcome, sign-in, onboarding, device states
│   ├── home/                    # For You / Nearby tabs
│   ├── composer/                # 3/4-tab composer, media, points panel
│   ├── post/                    # detail, comments
│   ├── chat/                    # list, thread, offline queue
│   ├── discover/                # people, places, groups, business
│   ├── business/                # page, verification, boost, points
│   ├── dating/                  # gate, profile, candidates, matches
│   ├── profile/                 # own/other profile, referrals
│   ├── settings/                # theme, notifications, location, devices, delete
│   └── notifications/
├── graphql/
│   ├── ops/*.graphql
│   └── generated/
└── l10n/
    ├── app_en.arb
    └── app_my.arb
```

Feature folders contain `data/`, `domain/`, `presentation/` only when the feature is large; small features stay flat.

---

## 3. Flavors and configuration

`core/env.dart`:

```dart
enum Flavor { dev, stg, prod }

class Env {
  static const flavor = String.fromEnvironment('FLAVOR', defaultValue: 'dev');
  static const apiBase = String.fromEnvironment('API_BASE');
  static const wsBase = String.fromEnvironment('WS_BASE');
  static const googleServerClientId = String.fromEnvironment('GOOGLE_SERVER_CLIENT_ID');
  static const sentryDsn = String.fromEnvironment('SENTRY_DSN');

  static bool get isProd => flavor == 'prod';
  static bool get isDev => flavor == 'dev';
}
```

`android/app/build.gradle.kts` (excerpt):

```kotlin
android {
  namespace = "mm.nexus.app"
  defaultConfig {
    applicationId = "mm.nexus.app"
    minSdk = 24
    targetSdk = 35          // verify Play's current requirement at submission
    versionCode = flutterVersionCode.toInt()
    versionName = flutterVersionName
  }
  flavorDimensions += "env"
  productFlavors {
    create("dev")  { dimension = "env"; applicationIdSuffix = ".dev";  resValue("string", "app_name", "Nexus Dev") }
    create("stg")  { dimension = "env"; applicationIdSuffix = ".stg";  resValue("string", "app_name", "Nexus Stg") }
    create("prod") { dimension = "env"; resValue("string", "app_name", "Nexus") }
  }
  buildTypes {
    release {
      isMinifyEnabled = true
      isShrinkResources = true
      proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
    }
  }
}
```

Run commands:

```bash
flutter run --flavor dev -t lib/main_dev.dart \
  --dart-define=FLAVOR=dev \
  --dart-define=API_BASE=http://10.0.2.2:8080 \
  --dart-define=WS_BASE=ws://10.0.2.2:8080
```

Production values are injected by CI, never committed.

---

## 4. Bootstrap and auth

### 4.1 Startup sequence

```dart
Future<void> bootstrap() async {
  WidgetsFlutterBinding.ensureInitialized();
  FlutterError.onError = (d) => crash.report(d.exception, d.stack, fatal: true);
  PlatformDispatcher.instance.onError = (e, s) { crash.report(e, s, fatal: true); return true; };

  await Firebase.initializeApp();
  final secure = SecureStore();
  final tokens = TokenStore(secure);
  await tokens.load();                 // refresh token only; access is memory-only
  final deviceKey = await DeviceKey.ensure(secure);

  final client = await GraphQLClientFactory.create(
    env: Env.current, tokens: tokens, deviceKey: deviceKey,
  );
  runApp(ProviderScope(
    overrides: [
      graphQLClientProvider.overrideWithValue(client),
      tokenStoreProvider.overrideWithValue(tokens),
    ],
    child: const NexusApp(),
  ));
}
```

### 4.2 Device key

```dart
class DeviceKey {
  static const _key = 'nexus.device.key';
  static Future<String> ensure(SecureStore store) async {
    final existing = await store.read(_key);
    if (existing != null) return existing;
    final bytes = List<int>.generate(32, (_) => Random.secure().nextInt(256));
    final value = base64UrlEncode(bytes);
    await store.write(_key, value);
    return value;
  }
}
```

The raw key is sent only inside the TLS-protected auth request. It is never logged and never placed in analytics. The server stores `sha256(pepper || key)`.

### 4.3 Sign-in

```dart
Future<AuthResult> signInWithGoogle() async {
  final google = GoogleSignIn(serverClientId: Env.googleServerClientId);
  final account = await google.signIn();
  if (account == null) return AuthResult.cancelled();
  final auth = await account.authentication;
  final res = await api.post('/auth/google', {
    'idToken': auth.idToken,
    'device': await deviceInfo.payload(),
  });
  return handleAuthResponse(res); // tokens, onboarding, migration states
}
```

`handleAuthResponse` outcomes:

| Response | UI |
|---|---|
| `200`, `requiresOnboarding=false` | Home |
| `200`, `requiresOnboarding=true` | Onboarding (display name + custom ID) |
| `409 DEVICE_BOUND` | "This phone is linked to another account" → migrate (with cancel deadline) or use existing |
| `409 DEVICE_MIGRATION_LIMIT` | Support screen with copy + link |
| `403 ACCOUNT_SUSPENDED` | Suspension notice + appeal link |
| `429` | Backoff screen with retry |

### 4.4 Token handling

```dart
class AuthLink extends Link {
  AuthLink(this.tokens, this.refresh);
  final TokenStore tokens;
  final Future<bool> Function() refresh;

  @override
  Stream<Response> request(Request request, [NextLink? forward]) async* {
    var token = tokens.access;
    if (token == null || tokens.expiresSoon) {
      if (!await refresh()) {
        throw ApiException.unauthenticated();
      }
      token = tokens.access;
    }
    yield* forward!(request.withHeader('Authorization', 'Bearer $token'));
  }
}
```

- Access token lives in memory only.
- Refresh is single-flight: concurrent 401s wait on one refresh future.
- On `REFRESH_REUSE`/`UNAUTHENTICATED` after refresh, clear tokens and route to Welcome.
- Logout clears secure storage, cancels subscriptions, and clears the query cache.

### 4.5 Onboarding

- Display name 2–30 chars.
- Custom ID 4–16 lowercase alphanumerics; debounce 400 ms availability check; server unique index is truth.
- Township picker is mandatory (no free text).
- Age confirmation is **not** part of onboarding; it belongs to the Dating enable flow.

---

## 5. Tier gating (contract)

```dart
final viewer = ref.watch(viewerProvider).valueOrNull;
final isBusiness = viewer?.user.tier == Tier.business;
final business = viewer?.business;
final canUseBusinessTools = isBusiness && business?.status == BusinessStatus.active;
```

### 5.1 Composer tabs

```dart
List<ComposerTab> tabsFor(Viewer v) {
  final base = [ComposerTab.feeling, ComposerTab.photo, ComposerTab.nearby];
  final active = v.user.tier == Tier.business && v.business?.status == BusinessStatus.active;
  return active ? [...base, ComposerTab.business] : base;
}
```

Rules:

- Tier 1: exactly three tabs, 3-column grid.
- Tier 2: four tabs, 4-column grid; Business is always present when active.
- The grid uses an explicit `tier` state, not a removable CSS class (this was the v16 bug class).
- If the server returns `tier=business` but `business=null` or non-active, show three tabs and a "Finish business setup" banner. Never show a broken points panel.

### 5.2 Business composer

```
[Business] selected
  Reach:  ○ 0.4 km (4)   ● 0.8 km (8)   ○ 1.5 km (15)
  Your Points: 42
  Cost: 8 points · Remaining: 34
  [Post · 8 Points]  (disabled if balance < cost)
  "Contact Nexus to buy Points" (always visible)
```

Behavior:

1. On open and on reach change, call `priceBusinessPost(reachTenthsKm)` (debounced 250 ms).
2. Render server-provided `costPoints`, `balancePoints`, `canAfford`.
3. Submit sends `createBusinessPost` with a persisted idempotency key; on `POINTS_INSUFFICIENT`, refresh the wallet and show the buy sheet.
4. On success: close sheet, navigate Home → Nearby, prepend the returned post, show toast `Posted! 8 Points deducted. Remaining: 34`.
5. Never compute the cost locally as the source of truth; local math is only an instant preview until the quote arrives.

### 5.3 Settings → Business Mode

The prototype's switch maps to:

- If no business: "Become a business" → application flow (name, category, township, reach tier).
- If business exists: "Open business tools" → Business tab.
- Tier is not toggled by the user; it is a server state after approval. This prevents a free user from revealing a business surface that the API will reject anyway.

---

## 6. Location and privacy

- No location permissions in `AndroidManifest.xml` or `Info.plist`.
- Township selection from `appConfig.townships` (server-provided, active only).
- Nearby header: `Kamayut, Yangon` + note `Location saved at township level only — Kamayut. No GPS coordinates.`
- Changing township: Settings → Location → sheet → confirm. Rate limited 3/day; the client surfaces `RATE_LIMITED`.
- Group and event creation only accept the picker's township values.
- Analytics and crash reports must never include township as a free-form string; use the server enum/id in aggregate only (Part 12).

Android manifest (excerpt):

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  <uses-permission android:name="android.permission.INTERNET"/>
  <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
  <!-- No ACCESS_FINE_LOCATION / ACCESS_COARSE_LOCATION by design. -->
  <application android:usesCleartextTraffic="false" ...>
```

iOS `Info.plist`:

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>Nexus needs access to the photo you choose to attach to a post.</string>
<!-- No NSLocationWhenInUseUsageDescription. -->
```

---

## 7. Feeds

### 7.1 Home tabs

- **For You**: ranked feed; never contains `kind == BIZ` (server-enforced; client asserts in debug).
- **Nearby**: township feed; boosted business posts pinned first.
- Pull-to-refresh resets the cursor; infinite scroll requests the next page with `endCursor`.
- Cached first page shown instantly on cold start, then revalidated.

### 7.2 Post card

- Author avatar, name, township, relative time.
- Body with Myanmar line height 1.75; never apply `maxLines` without testing ascenders/descenders.
- Media: max 4, 4:5 aspect, `cached_network_image`, tap → viewer.
- Actions: like (optimistic + rollback), comment, share (system sheet), overflow (report/block/mute).
- Business post badge: shop name + "Business" chip; only rendered in Nearby.

### 7.3 Pagination state

```dart
@immutable
class FeedState {
  final List<Post> posts;
  final String? endCursor;
  final bool hasNext;
  final bool loadingMore;
  final Object? error;
}
```

Rules: dedupe by `id`; drop optimistic placeholders older than 2 minutes; never reorder a page after insertion except for a refresh.

---

## 8. Composer and media

Flow:

```
Pick image (Photo Picker) → compress to ≤ 1600 px / ≤ 2 MB
  → POST /media/presign
  → PUT to presigned URL (progress)
  → POST /media/complete
  → poll GET /media/{id} or await mediaReady subscription
  → enable Post when all media READY
```

```dart
Future<MediaRef> upload(File file) async {
  final bytes = await compress(file);
  final hash = base64Url.encode(sha256.convert(bytes).bytes);
  final presign = await api.presign(contentType: 'image/jpeg', bytes: bytes.length, sha256: hash);
  await http.put(Uri.parse(presign.uploadUrl), headers: presign.headers, body: bytes);
  await api.completeMedia(presign.mediaId);
  return await api.awaitReady(presign.mediaId, timeout: const Duration(seconds: 30));
}
```

Rules:

- Max 4 images per post; 10 MB server cap, 2 MB client target.
- If scan returns `QUARANTINED`, remove the media and show a neutral moderation message.
- Post body max 200 chars in the composer (server hard cap 500 for forward compatibility).
- Draft saved locally per composer type; cleared on successful post.
- Business post is disabled while quote is loading or `canAfford == false`.

---

## 9. Chat

### 9.1 Send path

1. Create `clientMsgId = uuidv7()` and persist the message in the local queue with status `sending`.
2. Insert optimistically in the thread (right-aligned).
3. Call `sendMessage` with `Idempotency-Key = clientMsgId`.
4. On success: mark `sent`, replace id with server id.
5. On network error: keep in queue, retry with exponential backoff (2s → 4s → 8s, cap 60s), forever until sent or user deletes.
6. On `NOT_MEMBER`/`BLOCKED`: mark `failed` and remove from the thread.

### 9.2 Receive path

- Subscribe `messageAdded(chatId)` while the thread is open.
- Deduplicate by `id` and `clientMsgId`.
- On reconnect: call `messages(chatId, after: lastCursor)` and merge.
- Mark read with `markChatRead` when the thread is visible and the app is foregrounded.

### 9.3 Offline

- Drift table `pending_messages(id, chat_id, client_msg_id, body, media_path, created_at, attempts)`.
- Queue survives app restart.
- No money operation is ever queued offline (business posts fail closed).

---

## 10. Growth and dating

### 10.1 Growth

- Discover → Groups: create CTA first, then group cards, then local events (only on the Groups tab).
- Create group: name, privacy, township (picker); success → group detail.
- Events: upcoming only by default; Interested toggles with optimistic state and server reconciliation.
- Profile → Refer a Friend: fetch `referral`, copy `inviteUrl`, share via system sheet. The link is `https://nexus.mm/i/<code>`.

### 10.2 Dating

- Entry requires an explicit 18+ confirmation sheet; copy is unambiguous and cannot be pre-checked.
- Enable call sends `ageConfirmed: true`; server records `age_confirmed_at`.
- Candidate cards show photo, display name, township, bio; no distance in metres.
- Like → if `matched`, show match screen and open thread.
- Thread shows opener allowance (`2 of 3 openers left`) and dormancy state.
- Report/block reachable from every dating surface within two taps.

---

## 11. Localization and typography

- `app_my.arb` is the source language; `app_en.arb` mirrors keys.
- CI fails if key sets differ.
- Noto Sans Myanmar (or the approved brand font) bundled; line height 1.75; no negative letter spacing.
- Test at `textScaleFactor` 1.0, 1.3, 2.0; layouts must not clip ascenders/descenders.
- Numbers/dates: `intl` with `my_MM` and `en_US`; MMK formatting `1,200 Ks`.
- Tone: plain, polite, second person; keep known terms (Dating, ID, Push) where translation confuses.

Seed keys (excerpt):

```json
{
  "@@locale": "my",
  "composer_business": "စီးပွားရေး",
  "points_balance": "သင့် Points: {balance}",
  "@points_balance": { "placeholders": { "balance": { "type": "int" } } },
  "points_cost": "ပို့စ်တင်ရန် {cost} Points",
  "points_insufficient": "Points မလုံလောက်ပါ",
  "points_contact": "Points ဝယ်ရန် Nexus ကို ဆက်သွယ်ပါ",
  "nearby_privacy": "တည်နေရာကို မြို့နယ်အဆင့်သာ သိမ်းဆည်းထားသည် — {township}။ GPS မသုံးပါ။",
  "dating_age_gate": "ချိန်းတွေ့ခြင်းကို အသက် ၁၈ နှစ်နှင့်အထက်သာ အသုံးပြုနိုင်သည်။",
  "error_offline": "အော့ဖ်လိုင်း ဖြစ်နေပါသည်"
}
```

---

## 12. Error, offline, and empty states

Every list screen implements:

| State | UI |
|---|---|
| Loading (first) | Skeleton, 3–5 rows |
| Loading (more) | Footer spinner |
| Empty | Illustration + one action |
| Error | Message + Retry (uses `requestId` in a details sheet) |
| Offline | Banner + cached content; actions that need network are disabled with explanation |

Global mapping:

```dart
String messageFor(ApiError e, AppLocalizations l) => switch (e.code) {
  'POINTS_INSUFFICIENT' => l.pointsInsufficient,
  'RATE_LIMITED' => l.errorRateLimited(e.retryAfter),
  'UNAUTHENTICATED' => l.errorSessionExpired,
  'OPENERS_EXHAUSTED' => l.datingOpenersExhausted,
  _ => l.errorGeneric,
};
```

---

## 13. Performance budgets

| Metric | Budget | How measured |
|---|---|---|
| Cold start to first frame | ≤ 1.5 s | `flutter run --profile` + DevTools |
| Cold start to cached feed | ≤ 2.5 s mid-range Android | Macrobenchmark |
| Scroll jank | < 1% frames > 16 ms | DevTools |
| Image memory | ≤ 80 MB for feed | DevTools |
| APK size (arm64) | ≤ 30 MB | `flutter build apk --analyze-size` |
| Chat send (online) p95 | ≤ 800 ms to `sent` | Instrumented |

Techniques: `const` constructors, `ListView.builder`, image resize on decode, isolate for image compression, avoid rebuilding the whole feed on like (scoped providers).

---

## 14. Testing

### 14.1 Unit

- Pricing preview matches server rules (table-driven).
- Cursor merge/dedupe.
- Error mapping.
- Token refresh single-flight.

### 14.2 Widget

- Composer tabs for free/business.
- Points panel disabled state.
- Nearby privacy copy with township.
- Onboarding validation.
- Chat optimistic bubble states.

### 14.3 Golden

- Login, feed, chat-offline at my-MM.
- **CI only** (Linux + bundled font). Local Windows runs show a known ~0.3–0.5% diff because the Myanmar font is absent; treat as environmental and **never regenerate goldens on Windows**.

### 14.4 Integration / E2E

- `integration_test/` against staging or a local API with seeded data.
- Flows: sign-in → onboarding → post → like → chat → business post → points insufficient → township change.
- Use a dedicated test account; never production.

### 14.5 Commands

```bash
flutter analyze --fatal-infos
dart format --output=none --set-exit-if-changed lib test
flutter test --exclude-tags=golden-my        # local Windows
flutter test                                 # CI (all, with font)
flutter build apk --debug
flutter build appbundle --release            # signing required
```

---

## 15. Android signing and release build

### 15.1 Keystore

Provisioned upload keystore; `android/key.properties` is gitignored:

```properties
storeFile=../keystore/nexus-upload.jks
storePassword=<from secret manager>
keyAlias=nexus
keyPassword=<from secret manager>
```

`build.gradle.kts`:

```kotlin
val keystoreProperties = Properties().apply {
  val f = rootProject.file("key.properties")
  if (f.exists()) f.inputStream().use { load(it) }
}
android {
  signingConfigs {
    create("release") {
      if (keystoreProperties.isNotEmpty()) {
        storeFile = file(keystoreProperties["storeFile"] as String)
        storePassword = keystoreProperties["storePassword"] as String
        keyAlias = keystoreProperties["keyAlias"] as String
        keyPassword = keystoreProperties["keyPassword"] as String
      }
    }
  }
  buildTypes {
    getByName("release") {
      signingConfig = signingConfigs.getByName("release")
    }
  }
}
```

**Fail closed:** if `key.properties` is missing, the release build must fail, not fall back to the debug key.

### 15.2 Build

```bash
flutter build appbundle --release --flavor prod -t lib/main_prod.dart \
  --dart-define=FLAVOR=prod \
  --dart-define=API_BASE=https://api.nexus.mm \
  --dart-define=WS_BASE=wss://api.nexus.mm \
  --obfuscate --split-debug-info=build/symbols
```

### 15.3 Verify

```bash
"$ANDROID_HOME/build-tools/36.0.0/apksigner.bat" verify --print-certs \
  build/app/outputs/flutter-apk/app-prod-release.apk
```

Expected signer: `CN=Golden Goal, O=NEXUS, C=MM`, SHA-256 `76cefa0bd66dbec47838d0b0770ea0942bf89881a8a9f00a461b04c7f689a79f` (the 2026-11-20 upload key). A `C=US, O=Android, CN=Android Debug` signer means signing was bypassed.

`jarsigner -verify -certs build/app/outputs/bundle/prodRelease/app-prod-release.aab` for the bundle.

**Back up the keystore** outside the repo and in the secret manager. Losing it breaks the update path unless Play App Signing can reset the upload key.

---

## 16. Push notifications

```dart
Future<void> initPush(String deviceId) async {
  final settings = await FirebaseMessaging.instance.requestPermission();
  if (settings.authorizationStatus != AuthorizationStatus.authorized) return;
  final token = await FirebaseMessaging.instance.getToken();
  if (token != null) {
    await api.registerPushToken(token: token, provider: 'fcm', deviceId: deviceId);
  }
  FirebaseMessaging.instance.onTokenRefresh.listen((t) async {
    await api.registerPushToken(token: t, provider: 'fcm', deviceId: deviceId);
  });

  FirebaseMessaging.onMessage.listen((m) {
    // Foreground: show in-app banner; do not display content on lock screen.
  });
  FirebaseMessaging.onMessageOpenedApp.listen((m) => router.handlePush(m.data));
}
```

Payload contract (data-only preferred): `{ "type": "chat", "chatId": "...", "refId": "..." }`. The app fetches content after auth. Never include message text or reporter identity in the push payload.

Android channel: `nexus_messages` (high importance), `nexus_system` (default). Respect `notif_push`, `notif_sounds`, quiet hours.

---

## 17. Deep links

| Link | Destination |
|---|---|
| `https://nexus.mm/u/<customId>` | Profile |
| `https://nexus.mm/p/<postId>` | Post detail |
| `https://nexus.mm/i/<code>` | Referral redeem (after auth) |
| `https://nexus.mm/b/<businessId>` | Business page |
| `https://nexus.mm/c/<chatId>` | Chat (auth required) |

Android App Links require `/.well-known/assetlinks.json` on the domain with the **Play App Signing certificate** SHA-256 (not the upload key). iOS requires `apple-app-site-association` and the Associated Domains entitlement. Details in Part 14.

`go_router` guards: unauthenticated deep links are stored as `pendingLocation` and replayed after onboarding.

---

## 18. Accessibility

- Minimum tap target 48×48 dp.
- Semantic labels on icon-only buttons (like, comment, share, back).
- Contrast ≥ 4.5:1 for body text in both themes.
- Dynamic type up to 2.0 without clipping; test the composer and settings rows.
- Screen-reader order matches visual order; sheets trap focus and restore on close.
- Respect `MediaQuery.disableAnimations`.

---

## 19. Crash and analytics

- Crash: Sentry (or Firebase Crashlytics) with `user_id` hashed, no content, no township plaintext.
- Analytics: Part 12 taxonomy only; no free text, no message bodies, no precise location.
- Release builds: `--obfuscate --split-debug-info`; upload symbols to the crash service in CI.

---

## 20. App release checklist

- [ ] Version bumped (`pubspec.yaml`) and `versionCode` strictly increasing.
- [ ] `flutter analyze --fatal-infos` clean.
- [ ] All tests green in CI, including goldens with the bundled Myanmar font.
- [ ] Release build signed with the upload key; `apksigner verify --print-certs` matches.
- [ ] No location permissions in the merged manifest (`aapt dump permissions`).
- [ ] Cleartext traffic disabled; only HTTPS/WSS endpoints.
- [ ] Deep-link `assetlinks.json` matches the Play signing certificate.
- [ ] Privacy policy URL live and linked in-app and in the store listing.
- [ ] Account deletion reachable in-app (Settings → Account) and via a web URL for store compliance.
- [ ] Crash-free smoke run on a low-end Android device.
- [ ] Symbols uploaded; mapping file archived.
- [ ] AAB uploaded to the correct track (internal → closed → production).

---

**Next:** [07-SUPER-DASHBOARD.md](07-SUPER-DASHBOARD.md)
