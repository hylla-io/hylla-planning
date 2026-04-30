# Hylla Architecture — Consolidated Source of Truth

This doc captures the cross-product architecture for Hylla, Inc. Every
per-product or per-adapter doc (`tillsyn-project.md`, `ro-email-project.md`,
`stil-project.md`, etc.) inherits the conventions described here and only
documents what's specific to its repo.

When this doc and a per-product doc conflict, **this doc wins**. Per-product
docs that haven't been updated yet still need patching to reflect what's
below.

---

## 1. Products and Tiers

Three contribution / stability tiers. Each repo declares its tier in
its own README.

### 1.1 Platform tier — stable APIs, semver, contributors expect compatibility

- `stil` — design tokens (TS), bindings vocabulary (TS), CSS primitives, JSON exports. The single source of truth for *every* visual decision.
- `stil-swift` — Swift Package adapter for stil. Consumed by Tillsyn macOS+iOS, ro-email, ro-browse.
- `stil-solid` — Astro+Solid adapter for stil. Phase 1 scope: primitives only (consumed by `hylla-website`). Phase 2 scope: shell components (consumed by Tillsyn Electron, Hylla Electron, Hylla hosted web).
- `lykta` — Go TUI adapter for stil. Consumed by Tillsyn TUI and (future) Hylla TUI.
- `hylla-shared` — Go module for pan-product backend code: `tokens/`, `bindings/`, `license/` (verifier), `tsnet/`, `storage/`, plus ro-only sub-packages `ro/gmail/`, `ro/webkit/`, `ro/llm/` (Tillsyn doesn't import; Go's tree-shaking handles it). `mobile/` exposes the gomobile entry for `gomobile bind` to xcframework.
- `hylla-vim` — TS vim engine bundle for WKWebView content layer. Consumed by ro-email and ro-browse for body navigation. Not used by Tillsyn (native SwiftUI nav).
- `hylla-brand` — single repo grouping: `assets/` (logos, fonts, voice/tone), `decks/` (Slidev), `emails/` (JSX-Email), `pdfs/` (Typst). All four sub-toolchains consume `stil/dist/tokens.json`. Single repo, one Renovate config, one CI matrix. License-server imports email templates from `hylla-brand/emails/`.

### 1.2 Tooling/infrastructure tier — internal, less subject to external contributions

- `hylla-play` — the cross-tool integration playground. **One repo with sub-playgrounds**: `web/` (Astro+Solid for stil-solid + brand previews), `swift/` (Xcode workspace for stil-swift), `decks/` (Slidev preview), `emails/` (JSX-Email render preview), `pdfs/` (Typst preview). Path-links to every adapter and every brand surface. The dev loop happens here; the production rollout happens per-repo.
- `hylla-website` — Astro+Solid marketing site at hylla.io. Landing pages, pricing, sign-in, account management, Stripe Checkout, license activation page, magic-link redirect handler, blog. Has its own marketing-specific patterns (hero sections, pricing tables) that don't belong in stil.
- `license-server` — Go service. Stripe webhook listener, Ed25519 token issuer, email sender (consumes `hylla-brand/emails/`), revocation list API.

### 1.3 Product tier — feature work, churn allowed, products evolve

- `tillsyn` — existing. Apache 2.0. Go daemon + TUI + (new) Swift macOS+iOS apps. Swift apps live as subdirs (`tillsyn/swift-mac/`, `tillsyn/swift-ios/`) since they're part of the Tillsyn product.
- `ro-email` — Apache 2.0. Native Swift macOS + iOS, WKWebView for email body, Linux GTK4 later.
- `ro-browse` — Native Swift macOS + iOS browser. License decision deferred (see §6.2).
- `hylla` — existing. Connection-discovery system. Desktop only.

---

## 2. Phase 1 vs Phase 2

### 2.1 Phase 1 — Apple-native everything (current)

