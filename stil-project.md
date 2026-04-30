# Stil — Hylla Design System

The shared visual and interaction layer for every Hylla product. A core repo of pure CSS primitives, design tokens, and binding configurations, plus framework-specific adapter repos that consume those tokens to provide native components in every runtime Hylla ships into. Maintained by Hylla, Inc. Apache 2.0 open source.

Four repos for the design system itself: `stil` (core) + three adapters (`stil-solid`, `stil-swift`, `lykta`). One canonical source of truth for tokens and bindings. Change a token or binding in `stil` and the change propagates through the adapters via automated dependency PRs.

## What Stil Is

Stil is the design system and component infrastructure for Ro-Email, Ro-Browse, Tillsyn, Hylla, the Hylla marketing site, and any future Hylla product. It's distributed as a family of repos:

- **stil** — pure CSS primitives, design tokens, and binding configurations + build script (emits CSS custom properties, JSON tokens, and JSON bindings) + a docs/playground site for visual development
- **stil-solid** — Astro-first component library with Solid for interactivity, consumes Stil
- **stil-swift** — Swift Package providing SwiftUI components, consumes Stil tokens and bindings
- **Lykta** — Go module providing TUI components, consumes Stil tokens and bindings (see `lykta-project.md`)
- **stil-rust** — future, for Linux Ro client (Rust + GTK4)

Hylla products import the appropriate adapter and assemble their UIs from shared components, providing only their main content view plus product-specific commands and actions.

## Architecture

The contract between Stil and its adapters is two JSON files emitted by Stil's build script: `tokens.json` (visual tokens) and `bindings.json` (key-to-action mappings). Each adapter consumes both at its own build time and generates language-specific constants. Drift becomes a build error, not a silent visual or behavioral bug.

```
┌─────────────────────────────────────┐
│ stil (core)                         │
│  TS token definitions               │
│  TS binding definitions             │
│  Pure CSS primitives                │
│  Build → tokens.css/json + bindings.json │
│  + docs/ playground site            │
└──────────────┬──────────────────────┘
               │ tokens.json
               │ bindings.json
               ▼
   ┌───────────┴────┬─────────┬──────────────┐
   ▼                ▼         ▼              ▼
┌─────────┐  ┌─────────┐  ┌──────┐  ┌──────────┐
│stil-solid│  │stil-swift│  │Lykta │  │stil-rust │
│ Astro+   │  │ SwiftUI  │  │TUI   │  │ GTK4     │
│ Solid    │  │ comps    │  │comps │  │ widgets  │
└─────────┘  └─────────┘  └──────┘  └──────────┘
```

## Visual Development: The Stil Playground

The `stil` repo ships with a docs/playground site at `docs/` — a small Astro site that imports `stil`'s CSS and renders every primitive, every variant, every state. You run it locally with `pnpm dev`, edit a token or CSS file, and the page hot-reloads. You see the change immediately.

This site is the **canonical visual reference** for the design system. Browser-rendered adapters (`stil-solid`, Hylla websites, Electron apps) automatically match because they consume the same CSS. Native adapters (`stil-swift`, Lykta, future `stil-rust`) implement to match the playground visually; visual regression testing catches drift.

The playground also doubles as published documentation when deployed (e.g., to `stil.hylla.com`).

### Playwright MCP for Visual Development with Claude Code

Stil development uses Playwright via Claude Code's official Playwright plugin. Install once:

```
claude mcp add playwright npx @playwright/mcp@latest
```

Once installed, Claude Code can drive the playground browser while you work — navigate components, take screenshots of variants, compare visual states across changes. Works through the browser's accessibility tree rather than pixel matching, so it's deterministic and fast. Edit a token, ask Claude to verify the playground still looks right and meets contrast standards, get answers in seconds.

### What Stil's CI Enforces

Anything that should be solved once and inherited everywhere belongs in Stil's CI. Each PR in the `stil` repo runs:

