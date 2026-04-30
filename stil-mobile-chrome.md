# Stil — Mobile Chrome Port Plan

Tracks the port of the Superhuman-style mobile chrome from the `stil` Astro
playground into `stil-swift` (SwiftUI, ro-email + ro-browse) and `stil-solid`
(Astro + Solid, Capacitor-wrapped Tillsyn + Hylla). Sequencing is deliberately
swift-first; solid follows once swift has proven the shape.

## Status

- **stil** (canonical reference) — landed `feat(stil): mobile redesign + initial project source baseline` (`6d265c2`, branch `main`). Two-icon transparent topbar, BottomTabs with pull-handle, floating Command FAB, capability-based vim gate.
- **stil-swift** — not yet ported. **Owns shape discovery.**
- **stil-solid** — empty skeleton (`LICENSE` + `README` only). Deferred until stil-swift settles.

## Sequencing

1. **stil-swift goes first.** Native SwiftUI is the higher-friction target — the moment its shape feels right (FAB ergonomics, drag-handle drag distance, sheet snap points, safe-area handling on real iPhones), that shape becomes the spec.
2. **stil-solid mirrors after.** Once stil-swift is good, derive stil-solid's component contract from it. Goal: identical visual + interaction model in WKWebView (Capacitor) as on native iOS.
3. **Tillsyn and Hylla pick up stil-solid** as a dependency bump. They never reimplement the chrome themselves.
4. **ro-email and ro-browse pick up stil-swift.** They are native-only.

## DRY principles

The contract between adapters is the **two JSON artifacts** Stil already
emits — `tokens.json` and `bindings.json` (see `stil-project.md` §Architecture).
Mobile chrome adds a third dimension: **structural primitives**. Same names,
same affordances, same gestures, same data attributes.

Reuse rules:

- **Single source of truth = `stil/main` Astro playground.** Never branch the
  spec inside an adapter. If an adapter needs a deviation, change Stil first
  and let the change propagate.
- **CSS is shared verbatim** wherever the adapter renders web (i.e. stil-solid
  and Capacitor consumers). The `@media (max-width: 640px)` block in
  `src/styles/global.css` is portable as-is.
- **Tokens drive every dimension.** FAB size, sheet handle pill, BottomTabs
  height, safe-area padding — all reference `tokens.css` vars. New mobile
  tokens already added: `--bottom-tabs-height`, `--drawer-width`,
  `--sheet-default-height`, `--sheet-handle-height`.
- **Behavior contract is data-attribute based.** `data-aside-toggle`,
  `data-aside-launch="<mode>"`, `data-mobile-command-fab`. stil-swift mirrors
  the contract via SwiftUI bindings of the same names; stil-solid keeps the
  attributes verbatim.
- **Vim gate is shared logic, not shared code.** The capability ladder
  (`(keyboard: hardware)` → `(any-pointer: fine) and (any-hover: hover)` →
  first non-input keydown) is the algorithm. stil-swift implements it
  natively against `GCKeyboard`; stil-solid pastes in the JS verbatim.

## Mobile chrome inventory (the spec)

Components / surfaces that must exist in every adapter:

| Surface | stil (Astro) reference | stil-swift target | stil-solid target |
| --- | --- | --- | --- |
| Two-icon transparent topbar | `Topbar.astro` mobile block | SwiftUI overlay over content | Solid island, identical CSS |
| Workspace tabs + pull-handle row | `BottomTabs.astro` | `TabView` w/ custom drag | Solid island, identical CSS |
| Floating Command FAB | `MobileCommandFab.astro` | `.overlay` button anchored bottom-trailing | Solid island, identical CSS |
| Bottom command sheet (modes) | `RightAside.astro` mobile block | `.sheet(detents:)` | Same Solid component, sheet variant |
| Mobile drawer (left) | `global.css` `@media (max-width: 640px)` `.app-sidebar` | `NavigationSplitView` | Solid island, same CSS |
| Capability vim gate | `vim-controller.ts:207-256` | `GCKeyboardDidConnect` observer | JS verbatim |

Behaviors / gestures (status as of `stil/main`):

- ✅ Tap FAB → open command sheet (default mode).
- ✅ Long-press FAB (450ms) → open command sheet directly to AI mode.
- ✅ Tap pull-handle above BottomTabs → open command sheet.
- ✅ Drag-handle pull-up → expand half→full / closed→half.
- ✅ Drag-handle pull-down → contract full→half / half→closed.
- ✅ Sheet body swipe-down (when scrolled to top) → contract one step.
- ✅ Sheet header horizontal swipe → cycle modes (Tips / AI / Settings).
- ✅ Tap outside sheet → close (mobile-only; desktop keeps explicit close).
- ✅ Edge-swipe-from-left (leftmost ~24px) → open sidebar drawer.
- ✅ Mobile drops Focus mode toggle (mobile is inherently focus).
- ✅ Shortcuts mode hidden on mobile (no keyboard).
- ✅ "Back" button hidden on mobile — gestures cover the close path.
- ❌ Edge-swipe-from-top → reveal account/search/settings dropdown (NOT YET WIRED — see "Top dropdown surface" below).

Capacitor-specific (stil-solid path only):

- Viewport meta needs `viewport-fit=cover` for safe areas.
- `@capacitor/status-bar` `setOverlaysWebView(true)` so the two-icon topbar
  draws under the system status bar.
- `@capacitor/keyboard` `keyboardWillShow/Hide` events lift the FAB and
  BottomTabs above the on-screen keyboard.
- `-webkit-touch-callout: none` + `user-select: none` on the FAB to suppress
  iOS haptic-touch context menu.