- Native Swift macOS + iOS for Tillsyn, ro-email, ro-browse.
- Brand surfaces (`hylla-brand/`) shipping for YC + investor decks + license-server emails.
- `hylla-website` deployed as marketing + payment + account management.
- `license-server` deployed for token issuance.
- `stil-solid` primitives only (no shell components).
- `lykta` deferred unless Tillsyn TUI styling work begins.

### 2.2 Phase 2 — OS expansion (deferred until Phase 1 MVP is solid)

- `stil-solid` shell components — for Tillsyn Electron, Hylla Electron, Hylla hosted web.
- Tillsyn Electron desktop (Windows + Linux + macOS-via-Electron-fallback).
- Tillsyn Capacitor mobile (Android — iOS Capacitor would duplicate the Phase 1 native iOS app).
- ro-email + ro-browse Linux paths via GTK4 + WebKitGTK + future `stil-rust`.
- Tillsyn TUI gets `lykta` styling pass.

---

## 3. Repo Layout

All repos live as siblings under `/Users/evanschultz/Documents/Code/hylla/`.
Each uses bare-repo + visible-worktree (`<name>/main/` is the active checkout).

```
hylla/
├── stil/                    Existing — design system source
├── stil-swift/              Phase 1 — Swift adapter (skeleton today)
├── stil-solid/              Phase 1 primitives — Astro+Solid adapter
├── lykta/                   Phase 2 (or earlier if TUI styling needed)
├── hylla-vim/               NEW — TS vim engine bundle
├── hylla-shared/            NEW — Go core (formerly ro-shared, expanded)
├── hylla-brand/             NEW — assets + decks + emails + pdfs grouped
├── hylla-play/              NEW — cross-tool playground
├── hylla-website/           NEW — Astro+Solid marketing + payment site
├── license-server/          NEW — Go service for token issuance
├── tillsyn/                 Existing — Go daemon/TUI; Swift apps as subdirs
├── ro-email/                NEW — Native Swift Apple
├── ro-browse/               NEW — Native Swift Apple
├── hylla/                   Existing — Hylla CLI/TUI Go
├── styles/                  Planning + this doc (this dir, NOT a git repo today — see §8)
└── (existing internal Go projects — autent, blick, laslig, rak, ta, valv)
```

---

## 4. Dependency DAG

Who consumes whom on a change:

```
stil ──────┬─→ stil-swift   ─┬─→ tillsyn (swift-mac, swift-ios)
           │                  ├─→ ro-email
           │                  ├─→ ro-browse
           │                  └─→ hylla-play (swift sub)
           ├─→ stil-solid   ──┬─→ hylla-website
           │                  └─→ hylla-play (web sub)
           ├─→ lykta        ──→ tillsyn (TUI)
           ├─→ hylla-brand  ──┬─→ hylla-website
           │                  ├─→ license-server (emails subdir)
           │                  └─→ hylla-play (decks/emails/pdfs subs)
           └─→ hylla-play (all subs)

hylla-shared ──┬─→ tillsyn (daemon, swift apps)
               ├─→ ro-email
               ├─→ ro-browse
               ├─→ hylla
               ├─→ license-server
               └─→ hylla-play

hylla-vim ─────┬─→ ro-email
               ├─→ ro-browse
               └─→ hylla-play

hylla-brand ───┬─→ hylla-website
               ├─→ license-server (emails)
               └─→ hylla-play (decks, emails, pdfs)
```

---

## 5. Contracts (the boundary spec)

Three machine-readable contracts. All live in `stil/`.

### 5.1 Tokens contract

`stil/dist/tokens.json` — theme-keyed token map (colors, spacing, typography, radii, motion, shadow). Every adapter consumes this at build time and generates language-specific constants.

### 5.2 Bindings contract

`stil/dist/bindings/baseline.json` — keyboard binding vocabulary. Every adapter (vim engine, Swift, Solid, Go TUI) consumes this so binding behavior is consistent.

### 5.3 Bridge contract

