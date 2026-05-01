# Next — Handoff for the Next Session

The current Claude conversation lived under `/Users/evanschultz/Documents/Code/hylla/styles/`
which is now a stub (just `.claude/settings.local.json`). The next session should launch from
`/Users/evanschultz/Documents/Code/hylla/` directly so the project root matches the actual
work. This file is the carry-forward so context isn't lost.

**Authoritative source-of-truth for cross-product architecture: `hylla-architecture.md` in
this directory.** Read that first.

This file changes turn-over-turn. `hylla-architecture.md` is durable. Don't conflate them.

---

## 1. State of the world (as of 2026-04-30)

### 1.1 Repos and their state

| Repo | At `hylla/` | GitHub | State |
|---|---|---|---|
| `hylla-planning` | ✅ here | ✅ `hylla-io/hylla-planning` | This repo. Source-of-truth lives in `hylla-architecture.md`. |
| `stil` | ✅ here | ✅ `hylla-io/stil` | Active Astro+Solid playground. Mobile chrome shipped (`447b47e`). |
| `stil-swift` | ✅ here | ✅ `hylla-io/stil-swift` | Skeleton (LICENSE + README only). To scaffold next. |
| `stil-solid` | ✅ here | ✅ `hylla-io/stil-solid` | Skeleton (LICENSE + README, sjal refs cleaned `6253e32`). To scaffold (primitives) next. |
| `lykta` | ✅ here | ✅ `hylla-io/lykta` (assumed) | Skeleton. Phase 2 unless TUI styling work begins. |
| `ro-vim` | ✅ here | ✅ `hylla-io/ro-vim` (assumed) | Skeleton. **Rename to `hylla-vim` decided but not executed.** |
| `hylla-vim` | ❌ not yet | ❌ not yet | Will be created from `ro-vim` rename, sources extracted from `stil/main/src/scripts/vim-controller.ts`. |
| `hylla-shared` | ❌ not yet | ❌ not yet | NEW — Go module. Pan-product backend core. |
| `hylla-brand` | ❌ not yet | ❌ not yet | NEW — groups `assets/` + `decks/` (Slidev) + `emails/` (JSX-Email) + `pdfs/` (Typst). |
| `hylla-play` | ❌ not yet | ❌ not yet | NEW — cross-tool playground (web + swift + decks/emails/pdfs sub-playgrounds). |
| `hylla-website` | ❌ not yet | ❌ not yet | NEW — Astro+Solid marketing site at hylla.io. Phase 1 essential. |
| `license-server` | ❌ not yet | ❌ not yet | NEW — Go service. Stripe webhook + Ed25519 issuer + email sender. |
| `tillsyn` | ✅ here | ✅ `evanmschultz/tillsyn` | Active Go (daemon + TUI). Module path rename to `hylla-io/tillsyn` deferred. |
| `hylla` | ✅ here | ✅ `evanmschultz/hylla` (assumed) | Active Go (CLI + TUI). Module path rename deferred. |
| `ro` | ✅ here | ❌ planning only | Will host `ro-email/` and `ro-browse/` later. |
| `autent`, `blick`, `laslig`, `rak`, `ta`, `valv` | ✅ here | ?  | Internal Hylla-side Go projects. **Never fully explored.** |
| `old` | ✅ here | ? | **Never peeked.** Could be safe-to-delete historical, could be live. |
| `docs`, `research` | ✅ here | ? | **Never explored.** |
| `sjal` | ✅ here | ? | Deprecated, staying for now. |
| `PLAN.md` | ✅ here | — | **Out of date per dev. Don't read.** |
| `styles` | ✅ here (stub) | — | Empty except for prior session's `.claude/`. Delete after the next session is alive. |
| `hylla_logos` | ✅ here | — | Static brand assets. May move into `hylla-brand/assets/` when scaffolded. |

### 1.2 Existing committed work this session

- `stil` (`hylla/stil/main/`) — `447b47e feat(stil): wire mobile sheet gestures and edge-swipe drawer`
- `stil-solid` (`hylla/stil-solid/main/`) — `6253e32 docs: drop sjal references, plan fresh scaffold from stil/main`
- `hylla-planning` (this repo) — `084bc40 docs: initial planning + architecture source-of-truth`

### 1.3 Mobile chrome status (in `stil`)

