# Nexus v1 — Usability Test Kit (5 users)

Version: 1.3 · Date: 2026-12-03
Prototype: `nexus-social-shell-v7.html` — Light + designed Dark theme
Goal: validate the v7 auth model and the five core v1 flows with 5 users, then **freeze screen, behavior and v1 scope** before Sprint 0.

> **Kit changes in 1.3:** the prototype is now v7. Guest login is gone (business rule: **1 device = 1 account, 1 Gmail = 1 account**), so T1 now runs through a required **onboarding step** (display name + unique custom ID with a 400 ms availability check). A new **device-limit blocked state** is tested by **T7** for comprehension and the support path. Session reset now also clears the stored profile, or a returning-user run would skip onboarding. Freeze gates and sign-off are updated.

---

## 1. What this test decides

- Whether each **v1 Must** flow is understandable without explanation.
- Whether the navigation model (Home / Discover / Create / Chat / Profile + bell) is discoverable.
- Whether the **auth model** is understood and accepted: no guest path, one phone linked to one account, mandatory onboarding with a unique custom ID.
- Whether the **device-limit blocked state** is understood: why the phone is blocked, and what to do next (support vs existing account).
- Whether the Light/Dark theme switch is understandable, both themes are readable, and the choice survives a reload.
- The open product parameters: **opener limit (3 vs 5)**, **chat dormancy (7 vs 14 days)** and **device migration** (re-login vs support unlock).
- Freeze sign-off for UI, interactions, copy and v1 scope.

Out of scope: performance, real accounts, server sync, push delivery, device attestation (prototype only).

**Prototype notes to disclose to testers:**

- Photo posting uses a bundled demo image (no device gallery). Real upload is build scope.
- Block / report / mute change only the current session; there is no server state.
- UI text is English; bottom tabs show Myanmar labels. The Language switch shows a "coming in build" notice.
- Light and Dark are both designed themes; Dark is a soft charcoal system, not a colour inversion. The app follows the phone's OS theme on first launch; a manual choice persists in `localStorage` across reloads. Switching is instant (~220ms crossfade) with no reload, and a reload in Dark paints dark immediately (no white flash). Light is the task baseline; Dark is checked in T6.
- **There is no guest mode by design.** Sign-in requires Google or Apple, then a required onboarding step. This is a product rule, not a prototype limitation — do not describe it as "missing".
- The custom-ID availability check is **simulated** (400 ms). Taken IDs include `sophie`, `sophie88`, `thiri`, `admin`, `nexus`, `support`, `myanmar`, `kyaw`, `nang`, `golden`, `test`, `hello`, `user`. Anything else matching 4–16 lowercase letters/numbers is available.
- The device-limit state is a demo surface (desktop bar → Auth → **Device blocked**, or `#device-blocked`). The real trigger (device attestation) is build scope.
- The profile (display name + custom ID) is stored in `localStorage` (`nexus-profile`) so Home, Profile, Settings and the resume card can show it. Clear it between users (§4).
- If you share the HTML file, copy `logo.png` beside it (already provided in this folder). An embedded fallback shows if it is missing.

---

## 2. Consent (read aloud, Myanmar)

> ဒီစမ်းသပ်မှုက Nexus app ရဲ့ ဒီဇိုင်းကို စမ်းသပ်ဖို့ဖြစ်ပါတယ်။ မှတ်တမ်းတင်မယ့်အရာတွေက သင့်အမည်မဟုတ်ဘဲ U1 လို ကုဒ်နံပါတ်သာဖြစ်ပါတယ်။ ဖုန်းနံပါတ်၊ ဓာတ်ပုံ စတဲ့ ကိုယ်ရေးအချက်အလက်တွေ မမှတ်တမ်းတင်ပါဘူး။ ကြိုက်တဲ့အချိန် ရပ်နိုင်ပါတယ်။ သဘောတူပါသလား?
>
> ဒီစမ်းသပ်မှုမှာ သင့်ခွင့်ပြုချက်ရရင် မျက်နှာပြင်နဲ့ အသံကို recording လုပ်ပါမယ်။ Recording ကို **Nexus product team (facilitator နဲ့ design lead) သာ** ကြည့်ပါမယ်။ **Private drive** မှာ သိမ်းပြီး **၃၀ ရက်** အတွင်း ဖျက်ပါမယ်။ Recording မလုပ်ဘဲ မှတ်စုသာယူတဲ့ **notes-only** ကို ရွေးလို့ရပြီး ပါဝင်နိုင်ပါတယ်။ **Recording ခွင့်ပြုပါသလား?**
>
> (Read both paragraphs aloud. Ask the recording question **separately**; answering "no" still allows notes-only participation.)