- Per-route `swipeBackEnabled = false` on routes mounting the left drawer
  (so iOS edge-swipe-back doesn't eat the drawer-open gesture).
- (Optional) Custom Capacitor plugin watching `GCKeyboardDidConnect` to feed
  a definitive hardware-keyboard signal into the capability ladder. Only
  worth shipping if `(keyboard: hardware)` ever flaps in the wild.

## Follow-ups still deferred

Items that haven't landed yet. Goal is to prove these first in stil-swift
where a real device + native gesture framework make tuning easier, then
mirror in stil-solid.

1. **Top dropdown surface (Superhuman top-of-screen sheet).** Needs *both*
   the dropdown UI (account / search / settings — currently has no home)
   *and* the swipe-down-from-top gesture to reveal it. Discoverability
   requires a small visible 4dp handle at the very top edge. Probably
   sized as a half-sheet detent matching the bottom command sheet's
   shape so the two read as a coherent system.
2. **Native-feeling drag follow.** Today, drag-handle gestures commit at
   pointerup with no in-flight transform. Apple/Superhuman sheets follow
   the finger continuously and snap with velocity. Worth doing once
   stil-swift has the SwiftUI `.sheet(detents:)` model proven; mirror
   that velocity behavior in CSS transform tracking on stil-solid.
3. **Drag from BottomTabs pull-handle directly into half/full sheet.**
   Current implementation is tap-only on the handle; it opens the sheet,
   then you can drag from the sheet's own handle. A continuous "drag up
   from the workspace strip into a half/full sheet" gesture would feel
   more native — needs hand-off coordination between the two handles.
4. **Compose action wiring.** The compose pencil in the mobile topbar is
   shape-only. Each adapter wires its own target.
5. **Capacitor keyboard plugin** for definitive hardware-keyboard signal.
6. **iOS edge-swipe-back conflict.** Capacitor consumers must opt out of
   `swipeBackEnabled` on routes that mount the left drawer, otherwise
   the OS gesture eats our edge-swipe-left.

## Top dropdown surface — design sketch

Not built yet. When it is, follow this shape so it parallels the bottom
sheet:

- Visible 4dp top-edge handle (matching the BottomTabs pull-handle pill).
- Pull down opens a half-sheet at the top with rounded bottom corners.
- Modes: account switch, global search, settings (deeper than the
  command sheet's per-page settings).
- Tap outside / pull up / swipe up → close.
- Gesture exclusivity with iOS's Notification Center pull-down:
  Notification Center uses the very top of the *system* status bar; our
  handle lives just below it. Confirm on a real device that the touch
  zones don't fight.

## When stil-swift is "good enough" to derive stil-solid

Trigger conditions for starting the stil-solid port:

- stil-swift implements all six rows of the inventory table above.
- FAB long-press timing, sheet snap points, and BottomTabs drag distances
  are tested on a real iPhone (not just simulator) and the values are
  baked into `tokens.css` (or a new `mobile-tokens.css` if the values are
  device-class-specific).
- Compose action contract is defined (event name, payload shape).
- All four follow-ups above are either wired or explicitly deferred with a
  written note in this file.

At that point: derive stil-solid's component shape *from stil-swift*. Match
the SwiftUI props 1:1 in Solid signal shape, and let `stil/main` continue
to serve as the visual spec / playground.

## iOS App Store rules apply to ALL Hylla mobile apps

All Hylla iOS apps (Tillsyn, ro-email, ro-browse) take payment **only**
through Stripe on hylla.io — never through the App Store. Apple Guideline
3.1.3 / 3.1.5 forbids in-app links to external payment, so the chrome
must obey one hard rule across every product:

> **No payment UI inside any iOS app.** No "Upgrade" buttons. No
> in-app browser pointed at Stripe Checkout. No clickable links that
> reference a checkout URL. Even Safari View Controller pointed at a
> payment URL is risky.

Compliant pattern (used by every iOS Hylla product):

1. Free baseline functionality satisfies Guideline 3.1.3(a) — Tillsyn local
   tasks work, ro-email basic Gmail works, ro-browse browses.
2. Paid features (sync, etc.) show a **passive** message: *"Activate at
   hylla.io"*. Plain text, not a link.
3. User goes to hylla.io separately on any browser, pays via Stripe.
4. Stripe webhook → license server emails a magic-link AND surfaces an
   activation code in the user's hylla.io account.
5. User taps magic-link (Universal Link deep-link into the app) OR pastes
   the activation code into the app's "Enter activation code" field.
6. App verifies the signed token, persists it, paid features unlock.

The chrome includes one shared affordance for this: a **"Enter activation
code" surface inside Settings mode** of the bottom command sheet. Plain
text input, paste-friendly, no payment language. Universal Link handling
is per-product (each app registers its own URL scheme + associated
domains).

See `apple-developer-enrollment.md` for the broader Apple Developer
Program / DUNS / D&B mitigation playbook.

## Open questions

- stil-solid is scaffolded fresh from the same Astro 5 + Solid setup as
  `stil/main` when its trigger conditions are met.
- Does the Capacitor keyboard plugin live in `stil-solid` or as a separate
  `@hylla/capacitor-keyboard` package consumed by Tillsyn / Hylla? Lean
  toward separate package — keeps stil-solid framework-pure.
- Where do mobile-only design tokens live if they grow beyond the four
  already in `tokens.css`? Considering a `tokens-mobile.css` companion
  loaded conditionally; not urgent yet.
- **Shell decision still open**: Path A (custom Apple WKWebView shell for
  Tillsyn iOS, sharing Apple-side signing/notarization with ro) vs Path B
  (existing `tillsyn-project.md` call: Capacitor for both iOS + Android,
  Electron for desktop). Either way, the chrome lands identically — pure
  CSS / DOM. The bridge surface differs slightly: Capacitor plugins vs
  WKScriptMessageHandler.