- **Accessibility** via `axe-core` and `@axe-core/playwright`. Every primitive, every variant, every state checked against WCAG AA. Components with violations fail the build.
- **Color contrast** at the token level. Every documented foreground/background token pair verified ≥ 4.5:1 (WCAG AA) or ≥ 7:1 (AAA) for body text. If a token change breaks contrast, the build fails before any component uses it.
- **Visual regression** via Playwright's built-in `expect(page).toHaveScreenshot()`. Baselines stored in git, diffs surface on PRs. Free, no SaaS dependency, no Percy or Chromatic needed at our scale.
- **Keyboard navigation** — verify tab order, focus indicators, focus trap behavior in dialogs, command palette, etc.
- **Reduced motion** — verify `prefers-reduced-motion` is respected by every animated component.
- **Browser compatibility** — Playwright runs across Chrome, Firefox, Safari (WebKit). Primitives must render correctly in all three.
- **Performance budget** — CSS bundle size cap. If the bundle grows past the configured threshold, build fails.

Downstream products consuming Stil never have to re-test these — they're guaranteed at the source. Adapters (`stil-solid`, `stil-swift`, Lykta) inherit a11y by default because their components are built on Stil's primitives.

## Why Separate Repos

Earlier drafts considered one monorepo with adapter subdirectories. Separate repos won out:

- Each ecosystem (npm, Swift Package Manager, Go modules, future crates.io) has its own publishing conventions, versioning expectations, and tooling. One monorepo means fighting all of them.
- Adapters move at different speeds. Solid components evolve faster (web ecosystem moves fast); Swift components are more stable; Lykta components depend on Charm's release cadence.
- Smaller repos are easier to grok, easier to onboard contributors to, easier for outside community to fork.

The contract (`tokens.json` and `bindings.json`) is enough coordination. Adapters can release independently as long as they consume a known Stil version.

## Consistency Across Repos: Auto-Update Workflow

The concern with separate repos is "how does a token or binding change actually reach every product." The workflow uses Renovate for cross-repo coordination.

**Local development** (live propagation):

- Workspace linking (npm workspaces / Go workspaces / SPM local dependencies) lets you check out `stil`, `stil-solid`, `stil-swift`, `lykta`, plus the product you're working on, all linked
- Edit a token in `stil/tokens/colors.ts` or a binding in `stil/bindings/default.ts`
- Stil's build emits new `tokens.json` and `bindings.json`
- Linked adapters pick up the change immediately
- Linked products see the new color or new binding in real time
- This gives you the monorepo experience without monorepo problems

**Production** (automated propagation via Renovate):

- Bump `stil` version, tag a release
- Renovate auto-PRs the upgrade to `stil-solid`, `stil-swift`, `lykta`
- Their CIs run; auto-merge rules apply (see below)
- Adapter version bumps trigger Renovate PRs to Ro-Email, Ro-Browse, Tillsyn, Hylla, and the brand surface repos
- Cascade is mostly hands-off

**Renovate config conventions across all Hylla repos**:

- **Patch versions** auto-merge after CI passes (no human review for `1.2.3` → `1.2.4`)
- **Minor versions** create a PR, auto-merge after CI + 1 human approval
- **Major versions** create a PR for explicit human review (breaking changes possible)
- **Schedule**: weekly check, not hourly (avoids PR noise)
- **Grouping**: group all `@hylla/stil-*` updates into a single PR per consumer; group all `charm.land/*` updates similarly in Lykta; group all internal `github.com/hylla/*` updates similarly in product repos
- **Major bumps in `stil`** never auto-merge anywhere, surface on PRs in every consumer for human review

This is the standard modern workflow. The "many repos" feels heavy on paper but is actually low-friction with automation. We recommend Renovate over Dependabot for the cross-repo grouping and conditional auto-merge — Dependabot works but doesn't coordinate as cleanly.

## stil — Core Repo

The source of truth. Pure CSS, design tokens defined in TypeScript, binding configurations defined in TypeScript, build script that emits the consumable artifacts, plus the playground site.

Contents:

- `tokens/` — TypeScript token definitions: colors, spacing, typography, radii, shadows, motion. Strict types.
- `bindings/` — TypeScript binding definitions: modes, actions, key sequences. Default Hylla binding config (the comprehensive vim baseline).
- `css/` — pure CSS primitives written against the custom properties. No framework dependencies. `.btn`, `.input`, `[data-variant="primary"]`, dialog, banner, badge — the visual atoms expressible in CSS alone.
- `themes/` — light/dark theme variants
- `build/` — script that emits `dist/tokens.css` (custom properties for web/WebView), `dist/tokens.json` (for native consumers), and `dist/bindings.json` (for all consumers)
- `docs/` — Astro playground site rendering every primitive, every variant, every state, plus interactive binding visualization

Output: `@hylla/stil` on npm. Consumers either import the CSS directly (works in any web context) or read the JSON files at their own build time.

## Vim Bindings as Tokens

Bindings are tokens-shaped data — same JSON-export pattern as colors and spacing, lives naturally in `stil/core` alongside them. The `bindings/` subdirectory exports:

- TypeScript types: `Mode` (normal/insert/visual), `Action` (string identifiers), `Binding` (key sequence + action + applicable modes)
- The default Hylla binding config — a comprehensive vim baseline (`j/k/h/l`, `gg/G`, `dd/yy`, `/`, `n/N`, `:`, etc.) plus app-shell bindings (`<C-k>` for command palette, `<C-/>` for cheat sheet, etc.)
- Build script emits `dist/bindings.json` consumed by every adapter

What's split between Stil and the adapters:

- **In Stil (shared as data)**: binding configuration. Which keys map to which actions in which modes. Pure JSON.
- **In adapters (runtime-native code)**: modal state machine, key event capture and dispatch, clipboard/yank implementation. Each adapter handles these natively in its runtime — `keydown` handlers in Solid, `.onKeyPress` in SwiftUI, bubbletea key matching in Go. ~50 lines of dispatch per adapter, hard to abstract usefully and easier to implement natively.

Products extend the default config with their own bindings. Tillsyn adds task-specific actions, Ro-Email adds email-specific, Hylla adds graph-traversal-specific. User overrides happen via per-app config files merged at runtime.

`ro-vim` (the TypeScript bundle injected into WKWebView for vim navigation inside rendered content) consumes `stil/core/bindings` for the bindings it shares with the app level — `j/k` for line nav inside a page is the same `j/k` for message nav in the inbox. ro-vim implements its own DOM-specific dispatch (text selection, hint mode, block-visual on HTML elements) but the binding map is shared.

The yank story across all surfaces: same keybind (`y`) everywhere, different implementations per adapter. Solid uses `navigator.clipboard.writeText()`; Swift uses `NSPasteboard`/`UIPasteboard`; Lykta uses OSC 52 escape sequences (works through tmux/SSH); future Rust uses GDK clipboard. The action handler is registered by the product (each product knows what "yank" means in its context); the clipboard implementation is in each adapter as a small module (~10-30 lines).

## stil-solid — Astro-First Component Library

The web/Electron adapter. **Astro is the primary framework** — components are static `.astro` files that ship zero JS by default. Solid is the interactivity layer — used only for islands where state, real-time updates, or event handling are genuinely needed.

The "Solid" in the name reflects which interactivity framework is used (not React, not Vue), not that everything is Solid components. The default mode is no-JS Astro.

What ships in each form:

- **Astro components (static, zero JS)**: Button, Input, Card, Banner, Badge, layout primitives, typography wrappers — anything that's purely visual and doesn't need state.
- **Solid components (interactive islands)**: Dialog, CommandPalette, Sidebar (with collapse state), Tabs, AIChat, CheatSheet overlay, SettingsPanel — anything where the user expects responsive behavior. These also handle binding dispatch (consuming `bindings.json`).

Consumed by:

- **Hylla websites** (Astro+Solid): static primitives only, no shell components
- **Tillsyn Electron** (Astro+Solid): primitives + shell + bindings
- **Hylla Electron** (Astro+Solid): primitives + shell + bindings
- **Hylla hosted web** (same Astro+Solid codebase as Hylla Electron, deployed as a website): primitives + shell + bindings

stil-solid is scaffolded fresh as the Astro+Solid adapter for Stil — Astro primitives plus Solid for interactive islands, narrower than a full app shell.

Output package: `@hylla/stil-solid` on npm.