`stil/dist/bindings/bridge-protocol.json` — typed message names + payload schemas for native↔web bridge calls (`bridge.invoke(name, payload)`). Used by Capacitor plugins, WKScriptMessageHandler, Electron preload, Tauri, GTK WebKitGTK message handlers. Native-side implementations conform; products consume the abstraction.

Putting bridge protocol in `stil/` (not in `hylla-shared/`) means a single `stil` release covers token + bindings + bridge changes, instead of two repos that must change in lockstep.

---

## 6. Decisions Log

### 6.1 Apple-only-now

Phase 1 = native Swift on Apple platforms only. Tillsyn macOS+iOS via SwiftUI (not Electron+Capacitor). ro-email + ro-browse stay on the Swift+SwiftUI+WKWebView path documented in their per-product docs. Electron and Capacitor wrappers ship in Phase 2.

### 6.2 Drop GPL ambition for ro-browse

We aim to write ro-browse in Apache 2.0 without forking Nook. **No reading Nook's source code**; only Nook's public docs / READMEs / blog posts / architectural articles for inspiration. Cite Nook in `ro-browse/README.md` ("ro-browse architecture inspired by Nook") as credit. This keeps the Apache umbrella consistent across all Hylla repos.

If reimplementing browser primitives proves too costly when ro-browse work begins, fall back to forking Nook (GPL 3.0). That's an explicit fork decision, not a default.

### 6.3 Permanent 0-major versioning

Every Hylla package versions as `0.x.y` forever. Never go to 1.0. Internal-branding-with-public-source ethos: stability matters within Hylla, but we don't promise external semver-1.0 stability we'd rather not commit to.

`x` bumps when something may break. `y` bumps for everything else. `0` is permanent.

### 6.4 TOML over YAML

Project config files prefer TOML. YAML only when the tool *requires* it (GitHub Actions workflows, some Renovate configs). JSON for machine-readable contracts (tokens, bindings, bridge).

### 6.5 ro-shared merged into hylla-shared

`ro-shared` does not exist as its own repo. ro-email + ro-browse content plumbing (Gmail, WebKit chrome bridge, embeddings) lives in `hylla-shared/ro/{gmail,webkit,llm}/`. Tillsyn imports only the pan-product packages; Go's build tree-shakes the rest.

### 6.6 hylla-brand groups four sub-toolchains

`assets/` + `decks/` (Slidev) + `emails/` (JSX-Email) + `pdfs/` (Typst) all in one repo. All consume `stil/dist/tokens.json`. License-server imports from `hylla-brand/emails/`. One Renovate config. One CI matrix.

### 6.7 hylla-vim renamed from ro-vim

The vim engine is consumed by all FE products that have a WKWebView content layer (ro-email + ro-browse), not just ro-*. Renamed to `hylla-vim`.

### 6.8 hylla-play is one repo with sub-playgrounds

`web/`, `swift/`, `decks/`, `emails/`, `pdfs/` all under `hylla-play/main/`. Each sub-playground path-links to source repos. Edit any source-repo file → relevant sub-playground rebuilds. Commit per source repo.

`hylla-play` is the **always-green canary** — every shared-repo push triggers a hylla-play CI rebuild. If hylla-play breaks, the change is bad.

### 6.9 Three-tier contribution model

Platform tier (semver, RFC-for-breaking-changes), product tier (feature PRs welcome), tooling tier (internal-ish). Each repo declares tier in its README.

### 6.10 No App Store payment

iOS apps are free downloads. All paid features unlocked via Stripe on hylla.io. iOS apps show *no* payment UI — no "Upgrade" buttons, no in-app links to Stripe Checkout. Activation via magic-link Universal Link or pasted activation code. See `apple-developer-enrollment.md` for App Store anti-steering details.

### 6.11 Apple Developer Program — org enrollment via DUNS

Hylla, Inc. enrolls as organization. DUNS request via Apple's free lookup tool with mitigations to minimize D&B marketing exposure. See `apple-developer-enrollment.md` for the full playbook.

