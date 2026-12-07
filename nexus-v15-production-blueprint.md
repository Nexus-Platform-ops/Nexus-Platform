# Nexus v15 — Production-Ready Blueprint (Handoff)

**Version:** v15 · 2026-12-05
**Prototype files:** `nexus-social-shell-v15.html` (source), `nexus-social-shell-v15.min.html` (minified)
**Purpose:** Final prototype before development handoff for a two-tier app (free users + business owners).
**Scope discipline:** v15 adds only tier enforcement, township-level location privacy, QA tier presets, and handoff documentation. No payment, GPS, backend, or auth changes.

---

## 1. Architecture snapshot

| Area | Implementation |
|---|---|
| Shell | Single-file HTML SPA, simulated `.device` frame, `.screen`/`.screen.active`, hash routing via `go(screen, force)` |
| Theming | Semantic CSS custom properties; light `:root` + `[data-theme="dark"]`; no raw hex outside token blocks |
| Sheets / toasts | `.sheet.show` + backdrop; `toast(message, action?, onAction?)` |
| Composer | `#sheet`, `#typeGrid` with `data-type` = `feel` / `photo` / `loc` / `biz` |
| For You feed | `#feedList` (`.post-card`), ranked by `scorePost()` / `applyFeed()` |
| Nearby feed | `#nearbyFeed` → `#nearbyFeedList` (`.nf-card[data-kind]`) |
| Business page | `#business-page`, mode-gated panels `.biz-mode-only` |
| Local persistence | `nexus-biz-mode` (`on`/`off`), `nexus-township` (township string), `nexus-theme` |
| Demo wallet | `let bizPoints = 50;` — in-memory, resets on reload |

Preserved comment markers for diffing: `// v15-TIER1`, `// v15-TIER2`, `// v15-GROWTH`, `// v15-REVENUE`, `// v15-LOCATION` (plus the v9–v14 markers).

---

## 2. Tier 1 — Normal user flow (free)

**Intent:** simple, uncluttered, zero monetisation UI.

1. User opens Home. Business Mode is OFF (`nexus-biz-mode` missing/`off`).
2. Composer opens with three tabs only: **Feeling · Photo · Nearby**. The Business tab is hidden (`#typeGrid.biz-off`, `grid-template-columns: repeat(3,1fr)`).
3. No Points UI exists in any Tier 1 surface.
4. Publishing a normal post inserts it at the top of **For You** (`#feedList`), exactly as v10 defined.
5. Business posts can never appear in For You. Composer business posts are inserted into `#nearbyFeedList` only, and `applyFeed()` defensively hides any `[data-biz="1"]` card in For You.

**Acceptance**
- No `.biz-panel`, no Points balance, no Business tab visible.
- Normal post → For You, no deduction, toast "Posted · visible to people within 2 km".
- Feed layout, post actions, navigation unchanged from v14.

---

## 3. Tier 2 — Business owner flow

### 3.1 Activating the tier
- QA toggle `#bizModeToggle` ("Business Mode: OFF/ON") or the v15 stage chip **Tier 2 — Business Owner**.
- State persists in `localStorage['nexus-biz-mode']`.
- ON → 4-up composer grid, Business tab visible, Business Page tools visible.

### 3.2 Composer (Business)
1. Open composer → tap **Business**.
2. Points panel shows:
   - `Your Points: 50`
   - Shop selector: Shwe Kyaung Coffee (0.8 km), Kamayut Night Market (1.5 km), Home Cafe & Bakery (0.4 km)
   - Distance rule line, e.g. `Reach: 1 km = 10 Points. Selected shop: 0.8 km = 8 Points.`
   - `Contact Nexus to buy Points` (demo CTA)
3. Submit label is live: `Post · <cost> Points`; disabled with `Not enough Points` when wallet < cost.
4. On Post:
   - Deduct `cost` from `bizPoints`.
   - Close sheet, navigate Home, switch to **Nearby**, insert the business post at the top of `#nearbyFeedList`.
   - Toast: `Posted! <cost> Points deducted. Remaining: <wallet>`.
5. Insufficient funds: Post disabled, label `Not enough Points`, Contact Nexus remains visible.

### 3.3 Business Page (mode ON only)
| Control | Behaviour |
|---|---|
| Verify Page (`#bizVerifyBtn`) | Toast: "Verification costs 10,000 MMK. Contact Nexus." Hidden once `bizPageVerified` is true (demo state, default false) |
| Boost Post (`#bizBoostBtn`) | Toast: "Boost costs 50 Points. Contact Nexus." |
| Write a business post | Opens the composer sheet |

Turning Business Mode OFF hides both panels (`.biz-mode-only[hidden]`).

---

## 4. Points system logic

**Demo constants**
```js
let bizPoints = 50;                    // wallet, demo only
const BIZ_POINT_PER_KM = 10;           // pricing rule
const BIZ_SHOPS = [
  { name: 'Shwe Kyaung Coffee',   km: 0.8 }, // cost 8
  { name: 'Kamayut Night Market', km: 1.5 }, // cost 15
  { name: 'Home Cafe & Bakery',   km: 0.4 }  // cost 4
];
cost = Math.round(shop.km * BIZ_POINT_PER_KM);
```

**Posting invariants**
1. `canPost = wallet >= cost`.
2. On success, the deduction happens before the feed insert, so the toast always matches the new balance.
3. The quoted cost in the button label, the rule line, and the deduction toast must be the same value.
4. Business posts are excluded from For You at both insert time and render time.