Rules: no real names, no phone numbers, no photos of participants. Use codes **U1–U5** only.
**Onboarding fields:** when asked for a display name and custom ID, type a demo nickname and demo ID — **not** your real name or a real social handle. The facilitator will suggest one if needed.

**Recording consent (ask separately, one choice):** ☐ Yes — screen + voice  ☐ Notes only — no recording
Participant initials: ______  Facilitator: ______  Date: ______

> English summary: screen + voice recording is viewed only by the Nexus product team (facilitator + design lead), kept on a private drive, deleted within **30 days**; notes-only is available and a "no" to recording does not exclude the participant.

---

## 3. Participants (recruit 5)

| Code | Profile | 18+ | Why |
|---|---|---|---|
| U1 | Heavy social user, ~25, Android | ☐ | Core social + chat flows, onboarding pace |
| U2 | Light user, ~35, Android | ☐ | First-time clarity, one-account rule |
| U3 | iPhone user, ~28 | ☐ | iOS affordances (Apple sign-in, sheets) |
| U4 | Older / low digital literacy, 45+ | ☐ | Plain-language, custom-ID comprehension, tap targets |
| U5 | Privacy-cautious user, 18+ | ☐ | Block/report, Dating visibility, device-limit trust |

**Age rule (Build Guide):** All participants **U1–U5 must be 18 or older** — tick the 18+ box for each before starting. Dating is 18+ only.
If any participant is **under 18**: **skip T4 (Dating) entirely** — do not open `#dating` or Profile → Privacy → Dating — and continue with T1–T3, T5, T6 and T7. Note the skip in the capture sheet.

---

## 4. Session setup (facilitator)

**Before anything else:** confirm the participant is **18+** (§3). If not, skip T4 and never open Dating.

1. Open the prototype in a **desktop browser** so the facilitator bar is visible (`.stage-top` chips).
   - Phone preview: **375** is the baseline for T1–T6; use **430** for the T6/T7 wide checks (360 optional).
   - Phone-only testing: reset first, then use these routes. Auth screens open directly; app screens need the QA flag because the onboarding gate is active:
     `#welcome` · `#register` · `#device-blocked` · `#paused` · `?qa=1#home` · `?qa=1#discover` · `?qa=1#chats` · `?qa=1#profile` · `?qa=1#settings` · `?qa=1#privacy` · `?qa=1#dating`
2. **Reset to a true first run before every session** (see step 5). Set the theme to **Light** in Settings → Theme, and **confirm the screen is light**. Tasks T1–T6 run in Light; Dark is T6, and T7 is read in Dark.
3. **Do not coach.** Say: "ဒီ app ကို ပထမဆုံးအသုံးပြုတယ်လို့ ယူဆပြီး လုပ်ကြည့်ပါ။ ဘာလုပ်နေလဲ အသံထွက်ပြောပါ။"
4. Start recording **only if the participant chose Yes in §2**; otherwise take timestamped notes (notes-only).
5. Reset between users:
   - **Profile:** the profile persists in `localStorage` (`nexus-profile`). If it is left in place, the next user is treated as a returning account and **onboarding is skipped** — invalidating T1. Use Settings → Log out only if you want the resume view; for a clean first run, clear both keys:
     `localStorage.removeItem('nexus-profile'); localStorage.removeItem('nexus-theme'); location.reload();`
   - **Theme:** persists in `nexus-theme`; after the clean reset above, confirm the screen is light (the app may follow OS dark).
   - Reload the page to clear Dating state and the offline queue (both runtime-only).