Done: two-icon transparent topbar, BottomTabs with pull-handle, MobileCommandFab,
RightAside as bottom-sheet on mobile, drag-handle resize (closed/half/full), body
swipe-down-to-contract, header horizontal-swipe-to-cycle modes, tap-outside-to-close,
edge-swipe-from-left to open drawer, vim controller with capability-based gate.

Deferred (in `stil-mobile-chrome.md`): top dropdown surface, native-feeling drag follow,
drag from BottomTabs handle directly into half/full, compose action wiring, Capacitor
keyboard plugin, iOS edge-swipe-back conflict.

---

## 2. Open admin items (no engineering blocker, run in parallel)

In dependency order:

- **EIN** via IRS online — same-day for US-incorporated entities. Hylla, Inc. has Delaware
  certificate of incorporation already.
- **83(b) election** — within 30 days of stock issuance, certified mail.
- **DUNS request** at https://developer.apple.com/enroll/duns-lookup/ — playbook in
  `apple-developer-enrollment.md`. Use registered-agent address, burn email
  (`duns@hylla.io`), Google Voice number, marketing opt-out. ~7 business days wall-clock.
- **Apple Developer Program org enrollment** — after DUNS issues. $99/yr.
- **Stripe account setup** for Hylla, Inc.
- **Renovate GitHub App install** at `hylla-io` org level — see `renovate-setup.md`.

---

## 3. Open engineering items (priority order)

### 3.1 First — patch out-of-sync per-product docs in this repo

Listed in `hylla-architecture.md §11`. Mechanical, ~15 min total:

- `tillsyn-project.md` — Surfaces section currently lists Capacitor + Electron as Phase 1; pivot to native Swift macOS+iOS. Phase 2 Electron + Capacitor.
- `hylla-brand-surfaces.md` — describes four separate repos; should be one grouped `hylla-brand/`.
- `stil-project.md` — add `hylla-play`, `hylla-shared`, `hylla-vim` sections; update repo list.
- `lykta-project.md` — add Phase 2 deferral note.
- `hylla-project.md` — add Apple-only-now context.
- `license-server.md` — note `hylla-brand/emails/` consumption.
- `ro-email-project.md`, `ro-project.md` — `ro-shared/` no longer separate (merged into `hylla-shared/ro/`).

Each per-product doc should also include a top-of-file "Defers to `hylla-architecture.md` for cross-cutting concerns" line.

### 3.2 Second — execute the `ro-vim` → `hylla-vim` rename

- Local: `mv hylla/ro-vim hylla/hylla-vim` and update its remote URL.
- GitHub: rename `hylla-io/ro-vim` to `hylla-io/hylla-vim` (Settings → Rename). GitHub creates redirect automatically.
- Update any references in already-committed code (probably none yet, since ro-vim is just a skeleton).

### 3.3 Third — foundation scaffolds in parallel

Per `hylla-architecture.md §9`. Day-1 parallel scaffolds:

- `stil-swift/main/Package.swift` — four library targets (`StilTokens`, `StilBindings`, `StilPrimitives`, `StilShell`). SPM build-tool plugin reads `stil/dist/tokens.json`.
- `stil-solid/main/` — Astro 5 + Solid scaffold mirroring `stil/main`'s package.json. Primitives only for Phase 1.
- `hylla-shared/main/` — `go.mod`, `magefile.go` with `XCFramework` + `Test` targets, `mobile/mobile.go` exposing one `Hello() string` symbol. Verifies the gomobile pipeline.
- `hylla-vim/main/` (after rename) — `package.json`, sources from `stil/main/src/scripts/vim-controller.ts`.
- `hylla-play/main/` — Xcode workspace skeleton + pnpm workspace at root for web/decks/emails/pdfs sub-playgrounds.
- `hylla-brand/main/` — `assets/` + skeleton `decks/`, `emails/`, `pdfs/` subdirs.

Day-3 sequential after gomobile pipeline green:

- End-to-end pipeline proof: `hylla-play/swift/ContentView.swift` calls `HyllaCore.Hello()` and renders the result.
- First component vertical: port `Button.astro` to `StilPrimitives.Button`.

### 3.4 Fourth — Phase 1 critical path repos

- `hylla-website/main/` — Astro+Solid marketing site, Stripe Checkout, license activation page. Required before any iOS app can charge.
- `license-server/main/` — Stripe webhook listener, Ed25519 token issuer, email sender (consumes `hylla-brand/emails/`).
- `hylla-brand/decks/` — first Slidev pitch deck template. **Critical for YC + investor decks** per dev's stated priority.
- `hylla-brand/emails/` — license-delivery + magic-link templates.

