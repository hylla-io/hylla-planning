# Ro-Email — WebKit-Native Email Client

A native email client for Gmail with engine parity across desktop and mobile, vim-first interaction, local-first architecture, and AI features powered by the user's choice of provider — including their own home Ollama via Tailscale. Maintained by Hylla, Inc. Apache 2.0 open source. Local-first, user-owned: the user has their own Tailscale account, no user data on Hylla servers. Sync is a paid feature in official builds; anyone can build from source.

Sister product to Ro-Browse. Shares core packages, vim engine, and license server. Designed for the same audience: power users who run their own infrastructure and want privacy by construction, not by promise.

## Product Position

For email power users who want Superhuman-class speed and AI without third-party servers in the loop. Each user's data flows: Google → user's devices and home machine → user. Hylla hosts the license server and nothing else.

Versus Superhuman: same 100ms feel, same keyboard-first triage, same AI search and chat. Different on three things that matter: nothing routes through Hylla servers (Superhuman runs significant backend infrastructure for AI, vector search, settings, team features, tracking pixels); fully open source under Apache 2.0; vim-modal interaction throughout the app, not just shortcut bindings.

Versus Gmail web: faster, vim-modal, AI features that work over private inboxes, image-blocking by default, real keyboard navigation including hint mode for links.

## Platform Decision

In: macOS (v1), iOS (v2), Linux (roadmap). Out: Windows, Android.

Mac-first because (a) the audience overlap with macOS is high, (b) Swift + WebKit is the cleanest native stack, (c) Mac is the natural "home agent" machine for many users. iOS follows once the Go core is solid and the data-layer design has shaken out on Mac. Linux ships when bandwidth allows; not a v1 commitment.

Android is dropped for the same reason it's dropped from Ro-Browse: WebView on Android is Blink/Chromium, and we want WebKit parity. Email rendering quirks across engines matter for a product where rendered HTML is the surface.

## Why WebKit-Native (not Electron, Capacitor, or Tauri)

Electron is out because keyboard-first speed is the product, and Electron's input latency and memory behavior with thousands of cached emails are not where they need to be. Superhuman's macOS app is Electron and people notice.

Capacitor is out because it forces engine divergence across platforms (WKWebView on iOS, Blink on Android) and because the chrome around the email body — message list, command palette, sidebar, settings — benefits from being native. Better gesture handling, iOS share sheet integration, memory behavior with large message lists, push notification entitlements.

Tauri is closer — uses WKWebView on Apple, WebKitGTK on Linux. But the native idioms still matter: list virtualization at 50k+ rows, drag-and-drop, system keyboard handling, push entitlements. Tauri makes these all harder than they need to be.

Native shells with native UI per platform, sharing a Go core for everything that doesn't touch UI.

## Stack

- **macOS (v1)**: Swift + SwiftUI for the chrome (sidebar, message list, command palette, settings). WKWebView for rendering email body HTML, sandboxed with strict CSP. AppKit fallback (`NSTableView` via `NSViewRepresentable`) where SwiftUI's `List` chokes — large message lists with custom keyboard handling.
- **iOS (v2)**: Swift + SwiftUI + WKWebView. UI diverges from macOS (different navigation paradigm, gesture model) but data layer is identical via shared Go core.
- **Linux (roadmap)**: Rust + GTK4 + libadwaita + WebKitGTK via `gtk4-rs` and `relm4`. Better GTK4 bindings than Go has, and clean async story. Imports the Go core via cgo or via a thin sidecar process speaking the same protocol.
- **Shared core (Go)**: tsnet wrapper, Gmail API client, sync protocol, ncruces SQLite + sqlite-vec, embedding clients, license verification, CRDT engine. Compiled via `gomobile bind` to xcframework for iOS/macOS, native binary for Linux client and home agent.
- **Vim engine**: TypeScript (strictly, no plain JS), compiled to a single JS bundle. Injected into the WKWebView on every platform. Shared between Ro-Email and Ro-Browse.
- **Stil styling and components**: TypeScript token definitions and CSS primitives in `stil`; SwiftUI components from `stil-swift` providing both visual primitives and the app-shell layer (sidebar, command palette, AI chat sidebar, cheat sheet, settings panel) — Ro-Email and Ro-Browse share these wholesale; only the main content view differs. Token JSON consumed at build time. No JS at runtime in the styling layer; just CSS plus the framework-specific component code.
- **Home agent**: Go binary using tsnet directly. Embeds Ollama proxy, vector store (ncruces sqlite + sqlite-vec), CRDT sync hub, optional Gmail Pub/Sub listener for push origination.
- **License**: Ed25519 signed tokens, offline-verifiable.
- **Sync state**: append-only operation log with vector clocks and last-write-wins per field. Pure Go. Email metadata doesn't need a general-purpose CRDT (Yjs / Automerge); it's roughly 500 lines of Go versus dragging in a heavy dep with CGO concerns. Ro-Browse can keep its real CRDT for tabs and rich-text bookmarks; Ro-Email doesn't need it.

