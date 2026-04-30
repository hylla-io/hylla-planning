# Lykta — Hylla TUI Adapter

The Go adapter for the Stil design system. Provides design tokens (auto-generated from Stil's `tokens.json`), key bindings (auto-generated from Stil's `bindings.json`), and a reusable component library for terminal user interfaces built on **Charm v2** — Bubble Tea v2, Bubbles v2, and Lip Gloss v2. Maintained by Hylla, Inc. Apache 2.0 open source.

The TUI counterpart to `stil-solid` and `stil-swift`. Tillsyn's TUI, Hylla's future TUI, and any Hylla Go project that wants brand-consistent terminal output import Lykta.

## What Lykta Is

Lykta is the Go module for everything Stil-related in Go. It includes:

- **Tokens** — Stil's design tokens as Go constants (colors, spacing, typographic emphasis flags). Auto-generated from `stil`'s `tokens.json` at Lykta's build time. No bubbletea dependency.
- **Bindings** — Stil's key bindings as Go constants (mode/action/key tuples). Auto-generated from `stil`'s `bindings.json`. Lykta components consume these in their `Update` methods.
- **Components** — opinionated, branded, composed TUI components built on Charm v2. Used by Hylla TUI products.

The Go ecosystem doesn't have a separate `stil-go` repo. Lykta is the Go adapter, and consumers wanting tokens-only import just `lykta/tokens` — no bubbletea dependency pulled in.

## Charm v2 Only

Lykta uses Charm v2 packages exclusively. Import paths use the new vanity domain:

```go
import (
    tea "charm.land/bubbletea/v2"
    "charm.land/bubbles/v2/list"
    "charm.land/bubbles/v2/viewport"
    "charm.land/lipgloss/v2"
    "charm.land/fantasy"  // (no /v2; fantasy was created at charm.land directly)
)
```

Sub-packages follow the same pattern: `charm.land/bubbles/v2/list`, `charm.land/bubbles/v2/viewport`, `charm.land/bubbles/v2/textinput`, etc.

Lykta does **not** depend on the legacy `github.com/charmbracelet/*` v1 paths. Charm's v2 release introduced significant API changes (declarative `View` fields, the new Cursed Renderer, removal of `AdaptiveColor`, key event renames) and Lykta is built against v2 from day one.

### Light/Dark Theme Detection in v2

Lip Gloss v2 removed `AdaptiveColor`. Theme detection is now manual. Lykta wraps the recommended approach — querying the terminal's background color via Bubble Tea's message system:

```go
func (m model) Init() tea.Cmd {
    return tea.RequestBackgroundColor
}

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.BackgroundColorMsg:
        m.theme = lykta.ThemeForBackground(msg.Color)
    }
    // ...
}
```

Lykta's `ThemeForBackground` returns the appropriate theme (light or dark) given the terminal's background. Components consuming `lykta/tokens` automatically pick up the active theme. This properly queries the correct inputs and outputs and happens in lockstep with the application — including remote SSH sessions.

The `charm.land/lipgloss/v2/compat` escape hatch exists for non-bubbletea contexts, but Lykta components are bubbletea-native, so we use the proper v2 path.

## Why One Adapter, Not Two

`stil-solid` and `stil-swift` each ship both visual primitives and app-shell components in one package. The Go equivalent should follow the same pattern. Splitting tokens into `stil-go` and components into a separate `lykta` would be the only asymmetric adapter.

The internal package structure preserves the decoupling for Go consumers who want it:

- `lykta/tokens` — pure constants, no dependencies beyond stdlib
- `lykta/bindings` — pure constants, no dependencies beyond stdlib
- `lykta/pane`, `lykta/list`, etc. — components that depend on tokens, bindings, and Charm v2

A Go web server wanting brand-colored log output imports just `lykta/tokens`. A TUI imports `lykta/list` and gets the component plus its dependencies via Go's transitive resolution.

## Architecture

Lykta sits one layer above Charm v2's bubbles and lipgloss. Bubbles gives you primitives (textinput, list, viewport, spinner). Lip Gloss gives you styling. Lykta gives you *opinionated, branded, composed* components — the TUI equivalents of `stil-swift`'s shell components — themed via Stil tokens and wired up with Stil bindings.