### 3.5 Fifth — products

- Tillsyn macOS Swift app at `tillsyn/swift-mac/` — wraps existing daemon's HTTP API, consumes `stil-swift` + `hylla-shared`. Dogfood target.
- Tillsyn iOS Swift app at `tillsyn/swift-ios/`.
- ro-email macOS skeleton.
- ro-browse macOS skeleton (write fresh, no Nook source).

---

## 4. Things never explored (real gaps)

The next session should at least peek these before assuming they don't matter:

- `hylla/tillsyn/main/CLAUDE.md` (36k) — Tillsyn's project rules / drop workflow / cascade plan. Read at minimum the "Coordination Model" + "Cascade Plan" + "Cascade Tree Structure" sections. May affect how Tillsyn's Swift apps plug into the existing daemon.
- `hylla/tillsyn/main/WIKI.md` (30k) — living wiki. Read the architecture sections.
- `hylla/old/` — never peeked. Could be safe-to-delete or could be live. **Don't delete without inspection.**
- `hylla/autent/`, `hylla/blick/`, `hylla/laslig/`, `hylla/rak/`, `hylla/ta/`, `hylla/valv/` — Hylla-internal Go projects. Read each one's README + go.mod to understand what they are and whether they participate in the cross-product DAG.
- `hylla/docs/`, `hylla/research/` — never explored.
- `hylla/PLAN.md` — **out of date per dev. Don't read.**

---

## 5. Open questions (waiting for dev answers)

These were enumerated in earlier turns and are still open:

- **U-1**: Hylla GitHub org confirmed at `github.com/hylla-io` (verified via prior pushes).
- **U-2**: Module-path rename — when to migrate `evanmschultz/tillsyn` and `evanmschultz/hylla` to `hylla-io/*`. Likely deferred to a "rename slice" later. **Don't rename without dev say-so** — those repos might have published binaries / consumers.
- **U-3**: Stripe account setup — does it exist for Hylla, Inc. yet?
- **U-4**: `hylla-website` initial scope — does it consume `stil-solid` primitives (forces stil-solid scaffold first) or stil CSS directly? Recommendation: stil-solid primitives.
- **U-5**: `lykta` — scaffold now or wait for Tillsyn TUI styling work? Recommendation: wait.
- **U-6**: When does `ro-vim` → `hylla-vim` rename happen? Recommendation: now-ish, since `ro-vim` is just a skeleton.

---

## 6. Conventions reminders (from `hylla-architecture.md`)

These bear repeating because they're easy to forget:

- **TOML over YAML**. YAML only when tool-required (GitHub Actions).
- **Permanent 0.x.y versioning** for every Hylla package. Never go to 1.0.
- **Three-tier contribution model**: platform tier (semver, RFC for breaking), product tier (feature PRs), tooling tier (internal-ish).
- **No App Store payment ever** — iOS apps free-download; payment via Stripe-on-web only; activation via Universal Link or pasted code. No payment UI inside iOS apps.
- **No reading Nook's source** for ro-browse. Public docs / READMEs / blog posts only. Cite as inspiration in `ro-browse/README.md`.
- **Bridge protocol JSON lives in `stil/`**, not `hylla-shared/`. One stil release covers token + bindings + bridge changes.
- **`ro-shared` does not exist as its own repo** — merged into `hylla-shared/ro/{gmail,webkit,llm}`. Tillsyn imports only what it uses; Go's tree-shaking handles the rest.
- **`hylla-play` is one repo** with sub-playgrounds inside (web, swift, decks, emails, pdfs). Path-links to source repos.
- **Subagent prompts must include the Section 0 + numbered-body output format directive verbatim** when delegating substantive work.

---

## 7. How to launch the next session

```bash
# From any terminal
cd /Users/evanschultz/Documents/Code/hylla
claude

# (No --add-dir flag needed — claude project root = hylla/, all subdirs accessible)

# Once the new session is alive and you've confirmed it works, you can clean up:
rm -rf /Users/evanschultz/Documents/Code/hylla/styles
```

After the new session loads, point it at this file: *"Read `hylla-planning/NEXT.md` and
`hylla-planning/hylla-architecture.md` first. They're the carry-forward from a prior
session. Then proceed with the engineering items in `NEXT.md` §3, in order."*

