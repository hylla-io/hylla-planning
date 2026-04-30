# Hylla — Styles

Multi-repo workspace for the Hylla design system and its language adapters.

This directory itself is **not** git-tracked. Each subdirectory is its own bare-repo + worktree (`<name>/{.bare/, .git, main/}`). `cd` into any `<name>/main` to get a clean git context for that repo.

## Repos

| Repo | What it is | Consumed by |
| --- | --- | --- |
| `stil/`        | CSS primitives + design tokens + binding vocabulary + playground site (Astro). The source of truth for everything below. | All adapters |
| `stil-swift/`  | SwiftUI primitives + app-shell components. Reads `stil/dist/tokens.json` and `stil/dist/bindings/baseline.json` at build. | ro-email, ro-browse |
| `stil-solid/`  | Astro + Solid-island components. Reads stil's CSS + tokens + bindings. Scaffolded fresh from the same Astro 5 + Solid setup as `stil/main`. | Hylla websites, Tillsyn / Hylla Electron |
| `lykta/`       | Go TUI adapter on bubbletea + lipgloss. Reads tokens + bindings (skips visual concepts that don't translate to TUI). | Tillsyn TUI, future Hylla TUI |
| `ro-vim/`      | TypeScript content-level vim engine for WKWebView. Reads `bindings/baseline.json` for the keymap. | ro-email, ro-browse |

All five are public, Apache 2.0, owned by `hylla-io` on GitHub.

## How shared things flow

`stil` emits build artifacts; adapters consume them at THEIR build time. Adapters never reimplement what stil already provides — they translate.

```
stil/main/src/styles/tokens.css   ─┐
stil/main/src/bindings/*.json     ─┤  pnpm build:tokens   ─┐
                                   │                       │   stil/dist/tokens.json
                                                           ├─→ stil/dist/bindings/baseline.json
                                                           │
            stil-swift  ─→  Stil.Tokens / Stil.Bindings (Swift constants struct)
            stil-solid  ─→  CSS custom-property emit + Solid keymap registry
            lykta       ─→  lipgloss.Style constants + bubbletea key map
            ro-vim      ─→  bindings registry only (DOM-vim subset)
```

Drift between stil and an adapter becomes a **build error in the adapter**, never a runtime bug. Schema versions on the JSON pin compatibility.

## Layout per repo

```
hylla/styles/<name>/
├── .bare/       (bare git repo — push/fetch target)
├── .git         (file containing `gitdir: ./.bare`)
└── main/        (worktree — work happens here)
```

`cd <name>/main` for any git command, build script, edit, etc. The bare repo handles fetch/push transparently. Starship prompt stays clean when sitting at `styles/` because no `.git` exists at this level.

## Working across repos

A typical session:

1. `cd stil/main` — make a token change, `pnpm build:tokens`, verify in playground.
2. `cd ../../stil-swift/main` — bump dep on stil, regenerate Swift constants, build.
3. `cd ../../ro-email/main` (when it exists) — pull updated stil-swift, rebuild.

Renovate auto-PRs handle production version bumps once the adapters publish.

## Conventions

- **All TypeScript, no plain JS.** Astro `<script>` blocks compile as TS via the strict tsconfig.
- **No third-party color/spacing/font picks** — only stil tokens.
- **No re-implementing primitives** in adapter repos. If a thing is missing, add it to stil first.
- **Per-repo CLAUDE.md** lives in each `<name>/main/` (or its parent) where it applies. This README is workspace-level orientation, not per-repo guidance.

## Quick start

- View the playground: `cd stil/main && pnpm dev` → `http://localhost:4321/`
- Build adapter artifacts: `cd stil/main && pnpm build:tokens` → emits `dist/tokens.json` and `dist/bindings/baseline.json`
- Mobile preview: open the playground in Chrome, `Cmd+Option+I`, `Cmd+Shift+M` (device toolbar), pick iPhone 14 Pro.