## Repo Structure

Hylla monorepo and siblings:

```
hylla/
├── ro-email/                Apache 2.0, this product
│   ├── macos/               Swift + WebKit
│   ├── ios/                 Swift + WKWebView (v2)
│   ├── linux/               Rust + GTK4 + WebKitGTK (roadmap)
│   ├── home-agent/          Go binary, Ro-Email-specific entry
│   └── docs/
├── ro-shared/               Apache 2.0, separate repo
│   ├── llm/                 fork of charmbracelet/fantasy w/ embeddings
│   ├── tsnet/               tsnet wrapper, dial logic
│   ├── crdt/                sync engine, schemas
│   ├── license-client/      verification + magic-link flow
│   ├── storage/             ncruces sqlite + sqlite-vec helpers
│   ├── gmail/               Gmail API client + modifier pattern
│   └── chrome-bridge/       WKScriptMessageHandler protocol defs
├── ro-vim/                  Apache 2.0, separate repo
│   └── …                    TypeScript vim engine bundle
├── stil/                    Apache 2.0, separate repo
│                            CSS primitives + tokens (TS) + bindings (TS) + JSON exports + playground
├── stil-solid/              Apache 2.0, separate repo
│                            Astro-first components, Solid for islands, binding dispatch
├── stil-swift/              Apache 2.0, separate repo
│                            SwiftUI primitives + shell + binding dispatch, consumes Stil JSON
├── lykta/                   Apache 2.0, separate repo
│                            Go TUI adapter (Charm v2 + tokens + bindings + components)
├── hylla-brand/             Apache 2.0, separate repo
│                            Static brand assets (logos, fonts, voice/tone, Figma reference)
├── hylla-decks/             Apache 2.0, separate repo (Slidev pitch deck templates)
├── hylla-emails/            Apache 2.0, separate repo (JSX-Email templates, used by license-server)
├── hylla-pdfs/              Apache 2.0, separate repo (Typst report templates)
├── ro-browse/               GPL 3.0 (forced by Nook fork), separate repo
└── license-server/          Apache 2.0, shared with Tillsyn
```

Both `ro-email` and `ro-browse` import from `ro-shared`, `ro-vim`, and `stil`. Engineering discipline: shared code originates in `ro-shared`, `ro-vim`, `stil`, or `ro-email`, never in `ro-browse`. Anything in `ro-browse` is GPL 3.0 forever; anything in the other repos stays Apache.

## Distribution & Licensing

- **License**: Apache 2.0
- **Source**: all client and home-agent code public
- **Sync feature**: gated by signed license token in official builds (build flag stubs out the check in source builds)
- **Build-from-source**: anyone can compile and use sync without paying — by design
- **Pay-for-convenience**: nominal fee covers official signed/notarized binaries, App Store distribution, ongoing maintenance

Aseprite / Ardour model — open code, paid binaries.

### Distribution split