The new session won't have the old conversation's auto-memory (memory is keyed to the
launch cwd hash). It will have *this* file and `hylla-architecture.md` as the durable
record. That's by design.

---

## 8. Reading list — every md the next session must inspect

Ordered by priority. For each: where it lives, what it's authoritative for, and how
fresh it is relative to this session's decisions.

### 8.1 Tier-0 — read first

These define the current architecture and the carry-forward.

| File | Status | Notes |
|---|---|---|
| `hylla-planning/NEXT.md` | ✅ current (this file) | Carry-forward + reading list + resume instructions |
| `hylla-planning/hylla-architecture.md` | ✅ current | Cross-product source-of-truth — all recent decisions live here |
| `hylla-planning/apple-developer-enrollment.md` | ✅ current | DUNS playbook + D&B mitigation |
| `hylla-planning/renovate-setup.md` | ✅ current | GitHub App install + per-repo config |
| `hylla-planning/stil-mobile-chrome.md` | ✅ current | Mobile chrome shipped in `stil`; deferred items list |

### 8.2 Tier-1 — patch before scaffolding

Per-product / per-adapter docs that pre-date this session's pivots and need updating.
Listed with what's stale.

| File | Status | What changed since |
|---|---|---|
| `hylla-planning/tillsyn-project.md` | ⚠️ stale | "Surfaces" still says Capacitor mobile + Electron desktop. Needs Phase 1 native-Swift macOS+iOS / Phase 2 Electron+Capacitor split. iOS activation flow added (current); Phase 1 surfaces section out of date. |
| `hylla-planning/hylla-brand-surfaces.md` | ⚠️ stale | Describes four separate repos (`hylla-brand`, `hylla-decks`, `hylla-emails`, `hylla-pdfs`). Decision: **one** grouped repo `hylla-brand/` with `assets/` + `decks/` + `emails/` + `pdfs/` subdirs. |
| `hylla-planning/stil-project.md` | ⚠️ partially stale | sjal references gone (✅). Missing: `hylla-play`, `hylla-shared`, `hylla-vim` repo entries; permanent 0.x.y versioning; bridge protocol JSON addition. |
| `hylla-planning/lykta-project.md` | ⚠️ stale | No Phase 2 deferral note. Otherwise unchanged. |
| `hylla-planning/hylla-project.md` | ⚠️ stale | No Apple-only-now context. Hylla product is desktop-only, no iOS app planned. |
| `hylla-planning/license-server.md` | ⚠️ stale | Doesn't mention `hylla-brand/emails/` consumption pattern. |
| `hylla-planning/ro-email-project.md` | ⚠️ partially stale | sjal removed (✅), iOS distribution split added (✅). Stale: `ro-shared/` listed as separate repo — it's now `hylla-shared/ro/{gmail,webkit,llm}/` sub-packages. |
| `hylla-planning/ro-project.md` | ⚠️ partially stale | Same as ro-email-project.md — `ro-shared/` reference needs updating. |

### 8.3 Tier-2 — durable but possibly drift-prone

Read for context; may or may not need updating depending on what the next session decides.

| File | Status | Notes |
|---|---|---|
| `hylla-planning/hylla-cloud-auth.md` | unknown | Never read this session. |
| `hylla-planning/hylla-investor.md` | unknown | Investor-facing materials. Read before any fundraising deck work. |
| `hylla-planning/github-org-followups.md` | unknown | Never read this session. Probably has org-level setup tasks. |
| `hylla-planning/README.md` | partially stale | sjal cleaned; layout description may be out of date now that planning lives at `hylla-planning/`. |

### 8.4 Tier-3 — Tillsyn's own project rules (real gap, never fully read)

Active Go project at `hylla/tillsyn/main/` with substantial rules + workflow. Must
read before any change touches Tillsyn's existing code (daemon, TUI, mage build, drops).