```
┌──────────────────────────────────┐
│ Tillsyn TUI / Hylla TUI / etc.   │
│  (consumes Lykta + Charm v2)     │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│ Lykta                            │
│  ├── tokens/   (from tokens.json)│
│  ├── bindings/ (from bindings.json)│
│  ├── pane/                       │
│  ├── list/                       │
│  ├── input/                      │
│  └── feedback/                   │
└─────────┬─────────────┬──────────┘
          │             │
          ▼             ▼
┌─────────────────────┐  ┌─────────────┐
│ charm.land/v2 stack │  │ stil        │
│ bubbletea/bubbles   │  │ tokens.json │
│ lipgloss            │  │ bindings.json│
└─────────────────────┘  └─────────────┘
```

Each Lykta component is a bubbletea v2 `Model` styled via lipgloss using `lykta/tokens`. Components consume `lykta/bindings` in their `Update` methods to dispatch on key events. Consumers compose Lykta models inside their own bubbletea v2 programs.

## How Lykta Connects to Stil

Direct: at Lykta's build time, a small Go script reads `tokens.json` and `bindings.json` from a pinned version of Stil and emits `lykta/tokens/*.go` and `lykta/bindings/*.go` containing constants.

```
stil/tokens/colors.ts       →  stil build  →  tokens.json
stil/bindings/default.ts    →               →  bindings.json
                                                   │
                                                   ▼
                                       lykta build step
                                                   │
                                                   ▼
                                lykta/tokens/colors.go (auto-generated)
                                lykta/bindings/keys.go (auto-generated)
                                                   │
                                                   ▼
                                lykta components import these
```

When Stil bumps a token or binding, Lykta consumes the new version on its own schedule. Renovate auto-PRs the upgrade; if CI passes, you merge. A token rename or binding action change causes a downstream build error immediately on upgrade — explicit, easy to fix, no silent regressions.

## Component Categories

### Layout

- `Pane` — bordered, titled rectangular region with content
- `Split` — horizontal or vertical split between two panes, configurable ratio
- `Tabs` — tabbed pane group with keyboard navigation
- `ThreePane` — sidebar + list + detail, the dominant Tillsyn layout

### Data Display

- `List` — scrollable list with selection, multi-select, item icons, status indicators
- `Tree` — collapsible hierarchical view for graph/filesystem-like data
- `Table` — rows and columns with sortable headers, fixed and scrolling regions
- `KeyValue` — labeled fields, optionally editable
- `Diff` — side-by-side or unified diff rendering

### Input

- `CommandPrompt` — `:` / `Cmd+K` modal command palette with autocomplete and recent history
- `TextInput` — branded wrapper around bubbles v2 textinput
- `Form` — multi-field form with tab navigation and validation
- `Select` — keyboard-navigable selection from a list of options

### Feedback

- `StatusBar` — bottom-of-screen status with mode indicator, key hints, optional sections
- `Modal` — overlay dialog for confirmations, errors, info
- `Toast` — transient notification at top or bottom
- `Spinner` — branded loading indicator
- `Progress` — branded progress bar

### Behavior Helpers

- `KeyBindings` — wraps `lykta/bindings` for declarative use in components, with help generation
- `HelpOverlay` — `?` toggleable help screen showing all current bindings (driven by `lykta/bindings`)
- `ModeIndicator` — vim-style mode display (normal/insert/visual)
- `Yank` — clipboard implementation using OSC 52 escape sequences (works through tmux/SSH)

## Vim-Modal Behavior

Lykta components support modal interaction natively, driven by the bindings exported from `lykta/bindings`. A `Pane` knows whether it's in normal/insert/visual mode; key handling routes accordingly. Modes propagate from the consumer's top-level program down through nested components.

This matches the Ro vim experience pattern and the Tillsyn/Hylla Electron experience pattern: same modal vocabulary, same key map (since they all consume the same `bindings.json` from Stil), different runtimes. A user who knows Tillsyn's desktop keybindings carries them to the TUI without relearning.

The yank action specifically uses OSC 52 escape sequences for clipboard write. This works through tmux, SSH, and most terminal multiplexers — important because TUI users often work in remote shells where direct clipboard access isn't available.

## Visual Development

Lykta ships with an examples program at `lykta/examples/showcase` that runs as a TUI demo, rendering every component, every variant, every state. Run `go run ./examples/showcase` to see them all in your terminal.

This is the TUI equivalent of `stil`'s browser playground. Visually verify changes here before products consume the new version.