## stil-swift — Native Apple Adapter

Swift Package providing SwiftUI components. At build time, reads `tokens.json` and `bindings.json` from a pinned version of `stil` and generates Swift constants for colors, spacing, typography, and bindings. Components match the same vocabulary as `stil-solid`: same names, same visual result, idiomatic SwiftUI implementation.

Two component categories:

- **Primitives**: Button, Input, Card, Dialog, Banner, Badge — visual atoms in SwiftUI form
- **Shell**: Sidebar, CommandPalette, AIChat, CheatSheet, SettingsPanel — app-shell patterns with binding dispatch via `.onKeyPress`

Consumed by:

- **Ro-Email** (macOS, iOS): primitives + shell + bindings
- **Ro-Browse** (macOS, iOS): primitives + shell + bindings

The shell components are the big shared win on Apple platforms. Ro-Email and Ro-Browse have nearly identical chrome — sidebar, list pane, command palette, AI chat sidebar, settings — and differ only in what renders in the main pane (rendered email vs. rendered web page).

Output package: `Stil` on Swift Package Manager (single package with multiple library targets: `StilTokens`, `StilBindings`, `StilPrimitives`, `StilShell`).

## Lykta — Go TUI Adapter

The Go adapter for Stil. Provides tokens (auto-generated from `stil`'s `tokens.json`), bindings (auto-generated from `stil`'s `bindings.json`), and TUI components built on Charm v2 (bubbletea + lipgloss). See `lykta-project.md` for component catalog, architecture, and Charm v2 specifics.

The Go ecosystem doesn't have a separate `stil-go` repo — Lykta is the Go adapter, with tokens and bindings as internal subpackages alongside the components.

Consumed by:

- **Tillsyn TUI** — primary v1 consumer
- **Hylla TUI** (future)
- Any other Hylla Go project that wants brand-consistent terminal output

Output: `github.com/hylla/lykta` on Go modules.

### Why Truecolor in TUIs Is Fine

Modern terminals support 24-bit truecolor — 16 million colors, exact RGB. The terminals that do: iTerm2, Alacritty, Kitty, WezTerm, Ghostty, modern macOS Terminal.app, Windows Terminal, most Linux terminals. tmux supports it with `set -ga terminal-overrides ',*256col*:Tc'`.

In lipgloss, you pass the exact hex from the token:

```go
import (
    "charm.land/lipgloss/v2"
    "github.com/hylla/lykta/tokens"
)

style := lipgloss.NewStyle().
    Foreground(lipgloss.Color(tokens.Brand.Primary)).
    Background(lipgloss.Color(tokens.Surface.Default))
```

lipgloss auto-detects terminal capability and gracefully degrades — truecolor on modern terminals, 256-color fallback on older ones, 16-color on the very oldest. You specify brand hex; it does the right thing per environment.

The old ANSI 216-color cube is mostly superseded. Hylla's exact brand palette renders identically across all surfaces on capable terminals.

## stil-rust — Future

For the Linux Ro client when it ships. Rust crate consuming `tokens.json` and `bindings.json`, providing GTK4 widgets matching the SwiftUI/Solid component vocabulary. Same shape as the other adapters.

Output: `stil-rust` on crates.io (eventually).

## Brand Surface Repos

Beyond dynamic UI, Hylla's brand needs to land on pitch decks, transactional emails, financial transparency reports, and static brand assets (logos, fonts, voice/tone). These don't fit Stil's adapter model because each has its own toolchain, but all consume `stil/dist/tokens.json`. See `hylla-brand-surfaces.md` for the full breakdown of `hylla-decks`, `hylla-emails`, `hylla-pdfs`, and `hylla-brand` repos.

## Token JSON as Source of Truth

The build pipeline:

1. Token and binding definitions written in TypeScript in `stil/tokens/` and `stil/bindings/`
2. Build script generates outputs:
   - `dist/tokens.css` — CSS custom properties for web consumers
   - `dist/tokens.json` — JSON for native consumers
   - `dist/bindings.json` — JSON for all consumers (web, native, brand surface repos can ignore)