---

## 7. Workspace + CI Discipline

### 7.1 Per-ecosystem workspace linking

- **TypeScript** (`stil`, `hylla-vim`, `stil-solid`, `hylla-brand/decks`, `hylla-brand/emails`): pnpm workspaces with `workspace:*` protocol when checked out under a common parent. Live propagation in dev.
- **Swift** (`stil-swift`, `hylla-play/swift/`, Tillsyn Swift apps, ro-email, ro-browse): SPM `path:` deps + Xcode "Add Local Package." `binaryTarget` pointing to local xcframework path for the gomobile bridge.
- **Go** (`hylla-shared`, `lykta`, `tillsyn` daemon): `go.work` at parent dir level, gitignored — local-dev convenience.

### 7.2 Cross-ecosystem propagation

- **Tokens** (stil → stil-swift): SPM build-tool plugin reads `stil/main/dist/tokens.json` at build time, regenerates `Sources/StilTokens/Generated.swift`. Drift = build error.
- **Tokens** (stil → hylla-brand): each sub-toolchain has its own reader (Slidev imports `stil/dist/tokens.css`; JSX-Email inlines token values; Typst reads `tokens.json`).
- **Go → Swift**: `mage XCFramework` runs `gomobile bind` outputting `build/HyllaCore.xcframework`. Pre-build script in playground xcworkspace, mtime-gated on Go source.
- **TS bundle** (hylla-vim → consumers): `pnpm -C hylla-vim/main build` emits `dist/vim-engine.js`. Path-imported.

### 7.3 Cross-repo CI (peter-evans/repository-dispatch)

Each shared repo's `.github/workflows/ci.yml` runs its own tests; on success, it dispatches `repository_dispatch` events to its consumers (per the DAG in §4). Each consumer repo has a `dispatched.yml` listening for those events; it rebuilds against the new SHA and reports back.

`hylla-play` is the always-green canary — every shared-repo push triggers a playground rebuild against `main`-revision.