Facilitator controls (desktop bar):
- `Offline` — toggles the no-internet banner and offline send queue.
- `States` — Ready / Loading / Empty / Error / Offline feed states.
- `Auth` — **Welcome / Register / Device blocked / Paused / Signed in**.
  - `Welcome` — first-run welcome (Google + Apple only).
  - `Register` — opens onboarding directly (bypasses the provider tap; use only when re-showing the screen after T1).
  - `Device blocked` — opens the device-limit state (T7).
  - `Paused` — the 30-day new-account cooldown view.
  - `Signed in` — seeds the demo profile and forces Home (never use before T1).

---

## 5. Core tasks (T1–T5) + theme check (T6) + device-limit check (T7)

Mark result: **✓ completed unaided**, **△ completed with hint**, **✗ failed**.

### T1 — Sign in, onboard and resume
Scenario: "ဒီ app ကို ဖုန်းမှာ ပထမဆုံးဖွင့်ပါ။ အကောင့်ဖွင့်ပြီး ပြန်ထွက်ကာ ပြန်ဝင်ကြည့်ပါ။"
Steps: Welcome → Google or Apple (**no guest option exists**) → onboarding: display name (2–30 chars) → custom ID (4–16 lowercase letters/numbers, availability check runs ~400 ms) → **Create Account** → Home. Then Settings → Log out → resume view → **Resume**.

Success:
- Reaches Home twice; can explain that the phone stays linked (no OTP/SMS).
- Cannot reach Home before onboarding is complete; the Create button stays disabled until both fields are valid and the ID is available.
- Can explain the difference between the two fields: display name may repeat; the custom ID must be unique.
- Accepts (or clearly reacts to) the one-phone-one-account rule without assuming a guest way in.

Watch for: searching for a "Skip"/"Guest" path; abandoning at the ID field; retyping a taken ID without understanding the ❌ message.

### T2 — Post a photo
Scenario: "ဓာတ်ပုံတစ်ပုံနဲ့ post တစ်ခု တင်ပါ။"
Steps: Create (＋) → **Photo** → **Choose a demo photo** (preview appears) → add a caption → **Post photo** → verify the image post in the feed.
Success: photo preview attaches and the published post shows the image; can remove the photo before posting.

### T3 — Chat offline, then reconnect
Scenario: "အင်တာနက်မရှိတုန်း သူငယ်ချင်းကို message ပို့ပါ။ ပြန်ရလာတဲ့အခါ ဘာဖြစ်မလဲ ကြည့်ပါ။"
Steps: Chat → thread → turn **Offline** → send → observe pending status → **Retry/Reconnect** → status becomes sent.
Success: message is queued, not lost; explains it sends on reconnect.

### T4 — Enable Dating, match, open dating chat
**18+ only.** Skip this task (and do not open Dating) if the participant is under 18. Confirm the 18+ box in §3 first.
Scenario: "Dating ကို ဖွင့်ပြီး သဘောကျတဲ့သူနဲ့ match ဖြစ်ကာ စကားပြောပါ။"
Steps: Profile → Privacy → Dating → Turn on (18+) → age confirm → Like → match → Send a message.
Success: finds Dating under Profile > Privacy; passes 18+ gate; understands dating chat opens only after a match.

### T5 — Report / block
Scenario: "မသင့်လျော်တဲ့ post တစ်ခုကို report လုပ်ပြီး ပို့သူကို block ပါ။"
Steps: Post ••• → Report → pick a reason → tick **"Also block this account"** → Submit → confirm the blocked toast.
Check the checkbox explicitly: the block confirmation only fires when "Also block this account" is ticked.
Success: completes report + block; understands block vs mute vs report. Reminder: blocked state is session-only (demo), not permanent.

### T6 — Theme switch, reload and dark legibility
Not a core v1 flow — a quality gate. Run it after T1–T5, in the same session.
Scenario: "အပြင်အဆင်ကို Dark ပြောင်းကြည့်ပါ။ ပြီးရင် app ကို ပြန် reload လုပ်ကြည့်ပါ။"
Steps: Settings → Theme → **Dark** → watch the switch (no reload needed, ~220ms crossfade) → scroll Home, Chat and Discover → **reload** the page → confirm it opens dark with **no white flash** → stay in Dark for T7.
Success: the theme changes instantly and app-wide; the choice survives reload; the first paint after reload is already dark; no unreadable text on the three screens checked. If time allows, repeat the legibility scan at **430** width.
Note: a participant whose phone is in OS dark mode may have started dark — the facilitator resets to Light before T1 (see setup), so T6 is still a deliberate switch.