- **macOS / Linux desktop**: paid up-front download from hylla.io. Sparkle-style
  auto-update. Aseprite/Ardour model in its purest form.
- **iOS (App Store)**: free download. Free baseline functionality (Gmail OAuth,
  read / send / archive, vim navigation) so Apple Guideline 3.1.3(a) is
  satisfied. **Mobile sync is the paid feature**, unlocked by activating a
  Hylla account license token after the user pays via Stripe on hylla.io.
  No payment UI inside the iOS app — no "Upgrade" button, no in-app links to
  Stripe Checkout. Activation happens via Universal Link magic-link or
  pasted activation code; see `apple-developer-enrollment.md` for the full
  Apple anti-steering compliance pattern.

The iOS App Store version is **distributed free**; revenue flows through
Stripe on the web, never through Apple's payment system. Hylla, Inc. pays
only the $99/yr Apple Developer Program membership for code signing,
notarization, and App Store distribution rights.

## License Compatibility with Ro-Browse

Ro-Browse must be GPL 3.0 because it forks GPL'd Nook. Ro-Email is a separate program and stays Apache 2.0. They share Apache-licensed dependencies (`ro-shared`, `ro-vim`, `stil`) and MIT dependencies (fantasy, ncruces). Both Apache → GPL and MIT → GPL are one-way compatible: permissively licensed code can be imported into a GPL program without changing either license.

The discipline that keeps Ro-Email clean: never originate shared code inside `ro-browse`. Anything written in the GPL repo cannot migrate out. If a problem solved in Ro-Browse is also useful for Ro-Email, stop, move it to `ro-shared`, then import. This is mostly habit, not technical, but it's the rule.

## Shared Visual Language: Stil

Stil is the design system shared across all Hylla products. Distributed as four separate repos coordinated by a single JSON token contract:

- **stil** — pure CSS primitives + design tokens + build script (emits CSS custom properties and JSON) + browser-based playground site for visual development
- **stil-solid** — Astro-first components with Solid for interactive islands; consumed by Hylla websites, Tillsyn Electron, Hylla Electron, Hylla hosted web.
- **stil-swift** — SwiftUI components (primitives + app shell), consumed by Ro-Email and Ro-Browse on Mac/iOS
- **lykta** — Go TUI adapter (tokens + components on bubbletea+lipgloss), consumed by Tillsyn TUI and future Hylla TUI
- **stil-rust** — future, for Linux Ro client

Each ecosystem has its own publishing conventions and tooling, so adapters live in separate repos. The contract is `tokens.json`, emitted by `stil` and consumed by every adapter at its own build time. Drift becomes a build error. Workspace linking gives live propagation in dev; Renovate auto-PRs handle production version bumps.

For full architecture, build pipeline, playground details, and adapter-specific notes, see `stil-project.md` and `lykta-project.md`. Ro-Email-specific notes:

- **Native chrome** (sidebar, message list, command palette, AI chat sidebar, cheat sheet, settings) comes from `stil-swift` shell components. Ro-Browse uses the same components — only the main content view differs (rendered email vs. rendered web page).
- **Visual primitives** (buttons, inputs, dialogs, banners — including the "images blocked" banner per email) come from `stil-swift` primitives.
- **WebView surfaces** (any chrome we inject into the email-body WebView) load `stil`'s core CSS directly. Same CSS that runs on the website.
- **Email body itself** is not styled by Stil. Email content uses its own CSS, sandboxed by our CSP. Stil only touches the chrome around the content.

## Tailscale Model: User Owns Everything

Same as Ro-Browse. The user is Tailscale's customer, not Hylla. They have their own Tailscale account (free Personal plan covers their use case — up to 6 users on a tailnet, unlimited devices). Ro-Email is an Integration in Tailscale's terminology. Hylla charges users for official Ro-Email builds; Tailscale provides the network layer for free.

### Two-Tier Credential Model

Only one device — the user's choice of "primary" — holds the long-lived OAuth client credential. Other devices hold only their own tsnet identity.