GitHub Actions workflows are the *one* place we use YAML (it's required by GitHub).

### 7.4 Renovate

Mend Renovate GitHub App installed at the `hylla-io` org level. Free for open source. Auto-PRs version bumps. See `renovate-setup.md` for setup.

### 7.5 Coordinated multi-repo bumps

`changesets` for tracking which packages need coordinated bumps when a shared repo changes in a way that requires lockstep updates. See `renovate-setup.md` §"Cross-repo coordination."

### 7.6 Pre-commit hooks (per repo)

- `stil`: format + lint + `pnpm build:tokens` + diff check (forces canonical JSON in git).
- `stil-swift`: `swift build` (catches token-drift compile errors).
- `hylla-shared`: `mage Lint Test` (mirrors Tillsyn's mage discipline).
- `hylla-play`: pre-push runs macOS `xcodebuild` (iOS too slow for pre-push); checks all path-linked source repos still resolve.

---

## 8. Git tracking for this planning dir

Today, `/Users/evanschultz/Documents/Code/hylla/styles/` is **not** a git
repo. The planning docs (this file, `tillsyn-project.md`,
`ro-email-project.md`, `apple-developer-enrollment.md`,
`renovate-setup.md`, etc.) are floating files.

Proposed: initialize `styles/` as its own git repo, gitignore the nested
adapter repos (`stil/`, `stil-solid/`, etc.) which are tracked elsewhere,
push to `hylla-io/hylla-planning` on GitHub. Or — rename `styles/` to
`hylla-planning/` since "styles" no longer reflects its scope.

**Decision pending — see open questions §10.**

---

## 9. First-week scaffolding plan

Once architecture decisions are signed off:

### 9.1 Day 1–2 (parallel scaffolds)

- `stil-swift/main/Package.swift` — four library targets (`StilTokens`, `StilBindings`, `StilPrimitives`, `StilShell`).
- `stil-solid/main/` — Astro 5 + Solid scaffold mirroring `stil/main`'s package.json.
- `hylla-shared/main/` — `go.mod`, `magefile.go`, `mobile/mobile.go` exposing one `Hello() string` symbol.
- `hylla-vim/main/package.json` — verbatim copy of `stil/main/src/scripts/vim-controller.ts` → `src/index.ts`.
- `hylla-play/main/` — bare repo + xcworkspace skeleton + pnpm workspace at root.
- `hylla-brand/main/` — `assets/` + skeleton `decks/`, `emails/`, `pdfs/` subdirs.

### 9.2 Day 3–4 (sequential, after gomobile pipeline)

- End-to-end pipeline proof — `hylla-play/swift/ContentView.swift` calls `HyllaCore.Hello()` and renders the result.
- First component vertical — port `Button.astro` to `StilPrimitives.Button` rendering in `hylla-play`.

### 9.3 Day 5+ (additive, parallel)

- More primitives (Input, Card, Dialog, Badge, MailRow, Swatch).
- `StilShell` components (Sidebar, CommandPalette, Topbar, BottomTabs, MobileCommandFab, RightAside).
- `hylla-website/main/` — Astro+Solid scaffold consuming `stil-solid` primitives + `hylla-brand/assets`.
- `hylla-brand/decks/` — first Slidev pitch deck template (urgent for YC).
- `hylla-brand/emails/` — license-delivery + magic-link templates.
- `license-server/main/` — Stripe webhook + Ed25519 issuer + email sender.

### 9.4 Week 2+

- Tillsyn macOS Swift app (consumes stil-swift + hylla-shared, wraps existing daemon's HTTP API).
- Tillsyn iOS Swift app (same).
- ro-email macOS skeleton.
- ro-browse macOS skeleton.

---

## 10. Open questions

These need answers before scaffolding starts.

- **U-1**: Hylla GitHub org created at `github.com/hylla-io`? (Confirmed yes from prior `git push` to `hylla-io/stil-solid` and `hylla-io/stil`.)
- **U-2**: Module-path rename for existing `evanmschultz/tillsyn` and `evanmschultz/hylla` Go modules — when, and to what? (Likely deferred to a "rename slice" later.)
- **U-3**: Stripe account exists for Hylla, Inc.? (Admin parallel work.)
- **U-4**: What does `hylla-website` consume initially — direct stil CSS (skip stil-solid for v1) or stil-solid primitives (forces stil-solid scaffold first)? Recommend stil-solid primitives.
- **U-5**: Where do these planning docs live? Option A: init `styles/` as git repo + push to `hylla-io/hylla-planning`. Option B: rename `styles/` → `hylla-planning/` first, then init. Option C: move docs into existing `hylla/docs/` if it's a repo.

---

## 11. Per-product/adapter doc deference

Every per-product or per-adapter doc (`tillsyn-project.md`, `ro-email-project.md`, `stil-project.md`, `lykta-project.md`, `hylla-brand-surfaces.md`, `license-server.md`, etc.) should:

- 11.1 Link to this doc as the cross-cutting source-of-truth.
- 11.2 Document only what's specific to that repo.
- 11.3 When in conflict with this doc, this doc wins; the per-product doc gets patched.

The following per-product docs are currently **out of sync** with this doc and need patching (next turn):

- `tillsyn-project.md` — Surfaces section still lists Capacitor + Electron as Phase 1.
- `hylla-brand-surfaces.md` — still describes four separate repos instead of one grouped repo.
- `stil-project.md` — no `hylla-play`, `hylla-shared`, `hylla-vim` mentions.
- `lykta-project.md` — needs Phase 2 deferral note.
- `hylla-project.md` — needs Apple-only-now context.
- `license-server.md` — needs `hylla-brand/emails/` consumption context.
- `ro-email-project.md` — referencs `ro-shared/` which no longer exists as separate repo.
- `ro-project.md` — same.

The patches are mechanical; will land in the next session of this work.