For visual regression testing in CI, capture terminal output via `vhs` (Charm's terminal recording tool) and compare against baseline tapes. This catches color drift, layout shifts, and binding-related regressions in the TUI surface.

## Why Truecolor Works in TUIs

Modern terminals support 24-bit truecolor — 16 million colors, exact RGB. The terminals that do: iTerm2, Alacritty, Kitty, WezTerm, Ghostty, modern macOS Terminal.app, Windows Terminal, most Linux terminals.

In Lip Gloss v2, you pass the exact hex from the token:

```go
import (
    "charm.land/lipgloss/v2"
    "github.com/hylla/lykta/tokens"
)

style := lipgloss.NewStyle().
    Foreground(lipgloss.Color(tokens.Brand.Primary)).
    Background(lipgloss.Color(tokens.Surface.Default)).
    Bold(tokens.Type.Heading.Bold)
```

Lip Gloss auto-detects terminal capability and gracefully degrades — truecolor on modern terminals, 256-color fallback on older ones, 16-color on the very oldest. You specify brand hex; it does the right thing per environment.

The old ANSI 216-color cube is mostly superseded. Hylla's exact brand palette renders identically across all surfaces on capable terminals.

## Auto-Update Workflow

Same Renovate pattern as Stil and the other adapters. See `stil-project.md` for the full cross-repo cascade rules. Lykta-specific notes:

- Group all `charm.land/*` updates into a single PR per release. Charm v2 packages move together.
- Group all `github.com/hylla/stil` updates separately, since those drive Lykta's own version bumps via the auto-generated tokens and bindings.
- Patch bumps from Stil auto-merge after CI; minor and major need review.

## What Lykta Doesn't Do

- **Doesn't replace Bubble Tea or Bubbles** — those are the foundation. Lykta builds on them.
- **Doesn't ship product-specific components** — Tillsyn's kanban view, Hylla's graph traversal UI live in their respective products. Lykta provides the panes and lists; products fill them with content.
- **Doesn't try to cover every possible TUI pattern** — only the ones shared across Hylla TUIs. Niche components live in products.
- **Doesn't define bindings** — those come from `stil/core/bindings`. Lykta consumes them.

## Distribution & Licensing

- **License**: Apache 2.0
- **Source**: public
- **Use**: free for any purpose. No license server. No tier.

Output: `github.com/hylla/lykta` on Go modules.

## Build Order

In the broader Hylla sequence (see `stil-project.md`):

1. stil core (tokens + bindings + CSS)
2. stil-solid, stil-swift
3. **Lykta** — including the tokens and bindings subpackages and the component library
4. Tillsyn TUI is the first consumer; Hylla TUI follows when Hylla TUI ships

## Repo Structure

```
lykta/ (Apache 2.0, public)
├── tokens/         auto-generated from stil's tokens.json (no bubbletea dep)
├── bindings/       auto-generated from stil's bindings.json (no bubbletea dep)
├── pane/           Pane, Split, Tabs, ThreePane
├── list/           List, Tree, Table, KeyValue, Diff
├── input/          CommandPrompt, TextInput, Form, Select
├── feedback/       StatusBar, Modal, Toast, Spinner, Progress
├── behavior/       KeyBindings, HelpOverlay, ModeIndicator, Yank
├── examples/
│   └── showcase/   runnable TUI demo of every component (visual playground)
├── build/          script that reads tokens.json + bindings.json → generates *.go files
└── docs/
```

Each subdirectory under the root is a separately importable subpackage. Consumers import only what they use; Go's transitive dependency resolution pulls in only what's needed.

## ToS-Aligned Distribution

Lykta is just a Go module — no third-party services, no Tailscale, no special distribution constraints. It ships via Go modules.

## One-Line Architecture

Charm v2 (`charm.land/bubbletea/v2` + `charm.land/bubbles/v2` + `charm.land/lipgloss/v2`) → Lykta wraps these with opinionated, composed components (panes, lists, command prompts, status bars, modals, tree views) themed via auto-generated `lykta/tokens` from Stil's `tokens.json` and dispatched via `lykta/bindings` from Stil's `bindings.json` → Hylla TUI products (Tillsyn TUI, future Hylla TUI) import Lykta and compose their product-specific views inside Lykta's layouts. Yank uses OSC 52 for tmux/SSH-compatible clipboard. Apache 2.0 open source; the TUI counterpart to stil-solid and stil-swift; same brand, same modal vocabulary, every Hylla terminal app visually and behaviorally coherent.