**Production handoff notes (not implemented here)**
- Replace the in-memory wallet with a server-side ledger; deduct and create the post in one transaction with an idempotency key.
- Points are purchased offline in v15; a real wallet must never trust a client balance.
- Keep `cost(shop)` server-authoritative; the client only previews it.

---

## 5. Growth features (free for both tiers)

| Feature | Where | Behaviour |
|---|---|---|
| Create a group | Top of Discover → Groups (`#dsList` first child) | Toast "Group creation coming soon." |
| Refer a Friend | Profile, directly below the bio (`#referCard`) | "Share Invite Link" → toast "Invite link copied!" |
| Local Events | Discover → Groups, below group cards (`#dsEvents`) | Two demo events with dates; **Interested** toggles independently and toasts |

Visibility rules: events render only on the Groups tab; hidden on People, Places, and Business. The create CTA is the first Groups item. Growth features are independent of Business Mode and Points.

Production notes:
- Group create should capture name, privacy, and **township** only (see §6).
- Referral links should be signed server-side; the prototype only copies a demo link.
- Event interest should be an authenticated join record, unique per user/event.

---

## 6. Revenue features (B2B, demo-only)

| Stream | Trigger | Copy / value | Demo behaviour |
|---|---|---|---|
| Points selling | Contact Nexus in Points panel | Custom | Toast only; no checkout |
| Page verification | Verify Page button | 10,000 MMK one-time | Toast only; `bizPageVerified` flag is demo state |
| Post boost | Boost Post button | 50 Points per post | Toast only; no wallet debit |

Guardrails for implementation:
- All three flows are initiated from surfaces that only render in Business Mode.
- No real payment SDK, card form, or wallet API exists in the prototype.
- Verification and boost must be server-verified entitlements, not UI flags.

---

## 7. Location privacy rules

**Hard rules**
1. Store **township-level strings only**, e.g. `"Kamayut, Yangon"`.
2. Never store or transmit GPS coordinates, lat/lng pairs, or precise addresses for people, groups, or feed discovery.
3. Distances may be shown as rounded kilometres; they are presentation, not stored coordinates.

**Surfaces**
| Surface | Implementation |
|---|---|
| Settings → Location | Opens the township sheet (`#nearSheet`); current value shown as `Kamayut` in `#setTownVal` |
| Home → Nearby | Pill `📍 <township>, Yangon` (`#nfLocName`); privacy note `Location saved at township level only — <township>. No GPS coordinates.` (`#nfPrivacyTown`) |
| Nearby → Businesses | Township pill + Burmese privacy note ("saved at township level only") |
| Discover → Groups | Group cards display township (`Kamayut, Yangon`) — demo records are township-scoped |
| Persistence | `localStorage['nexus-township']`; survives reload; sheet selection restored on load |

**Suggested data model**
```text
users.township    TEXT      -- "Kamayut, Yangon"
groups.township   TEXT      -- township only, no venue coordinates
events.township   TEXT      -- or "city-wide"
-- no latitude/longitude columns on these tables
```

Township changes should be rate-limited server-side and never silently widen discovery beyond the selected township.

---

## 8. QA checklist (10 cases)

| # | Case | Steps | Expected |
|---|---|---|---|
| 1 | Tier 1 clean composer | Fresh load; open composer | Only Feeling / Photo / Nearby; 3-up grid; no Business tab, no Points UI |
| 2 | Tier 1 feed rule | Publish a normal post | Lands in For You; no deduction; Nearby unchanged except normal behavior |
| 3 | Tier 1 business isolation | Toggle OFF; attempt no business posting | No Verify/Boost panels; no business posts in For You |
| 4 | Tier 2 activation | Click "Tier 2 — Business Owner" | Composer opens with Business selected; 4-up grid; Points panel visible |
| 5 | Points panel content | Inspect panel | "Your Points: 50", 3 shops, rule line, Contact Nexus CTA |
| 6 | Distance pricing | Switch shops 0.8 / 1.5 / 0.4 km | Cost and label update to 8 / 15 / 4 Points; deduction matches |
| 7 | Business post routing | Post from Business composer | Sheet closes; Nearby shows the post first; For You count for business posts = 0; toast shows correct remaining balance |
| 8 | Insufficient Points | Spend down below the selected cost | Submit disabled, label "Not enough Points", Contact Nexus visible |
| 9 | Revenue + growth | Business Mode ON → Business Page; then Discover/Profile | Verify toast 10,000 MMK; Boost toast 50 Points; Create group, Refer, Interested toasts work for both tiers |
| 10 | Township privacy | Stage chip "Location — Township" → pick Sanchaung | Settings/Nearby pill/privacy note update; `nexus-township` persists after reload; no coordinate display; light + dark pass; console clean |

---

## 9. Known demo limitations

- All data is in-memory except `nexus-biz-mode`, `nexus-township`, and `nexus-theme`.
- Points, verification, and boost are copy/toast demos with no payment or backend.
- Group creation and referral sharing are toasts; no records are written.
- Event interest is local UI state only.
- Business composer posts are inserted into the live DOM of the Nearby feed; production must persist and paginate them server-side.

---

## 10. File and marker map

```text
nexus-social-shell-v15.html        source prototype
nexus-social-shell-v15.min.html    minified handoff artifact
build-v15.js                       minification pipeline (outside repo)
```

Marker guide for diff review:
- `v15-TIER1` — composer tier gating
- `v15-TIER2` — wallet + distance pricing
- `v15-GROWTH` — free growth surfaces
- `v15-REVENUE` — demo revenue surfaces
- `v15-LOCATION` — township-only privacy and persistence