- **Primary device**: OAuth client credential, encrypted in OS secure storage (Keychain on macOS/iOS, libsecret on Linux). Can mint auth keys for new devices.
- **Secondary devices**: Only their tsnet WireGuard state. Cannot add more devices. If compromised, blast radius is limited to that device.

### Adding Devices

Combined-QR pairing (recommended): primary mints a short-lived single-use auth key via the Tailscale API, encodes it with the license token in one QR, new device scans, joins tailnet, persists tsnet state. ~10 seconds.

Manual paste fallback for first device or remote machines.

### "Login to Hylla" — There Isn't One

Ro-Email has no account system on Hylla servers. No passwords. No SSO integration. Identity comes from the tailnet itself. Each device install is local; devices discover and sync with each other over the user's tailnet.

The only piece of user data Hylla ever touches is email at Stripe checkout — for receipt and license delivery. Received via webhook; no password.

## Email Architecture

### Gmail as Source of Truth

Each device authenticates with Google via OAuth and talks directly to the Gmail API. No Hylla server in the email path. Each device syncs independently; Gmail is the source of truth for messages.

What lives where:
- **On Google**: raw emails, threads, labels (the standard Gmail data model)
- **On each device locally**: SQLite cache of emails (via ncruces, no CGO), used for instant display
- **On the home agent**: vector store of embeddings, CRDT sync hub, optional image proxy
- **Synced via CRDT**: read state mirrors, snooze times, custom split-inbox config, snippets, trusted-sender list, AI chat history, vim-mode preferences, embedding model + version

### Modifier Pattern

Borrowed from Superhuman's published architecture. When the user archives or stars, the local cache updates instantly and an async API call queues to Gmail. If offline, the queue waits. Operations are idempotent; retry safely.

Two phases per action:
- `modify(state) → state` — pure function, applies locally, instant
- `persist() → Promise` — async, idempotent, retries on failure, can roll back if it fails permanently

This is what gives the 100ms feel even on flaky connections.

### State on Gmail Labels Where Possible

Read/unread, archived, snoozed, custom splits — implemented as Gmail labels where the semantics fit. Gmail's labels sync across devices for free, so we get cross-device state mirroring without putting it in our own CRDT.

Where label-based representation is awkward (e.g., snooze-until timestamps, snippet bodies), the CRDT carries it.

### Local Storage

ncruces/go-sqlite3 — pure Go WASM SQLite, no CGO. Critical for clean gomobile builds. sqlite-vec for the vector index on the home agent. Each client device only uses sqlite for the email cache; vectors live on the home agent.

## Sync Architecture (Hub-and-Spoke with Mesh Fallback)

### When a Home Agent Exists (Recommended)

Topology mirrors Ro-Browse: all devices push to and pull from the home agent. CRDT operations from each device flow through the hub; new devices catch up from log + snapshots.

What syncs through the hub:
- Read state, snoozes, archives (mirrored to Gmail labels for cross-device fidelity)
- Custom config: split inbox rules, snippets, vim preferences, trusted senders
- AI chat history
- Embedding watermark (the timestamp from which embeddings have been generated)

The home agent additionally holds the vector index — devices query it but don't replicate it.

### When No Home Agent Exists

Realistically, some users won't have an always-on machine. Graceful fallback:

- Each device syncs Gmail directly, same as before
- CRDT deltas sync peer-to-peer when both devices are awake on the tailnet (Tailscale supports direct device-to-device connections)
- Embeddings generated on-device via the user's chosen API (OpenAI, Voyage, Cohere, Mistral, Ollama Cloud) and synced via CRDT alongside other state
- Same embedding model required across all generation points; model name + version baked into the vector store header
- "Wait for laptop" pattern works: mobile generates, queues delta in tsnet send buffer, laptop merges when it comes online

### Connection Protocol

Each device opens a long-lived WebSocket to the home agent over tsnet on app foreground. Reconnect on wake / network change with exponential backoff. Heartbeats every ~30 seconds. Messages framed as length-prefixed CRDT update deltas.