3. Each adapter has its own build step that reads the JSON files at the version it's pinned to and generates language-specific constants

This means TypeScript is canonical. If a Swift consumer drifts from the JSON, it's a build error, not a silent bug. Same for Lykta and future Rust.

When Stil bumps a token or binding, adapters consume the new version on their own schedule. A token rename causes downstream build errors immediately on upgrade — explicit, easy to fix, no silent regressions.

## TypeScript-Only Policy

All adapter code that runs in a JS runtime is TypeScript with strict mode. No plain JavaScript anywhere. Strong typing is non-negotiable — design system code is *foundation* code, used everywhere, and silent type drift compounds.

Token and binding definitions in `stil` are TypeScript so:

- Color/spacing/binding-action values have explicit types; runtime errors become compile errors
- Adapters get full IntelliSense for available tokens and bindings
- Refactoring a token or action name updates every TypeScript consumer immediately

For non-JS adapters (Swift, Go, Rust), the JSON contract handles the same role — drift is a build error, not a silent runtime issue.

## What Stil Doesn't Do

- **Doesn't render email or web content** — that's the product's job. Stil styles the chrome around the content.
- **Doesn't handle product-specific behavior** — Ro's vim engine integration with rendered HTML, Tillsyn's task templates, Hylla's connection-discovery UI all live in their respective products. Stil provides the surface and the binding map; products fill them.
- **Doesn't implement modal state machines or clipboard** — those are runtime-native code in the adapters. Stil provides the binding configuration as data.
- **Doesn't include marketing-site-specific patterns** — hero sections, pricing tables, blog post layouts. Those live in the Hylla websites repo, possibly built from Stil primitives but not in Stil itself.
- **Doesn't handle pitch decks, emails, or PDFs** — those are separate brand surface repos that consume Stil's tokens. See `hylla-brand-surfaces.md`.
- **Doesn't try to cover every possible UI pattern** — only the shared ones. If a pattern is used in only one product, it lives in that product.

## Distribution & Licensing

- **License**: Apache 2.0 across all Stil repos and Lykta
- **Source**: all of it, public
- **Use**: free for any purpose, including commercial. No license server, no tier, no key.

Stil and Lykta are foundational infrastructure for Hylla products. Closing them would conflict with the openness tenets across the products that depend on them. Open source is the only license that makes sense.

## Build Order

For Hylla as a whole:

1. **stil** — core tokens, bindings, CSS primitives, JSON exports, themes, playground site
2. **stil-solid** — primitives (Astro), then shell components with binding dispatch (Solid). Scaffold fresh from the same Astro 5 + Solid setup as `stil/main`.
3. **stil-swift** — primitives (SwiftUI), then shell components with binding dispatch
4. **Lykta** — tokens + bindings + TUI components on Charm v2. See `lykta-project.md`.
5. **Brand surface repos** — `hylla-brand`, `hylla-decks`, `hylla-emails`, `hylla-pdfs`. See `hylla-brand-surfaces.md`.
6. **Then product work** — every Hylla product consumes the appropriate adapter from day one

The 2-3 month upfront investment pays back across four products. Without it, four teams (or four sprints of one team) build the same sidebar, the same command palette, the same chat sidebar, the same vim binding logic.

## ToS-Aligned Distribution

Stil is just a software library — no third-party services, no Tailscale, no special distribution constraints. It ships via standard package registries.

## One-Line Architecture

TypeScript token and binding definitions in `stil` → build script emits CSS custom properties (web/WebView), `tokens.json` (native), and `bindings.json` (all consumers) plus an Astro playground site for visual development → adapter repos `stil-solid` (Astro-first with Solid for islands), `stil-swift` (SwiftUI), `lykta` (Charm v2 TUI), and future `stil-rust` (GTK4) each consume the JSON and expose primitive + shell components with binding dispatch in idiomatic form for their runtime → Hylla products import the appropriate adapter and assemble UIs from shared components, providing only product-specific main content and actions. Workspace linking gives live propagation in dev; Renovate auto-PRs handle production version bumps with auto-merge for patches and human review for breaking changes. Apache 2.0 open source; one design system, every Hylla product visually and behaviorally coherent.