### T7 — Device-limit blocked state
Not a v1 flow — an auth-state comprehension check. Run it **last**, in Dark (from T6), then switch back to Light if the participant prefers.
Setup: desktop bar → Auth → **Device blocked** (phone: `#device-blocked`).
Scenario: "ဒီဖုန်းမှာ တခြားအကောင့်တစ်ခု ရှိနေတယ်လို့ ပြောထားတယ်။ ဘာဖြစ်နေလဲ ဖတ်ပြီး ဘယ်လိုဆက်လုပ်မလဲ ပြောပြပါ။"
Steps: read the screen silently → paraphrase what happened → tap **Contact Support** → tap **Use existing account** → confirm the return to Welcome.

Success:
- Reads the headline **"ဤစက်တွင် အခြားအကောင့်တစ်ခု ဖွင့်လှစ်ထားပြီး ဖြစ်ပါသည်"** and can paraphrase it (phone already linked to another account — not an error they caused).
- Finds **Contact Support** without a hint; understands the 9:00–18:00 notice.
- Understands **Use existing account** returns them to sign-in for the linked account, and that the new account is not created.
- Does not try to "retry" or force login as a new account; no confusion with the cooldown message if shown `#paused` afterwards (optional comparison).

Do not explain the state beforehand. If the headline is not understood, ask what they read and record the paraphrase verbatim.

---

## 6. Capture sheet (one per user)

| Task | Result | Time | SEQ (1–7) | Hesitation / error | Quote |
|---|---|---|---|---|---|
| T1 Sign in / onboard / resume | | | | | |
| T2 Post photo | | | | | |
| T3 Offline chat | | | | | |
| T4 Dating match | | | | | |
| T5 Report / block | | | | | |
| T6 Theme switch / reload | | | | | |
| T7 Device-limit state | | | | | |

SEQ wording: "ဒီ task ကို ဘယ်လောက်လွယ်လဲ? 1 = အလွန်ခက်, 7 = အလွန်လွယ်။"

T4 status: ☐ Completed ☐ Skipped — participant under 18 (Dating not opened)

**T1 onboarding detail**
- Provider chosen: ☐ Google ☐ Apple
- Onboarding time (Register → Home): ______
- Looked for a Skip / Guest option: ☐ No ☐ Yes — where: ______
- Display name first attempt: ☐ accepted ☐ too short ☐ tried a duplicate (allowed): ______
- Custom ID first attempt: ☐ available ☐ format warning ☐ taken ☐ gave up
- Understood the two fields (name may repeat, ID must be unique): ☐ Yes ☐ Partly ☐ No
- Understood "one phone, one account": ☐ Yes ☐ Partly ☐ No
- Reached Home only after Create Account: ☐ Yes ☐ No — note: ______

**T7 device-limit detail**
- Headline understood (Myanmar paraphrase): ☐ Full ☐ Partial ☐ None — paraphrase: ______
- Contact Support found: ☐ Unaided ☐ With hint ☐ Not found
- "Use existing account" → Welcome: ☐ Yes ☐ No
- Expected next step after blocking: ☐ Contact support ☐ Use existing account ☐ Try again / bypass ☐ Unsure
- Confused with 30-day cooldown state (if compared): ☐ No ☐ Yes — note: ______

Also record:
- First place they looked for Dating: ☐ Profile ☐ Settings ☐ Other: ____
- First place they looked for Notifications: ☐ Bell ☐ Bottom bar ☐ Other: ____
- Did the bottom bar order make sense? ☐ Yes ☐ No — note: ____
- T6 theme: switched to Dark ☐ Yes ☐ No · stayed dark after reload ☐ Yes ☐ No · white flash on reload ☐ No ☐ Yes
- Dark legibility on Home / Chat / Discover / Device blocked: any text hard to read? ☐ No ☐ Yes — where: ____
- Theme preference: ☐ Light ☐ Dark ☐ No preference — why: ____

---

## 7. Open product decisions (ask after tasks)