### Catch-Up Protocol for New Device

1. New device joins tailnet (via QR pairing) and connects to home agent
2. New device says: "I'm at state-vector ∅" (or last-known if reconnecting)
3. Home agent sends current snapshot + all updates since
4. New device applies, now in sync
5. Switches to live delta streaming

## Image Privacy & Tracking Defense

### Block by Default

Tracking pixels exist because email clients fetch remote images on render. Block all remote resources (`img-src`, `media-src`, `style-src`, web fonts, `<link rel=prefetch>`, `<video poster>`) via Content Security Policy injected into the rendered email HTML. Per-message banner: "Images blocked. [Load images] [Always trust sender]." Trusted-sender state lives in the CRDT, syncs across devices.

CSP catches everything in one rule, which is why this beats trying to identify just trackers. Filtering by image dimensions (1×1, 2×2) is unreliable — trackers moved to legitimate-looking images years ago, and the unique-URL-per-recipient is the actual mechanism.

### Outbound Tracking — We Don't Ship It

No tracking pixels in sent mail. Ever. This is positioning, not omission. Privacy-minded users are the audience; sales-rep tracking is the business they came to escape. Sales reps who want outbound tracking can use Ro-Email for triage and pair with a dedicated tracking tool for sends. Many already run two tools.

### Home Agent Image Proxy (Optional, Trusted Senders)

For senders the user has marked trusted, route their images through the home agent with prefetch-on-arrival. The home agent fetches images when an email lands in the user's inbox, not when the user opens it. This destroys the timing signal a tracker is trying to capture. The home IP is still revealed (one IP per household, not Apple's CDN pool), but device-level fingerprinting and read-timing are gone.

For users without a home agent, trusted senders just load directly from the device — same trade Gmail's image proxy already makes.

## Vim Experience

Modal interaction is the default, not a setting. Visitor-friendly escape via `:set nokeybindings` (or similar) for the moments when default-on is wrong.

The keyboard binding configuration comes from `stil/bindings/` — the comprehensive vim baseline shared across all Hylla products. Ro-Email extends the Stil defaults with email-specific bindings (snooze, label, mute, etc.) but the core vim vocabulary (j/k navigation, modes, yank, command palette, etc.) is identical to Tillsyn, Hylla, Ro-Browse, and the Hylla websites. Users get one keyboard vocabulary across the whole product family. Per-app overrides are supported via user config; see `stil-project.md` for the full bindings model.

### Inbox-Level Bindings

Pulled from Stil defaults, extended with email-specific commands:

- `j/k` — next/prev message (Stil default)
- `gg/G` — top/bottom of inbox (Stil default)
- `dd` — archive (Ro-Email semantics for the Stil `destroy` action), `x` — delete, `u` — undo
- `/` — search, `n/N` — next/prev result (Stil default)
- `:snooze 3d`, `:label work`, `:mute`, `:archive` — Ro-Email-specific commands registered with the Stil command palette
- `v/V` — visual mode for multi-select; `dd` archives the selection
- Leader key (`Space`) for split inbox switching
- `Ctrl+W h/j/k/l` — pane navigation (Stil default)

### Content-Level Bindings (Inside the Rendered Email)

The content-level vim engine is `ro-vim` — a TypeScript bundle injected into WKWebView. It treats the rendered DOM as the surface, never the source HTML. `window.getSelection()` returns visible text; the engine walks the DOM for blocks and hints.

ro-vim consumes `stil/bindings` so the keys for content-level scrolling match the keys for app-level navigation. Same `j/k`, same `Ctrl+d/u`, same `y` for yank — the only difference is what gets navigated (DOM scroll vs. message list scroll).

- `j/k` — line up/down via `window.scrollBy()`
- `Ctrl+d/u` — half-page, `Ctrl+f/b` — full-page, `gg/G` — top/bottom
- `i` — insert mode (compose / reply field), `Esc` — back to normal
- `Tab / Shift-Tab` — Swift handles this at panel boundaries; the JS engine surrenders focus