| File | Size | Authoritative for |
|---|---|---|
| `hylla/tillsyn/main/CLAUDE.md` | 36k | Coordination model, drop workflow, cascade plan, Tillsyn-side project rules |
| `hylla/tillsyn/main/WIKI.md` | 30k | Living wiki for Tillsyn architecture |
| `hylla/tillsyn/main/AGENTS.md` | 13k | Tillsyn's agent definitions / role contracts |
| `hylla/tillsyn/main/PLAN.md` | 208k | Tillsyn's cascade plan (huge — skim, don't read linearly) |
| `hylla/tillsyn/main/AGENT_CASCADE_DESIGN.md` | 34k | Cascade architecture details |
| `hylla/tillsyn/main/STEWARD_ORCH_PROMPT.md` | 43k | STEWARD orchestrator prompt |
| `hylla/tillsyn/main/SEMI-FORMAL-REASONING.md` | 8k | Tillsyn's local reasoning rules |
| `hylla/tillsyn/main/REFINEMENTS.md` | 9k | In-flight refinements |
| `hylla/tillsyn/main/HYLLA_REFINEMENTS.md` | 5k | Hylla-side refinements affecting Tillsyn |
| `hylla/tillsyn/main/HYLLA_WIKI.md` | 5k | Hylla-side wiki excerpts |
| `hylla/tillsyn/main/HYLLA_FEEDBACK.md` | 2k | Feedback log |
| `hylla/tillsyn/main/LEDGER.md` | 3k | Decision ledger |
| `hylla/tillsyn/main/WIKI_CHANGELOG.md` | <1k | Wiki changelog |
| `hylla/tillsyn/main/README.md` | 82k | Public-facing README (huge — skim) |
| `hylla/tillsyn/main/CONTRIBUTING.md` | 4k | Contribution guide |
| `hylla/tillsyn/main/tillsyn-project.md` | 29k | Likely a copy/sibling of the planning version — reconcile |
| `hylla/tillsyn/main/DROP_1_75_ORCH_PROMPT.md` | 5k | Active drop's orch prompt |
| `hylla/tillsyn/main/workflow/example/drops/WORKFLOW.md` | — | Drop workflow definition (CLAUDE.md says "read at start of every drop") |

### 8.5 Tier-4 — never explored (real gaps, must peek)

Could be safe to ignore, could be live. The next session should do a 2-minute peek
on each:

- `hylla/old/` — never inspected. Could be archived legacy or could be live.
- `hylla/autent/` — internal Go project, has `magefiles/`. Unknown purpose.
- `hylla/blick/` — internal Go project. Unknown purpose.
- `hylla/laslig/` — internal Go project. Tillsyn's `evanmschultz/hylla` go.mod imports it.
- `hylla/rak/` — internal Go project.
- `hylla/ta/` — internal Go project.
- `hylla/valv/` — internal Go project.
- `hylla/docs/` — never explored.
- `hylla/research/` — never explored.
- `hylla/sjal/` — deprecated per dev; staying for now.
- `hylla/PLAN.md` — **out of date per dev. Don't read.**
- `hylla/hylla_logos/` — static brand assets at hylla root level. May move into `hylla-brand/assets/` when scaffolded; for now, separate from `hylla-planning/assets/hylla_logos/`.

### 8.6 Tier-5 — adapter-repo READMEs (skim each before touching)

Each adapter repo has its own README that may or may not reflect this session's
decisions:

- `hylla/stil/main/README.md` — small, current.
- `hylla/stil-swift/main/README.md` — skeleton.
- `hylla/stil-solid/main/README.md` — sjal cleaned this session (`6253e32`).
- `hylla/lykta/main/README.md` — skeleton.
- `hylla/ro-vim/main/README.md` — skeleton (will rename to `hylla-vim/`).

---

## 9. Things I haven't done that might bite

- **Hooks not migrated** — `~/.claude/hooks/save_tillsyn_auth.sh` etc. fire per-session, not per-cwd. They should still work. Not verified.
- **MCP servers** — same. The Tillsyn MCP, Hylla MCP, Playwright MCP, Context7 MCP are all configured at the user level (`~/.claude/`), not project level. Should follow the new session.
- **Auto-memory** — the prior session has accumulated memory under `~/.claude/projects/-Users-evanschultz-Documents-Code-hylla-styles/memory/`. The new session creates a fresh memory dir at `~/.claude/projects/-Users-evanschultz-Documents-Code-hylla/memory/`. The MEMORY.md in this file's directory is NOT auto-loaded by the new session — the new session's memory starts empty. **This handoff doc + `hylla-architecture.md` are the only context carry-forward.**
- **The unfamiliar dirs (`autent` etc.)** — never inspected. The next session should peek them before making assumptions.

If something is missing from this doc that the next session needs, that's a bug in this
handoff. Update this file when you notice a gap.