1. **Openers before a reply**: prototype shows **3**. Ask: 3 vs 5 — which feels fair? Answer: ____
2. **Chat rests after**: prototype shows **7 days**. Ask: 7 vs 14 — which is better? Answer: ____
3. **Chat label** "ချတ်" understandable? ☐ Yes ☐ Prefer: ____
4. **Default theme on first install**: follow the phone's OS setting ☐ / always Light ☐ / always Dark ☐ — why: ____
5. **One device = one account**: fair or too strict? ☐ Fair ☐ Too strict — why: ____
6. **Custom ID**: worth having, or would a display name alone be enough? ☐ Worth it ☐ Unnecessary — why: ____
7. **Minimum ID length**: prototype uses 4. Ask: 4 vs 6 characters — ☐ 4 ☐ 6
8. **Phone migration**: if you change phones, what would you expect? ☐ Sign in again with Google/Apple ☐ Contact support to unlock ☐ Other: ____
9. **Device-limit copy language**: was the Myanmar headline clear? ☐ Yes ☐ Prefer: ____

---

## 8. Freeze gates

Freeze UI + behavior + v1 scope only if **all** are true:

- Every core task **T1–T3 and T5** has **≥ 4/5 ✓** (T4 only applies to 18+ participants and must also have ≥ 4/5 ✓ among those who ran it, with at least 4 completed runs).
- Median SEQ **≥ 5** on every core task (T1–T5; T4 scored among participants who ran it).
- **No severity-1 issue** (a user cannot finish a core task at all).
- **Onboarding:** ≥ 4/5 reach Home unaided; ≥ 4/5 explain the name-vs-ID distinction; ≤ 1/5 actively looks for a guest/skip path. Any user stuck on the ID field counts as severity 1 for T1.
- **One-account rule:** ≥ 4/5 can state that this phone is linked to one account; no severity-1 confusion about "why can't I just try it".
- **Device limit (T7):** ≥ 4/5 understand the headline (full or partial with the correct next step), find Contact Support unaided or with one hint, and do not expect a bypass. No severity-1 confusion with the 30-day cooldown state.
- Dating and Notifications entry points found by **≥ 4/5** users.
- **Theme:** ≥ 4/5 switch to Dark unaided, the choice survives reload for ≥ 4/5, and ≥ 4/5 report no unreadable text in either theme — no severity-1 legibility issue (includes the device-limit screen in Dark).
- Openers, dormancy and migration approach chosen and recorded above.

If any task is **≤ 3/5 ✓** or a severity-1 issue appears: fix the prototype, retest that task with 2 users, then re-score.

---

## 9. Freeze sign-off

| Item | Frozen? | Notes |
|---|---|---|
| Screen list & navigation | ☐ | 5 tabs + bell; Dating under Profile > Privacy; no Marketplace |
| Loading / Empty / Error / Offline states | ☐ | |
| Auth: welcome / resume / sign-in-required / cooldown | ☐ | Google + Apple only; no guest path |
| Onboarding: display name + custom ID + availability check | ☐ | 2–30 chars; 4–16 lowercase alnum; 400 ms check; gate enforced |
| One device = one account (incl. device-limit screen) | ☐ | copy: "ဤစက်တွင် အခြားအကောင့်တစ်ခု ဖွင့်လှစ်ထားပြီး ဖြစ်ပါသည်" |
| Device migration policy | ☐ | TBD from §7.8 + B1 |
| Block / report / mute / safety sheet | ☐ | |
| Dating: 18+ gate, match, opener limit, dormancy | ☐ | value: ___ / ___ |
| Myanmar typography & contrast (light + dark) | ☐ | includes onboarding and device-limit screens |
| Theme switch & persistence (Light ↔ Dark) | ☐ | T6: instant switch, reload stays dark, no white flash |
| v1 Must scope (Build Guide) | ☐ | |

Signed: ____________  Date: __________  Version tag: `v1-freeze`

---

## 10. After freeze → Sprint 0

- HTML prototype is **UI/interaction reference only**.
- Both themes ship as designed surface systems (soft layered charcoal Dark, not a stylesheet inversion); the prototype's semantic token structure is the build reference.
- Build account, server, sync, push and media separately for production per the Build Guide stack. The onboarding identity fields, custom-ID uniqueness and the device-limit check are server/attestation work, not prototype behavior.
- Do not start Sprint 0 scaffolding until this sheet is signed.