### Visual Block Mode (V)

Walks the DOM for semantic blocks: `<p>, <li>, <h1-6>, <blockquote>, <pre>, <td>`, and `<div>` elements with substantive text. Each block is a selectable unit.

- `V` enters block-visual; current block highlights
- `j/k` extends selection to next/prev block
- `y` yanks `selection.toString()` to clipboard via `navigator.clipboard.writeText()` (visible text, not HTML markup)
- `Ctrl+v` enters block-add mode for non-contiguous selection: toggle blocks individually, then yank all together

### Hint Mode (f / F)

Walks the DOM for clickable elements (`a[href], button, [onclick], [role=button], input, [tabindex]:not([tabindex="-1"])`), filters to viewport-visible, overlays small absolutely-positioned hint badges with two-letter codes. User types the code; JS dispatches a click event.

- `f` — activate, click in current view
- `F` — activate, open in new tab/window

### `:ask` Command (AI from Selection)

User selects text in the email (or page in Ro-Browse), runs `:ask`. JS captures `window.getSelection().toString()`, the URL/sender, the page or email title, and the parent block of the selection for context expansion. Sends `WKScriptMessage` to Swift with a structured payload. Swift opens the chat sidebar (desktop) or sheet (mobile) and applies the user's configurable template.

Default template:

```
Source: {url_or_sender} ({title})
Context excerpt:
"""
{selection}
"""

{user_prompt}
```

Template stored in user settings, synced via CRDT.

### Shared Implementation

The vim engine lives in `ro-vim` (Apache 2.0, separate repo). Single TypeScript codebase, compiled to a single JS bundle. Both Ro-Email and Ro-Browse inject the same bundle. ro-vim consumes `stil/bindings` for keyboard configuration so content-level keys match app-level keys. Vimium and Tridactyl have done DOM-vim work before — well-trodden territory.

Communication: JS → Swift via `WKScriptMessageHandler`, Swift → JS via `evaluateJavaScript`. The bridge protocol lives in `ro-shared/chrome-bridge/`.

The app-level bindings (inbox navigation, command palette, AI sidebar, etc.) live in `stil-swift` shell components, which consume `stil/bindings` directly via the auto-generated Swift constants. So both surfaces (content-level via ro-vim, app-level via stil-swift) read from the same source of truth.

## AI Features

### Provider-Agnostic via Fantasy

Built on a fork of `charmbracelet/fantasy` with embeddings support added. Fantasy is MIT-licensed, actively maintained, and abstracts over OpenAI, Anthropic, Google, OpenRouter, Azure, Bedrock, and an OpenAI-compatible generic layer. The fork adds an embeddings interface with the same provider-agnostic shape.

Two independent settings, each chosen from the same provider list:
- **Chat model** — for "Ask AI", drafting, summarization, the `:ask` command
- **Embedding model** — for semantic search index

These are independent because Ollama Cloud's hosted catalog focuses on large chat models and doesn't host embedding models (they're small enough to run locally so Ollama hasn't bothered). A user might pick "Ollama Cloud for chat, Voyage for embeddings, local Ollama on home agent for both." Settings carry across.

### Authentication Shape

For cloud providers, direct HTTPS API with bearer token. No daemon required. Same code path for OpenAI, Anthropic, Voyage, Cohere, Mistral, Ollama Cloud — different base URLs and authentication shape only.

For local Ollama on the home agent, dial via tsnet to the home machine on `:11434`, same as Ro-Browse does.

### Embedding Pipeline

ncruces sqlite + sqlite-vec on the home agent. Watermark-based: embed from a user-chosen point forward; pre-watermark email falls through to Gmail's keyword search via the API (the `q=` parameter). Avoids embedding a 20-year inbox unless the user explicitly opts in to backfill.

Vector store header includes embedding model name and version. Devices that want to embed must use the same model. If the user changes models, re-embed in the background and atomically swap.

### Search Strategy

Hybrid:
- **Within the embedded window**: home agent serves semantic search over the vector index; client receives ranked email IDs and pulls the messages from local cache
- **Outside the embedded window**: client falls through to Gmail's `q=` keyword search via the API
- **Result merging**: client-side, deduplicated, ranked by relevance + recency

User never thinks about which path they hit. UI surfaces "older results from keyword search" as a soft separator.

### Embedding Generation Strategy

- **Home agent present (recommended)**: home agent owns the index. Generates embeddings on its own time (or via API, if the user picked a cloud provider). Devices send query strings to the home agent, which embeds and returns ranked IDs. Phones never embed.
- **No home agent (graceful)**: each device generates embeddings via the user's chosen provider's API and writes to its local sqlite-vec. CRDT syncs vectors between devices. Same model required across all generation points.

### Ask AI / Chat with Email

Sidebar (desktop) or full-screen sheet (mobile). Tools available to the model:
- Search inbox (semantic + keyword)
- Fetch a specific thread by ID
- Draft a reply to a specific message
- Apply labels, snooze, archive
- Read calendar context (if the user opts in)

Provider configurable: Ollama Cloud, Anthropic, OpenAI, Voyage, Mistral, local Ollama via home agent, etc. Model strings stored in settings, synced via CRDT.

## Push Notifications

Apple APNS and Android FCM both require a server endpoint to originate pushes. The clean approach: the user's home agent subscribes to Gmail Pub/Sub on the user's behalf, then originates pushes directly to the user's devices using their own device tokens.

Each user's home agent is its own push origin. Apple's APNS requires a developer cert tied to your app bundle, so the cert is bundled with the home agent binary. Slightly weird, but matches the "user runs their own infra" ethos and means no Hylla server in the push path.

Users without a home agent get degraded notification behavior: poll-based on app foreground only, no real-time push. Trade is reasonable for the "no always-on machine" segment.

## Mobile Background Behavior

iOS suspends Ro-Email and its embedded tsnet node when backgrounded. Home → phone push doesn't work in that state. APNs wakes the app briefly, which lets it reconnect to tsnet and sync. For "open app, see synced state" this is fine.

## Network Model (Client)

Three distinct paths. tsnet is per-app, not a system VPN.

1. **Sync traffic** (CRDT deltas, embedding queries) → tsnet → home agent → fan-out to other devices
2. **AI calls** — depends on user choice:
   - Cloud provider (OpenAI, Anthropic, Voyage, etc.) → straight out via URLSession with the user's API key
   - Home Ollama → tsnet → user's home machine on `:11434`
3. **Gmail API** → straight out via URLSession; not on the tailnet
4. **License/revocation checks** → Hylla license server, the only requests touching Hylla infrastructure. Daily/weekly cadence; no real-time chatter.

## Build Notes

- **Language policy**: Go for the shared core and home agent. Swift for native macOS/iOS chrome. Rust for Linux client (roadmap). TypeScript with strict mode for any code that runs in a JS runtime — the vim engine, Stil's token definitions, the Stil SolidJS adapter. **No plain JavaScript anywhere**; strong typing is non-negotiable.
- **gomobile compile**: `gomobile bind -target=ios ./ro-shared` → .xcframework
- Swift wraps the framework; URLSession for Gmail API and cloud AI providers, tsnet-backed client for sync and home Ollama, license-server client for entitlements
- WebView only ever sees rendered email HTML; sync state is fetched by Swift and exposed to the WebView via `WKScriptMessageHandler` or a local data layer
- Embed the license-verification public key at build time
- Source-buildable variant has the license check stubbed out (build flag)
- `ro-vim` TypeScript bundle compiled and embedded in the Swift app at build time

## ToS-Aligned Messaging

Same transparency principle as Ro-Browse:

- ✓ "Powered by Tailscale" — descriptive use of the wordmark
- ✓ "Requires a free Tailscale account" — accurate and unambiguous
- ✗ "Includes Tailscale" — reads as bundled resale, avoid
- ✗ "Built-in private networking" without naming Tailscale — opaque, conflicts with transparency

## License Server Integration

Shared with Tillsyn and Ro-Browse. See `license-server.md` for full details. Ro-Email-specific notes:

- Ro-Email app embeds the license-server public key at build time
- License token payload includes `"product": "ro-email"`; rejected if mismatched
- Stripe Checkout flow uses Ro-Email's specific Stripe product ID
- Magic-link emails use Ro-Email branding

## Claude Code / Development Environment

Recommended plugins for working on this codebase:

- **Swift LSP**: `claude plugins install swift-lsp@claude-plugins-official` for SourceKit-LSP integration. (Note: there's a known bug from January 2026 where the official plugin sometimes doesn't expose tools correctly. If broken, fall back to `cclsp` configured with sourcekit-lsp.)
- **Go LSP**: `gopls` via the equivalent official plugin or via `cclsp`
- **Documentation MCP**: Context7 for up-to-date Apple framework docs (WKWebView, AppKit, SwiftUI), Tailscale tsnet docs, ncruces docs, fantasy docs

## V1 Build Sequence (Mac First)

0. **Stil + adapters** — design system first, before any product work. `stil` (tokens, CSS, JSON export), then `stil-solid` (Astro primitives + Solid islands, scaffolded fresh from the same setup as `stil/main`) and `stil-swift` (SwiftUI primitives + shell components). Each its own repo. This is shared infrastructure across all four Hylla products and pays back the time investment many times over. See `stil-project.md`.
1. **Mac client + Gmail API + local SQLite cache** — fast email, no AI yet. Chrome assembled from `stil-swift` shell components, styled via `stil-swift` primitives.
2. **CSP-based image blocking + trusted-sender list** — privacy default in place
3. **Vim mode (basic)** — inbox bindings, content scrolling, hint mode. `ro-vim` TS bundle wired into both Ro-Email Mac and Ro-Browse Mac.
4. **Modifier-pattern action layer** — archive, snooze, label, reply with instant-feel + queued persist
5. **CRDT sync with home agent** — settings, snoozes, custom splits, trusted senders
6. **Embedding pipeline (one provider — Voyage `voyage-3` for retrieval quality)** — watermarked, hybrid with Gmail keyword search
7. **Ask AI + `:ask` command (one provider — Anthropic or Ollama Cloud)** — sidebar UI from `stil-swift` shell components, tool-calling, configurable templates
8. **Home agent v1** — full feature set: sync hub, vector index, image proxy, push origin
9. **iOS port** — shared Go core, native Swift UI per platform, same Stil components
10. **Linux** — Rust + GTK4 + WebKitGTK, with `stil-rust` adapter (roadmap, separate repo)

## Out of Scope (v1)

- Outbound tracking pixels and read receipts (positioning feature, not regression)
- Team features: shared drafts, comments, assignments
- Calendar integration beyond opt-in read-only context for AI
- Outlook / Microsoft 365 (Gmail only for v1; could follow later)
- Windows
- Android (could follow if explicitly requested by enough users)

## One-Line Architecture

Swift native shell → SwiftUI chrome assembled from `stil-swift` shell components (sidebar, command palette, AI chat, cheat sheet, settings — shared with Ro-Browse) and styled via `stil-swift` primitives (tokens + visual atoms from the Stil design system, shared across all Hylla products) → WKWebView for email body rendering with strict CSP → ro-vim TypeScript bundle injected for vim-modal interaction → Gmail API directly over URLSession for email → ncruces sqlite cache locally on each device → tsnet (gomobile) joins user's own tailnet → user's home agent (CRDT sync hub + vector index via sqlite-vec + image proxy + push origin + optional Ollama proxy) → fan-out to all user devices over their tailnet → AI calls via fantasy fork to user-chosen provider (cloud bearer token or home Ollama over tsnet). Hylla license server issues signed Ed25519 tokens after Stripe payment; verified offline. Apache 2.0 open source; pay only for official builds.
