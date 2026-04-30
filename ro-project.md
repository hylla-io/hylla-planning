# Ro — WebKit Browser

A native browser app with engine parity across desktop and mobile, plus secure sync and remote Ollama/tmux access through Tailscale. Maintained by Hylla, Inc. **Apache 2.0 open source. Local-first, user-owned: the user has their own Tailscale account, no user data on Hylla servers.** Sync is a paid feature in official builds; anyone can build from source.

---

## Platform Decision

**In:** macOS, Linux, iOS — all WebKit-native.
**Out:** Windows (no maintained WebKit port since Apple dropped Safari for Windows in 2012), Android (WebView is Blink/Chromium, not WebKit; porting real WebKit is impractical).

Single rendering engine across every supported platform — for a browser, engine quirks *are* the product surface.

## Why WebKit-Native on iOS (not Capacitor)

Capacitor would force divergence: WKWebView on iOS but Blink on Android. Two engines = two sets of CSS edge cases, JS behaviors, devtools, security models, injection APIs. For a browser this is exactly the wrong tradeoff.

The Capacitor "share your web UI code" advantage is also weak for a browser specifically: the chrome (tabs, address bar, settings) is a thin native shell around a WebView, and benefits from being native anyway — better gesture handling, iOS tab switcher integration, memory behavior with many tabs, Handoff/Universal Links.

## Stack

- **Desktop (macOS):** Swift + WebKit
- **Desktop (Linux):** WebKitGTK or WPE WebKit
- **iOS:** Swift + WKWebView
- **Tunnel:** tsnet (Go), compiled via gomobile to an `.xcframework` for iOS
- **Home agent:** small Go binary using tsnet directly
- **Sync state:** CRDT (Yjs or Automerge), event log + snapshots
- **Terminal UI:** xterm.js (TypeScript, compiled to JS)
- **License:** Ed25519 signed tokens, offline-verifiable

## Repo Structure

`ro` monorepo:

```
ro/                                (Apache 2.0, public, owned by Hylla, Inc.)
├── ios/                  Swift + WKWebView app
├── macos/                Swift + WebKit app
├── linux/                WebKitGTK app
├── home-agent/           Go binary using tsnet
├── shared/               Go tsnet wrapper, protocol definitions, CRDT schemas
└── docs/
```

Related repos:

- `license-server` — shared with Tillsyn, separate Apache 2.0 repo (see license-server.md)
- `tillsyn` — sibling product, separate repo

The license server's release cadence and audience are different enough to justify its own repo. Coordination between client and server is just the embedded public key — one constant baked in at build time.

## Distribution & Licensing

- **License:** Apache 2.0
- **Source:** all client and home-agent code public
- **Sync feature:** gated by signed license token in *official* builds (build flag stubs out the check in source builds)
- **Build-from-source:** anyone can compile and use sync without paying — by design
- **Pay-for-convenience:** the nominal fee covers official signed/notarized binaries, App Store distribution, ongoing maintenance

Aseprite / Ardour model — open code, paid binaries.

### Distribution split

- **macOS / Linux desktop**: paid up-front download from hylla.io. Sparkle-style
  auto-update. Aseprite/Ardour model.
- **iOS (App Store)**: free download. Free baseline browsing so Apple
  Guideline 3.1.3(a) is satisfied. **Sync is the paid feature**, unlocked
  by activating a Hylla account license token after the user pays via
  Stripe on hylla.io. No payment UI inside the iOS app — no "Upgrade"
  button, no in-app links to Stripe Checkout. Activation via Universal
  Link magic-link or pasted activation code. See
  `apple-developer-enrollment.md` for the full Apple anti-steering
  compliance pattern.

The iOS App Store version is **distributed free**; revenue flows through
Stripe on the web, never through Apple's payment system.

## Tailscale Model: User Owns Everything

**The user is Tailscale's customer, not Hylla.** They have their own Tailscale account (free Personal plan covers their use case — up to 6 users on a tailnet, unlimited devices).

Ro is an **Integration** in Tailscale's terminology — explicitly defined and permitted in their ToS Section 1.5. Hylla charges users for *official Ro builds*; Tailscale provides the network layer for free. This keeps Ro firmly on the right side of ToS Section 2.3's reseller prohibition.

### Why no "Sign in with Tailscale" OAuth flow

Tailscale's OAuth uses the *client credentials* grant (machine-to-machine), not the *authorization code* grant. OAuth clients are owned by tailnets, not users — there's no public flow where the app requests delegated access via a click. The user creates a credential themselves and provides it to Ro once.

### First-time onboarding (~90 seconds)

1. Premium upgrade screen explains: "Sync uses Tailscale to create a direct, end-to-end encrypted connection between your devices. You'll need a free Tailscale account."
2. Buttons: "I have a Tailscale account" / "Sign up for Tailscale" (opens `login.tailscale.com/start`).
3. Inline instructions: "Go to admin console → Settings → Keys → Generate OAuth client with `auth_keys` write scope. Paste here."
4. Ro verifies the credential, displays "✓ Connected to your tailnet (name)."
5. Done.

## Two-Tier Credential Model

Only one device — the user's choice of "primary" — holds the long-lived OAuth client credential. Other devices hold only their own tsnet identity.

- **Primary device:** OAuth client credential, encrypted in OS secure storage (Keychain on macOS/iOS, libsecret on Linux). Can mint auth keys for new devices.
- **Secondary devices:** Only their tsnet WireGuard state. Cannot add more devices. If compromised, blast radius is limited to that device.

## Adding Devices

**Combined-QR pairing (recommended):**

1. User taps "Add a device" on the primary device.
2. Ro calls Tailscale API with the stored OAuth credential to mint a single-use, short-lived (10-minute) auth key.
3. Encodes both the Tailscale auth key *and* the license token into one QR code.
4. User installs Ro on the new device, scans the QR.
5. New device joins tailnet using the auth key, stores the license, persists its own tsnet state. Auth key is consumed.

~10 seconds. No Tailscale admin console interaction. No license re-fetch. No re-paste.

**Manual paste (fallback):** for first device or remote machines that can't be physically scanned. User generates Tailscale credentials, fetches license from email link.

## "Login to Hylla" — There Isn't One

Ro has **no account system on Hylla servers**. No passwords. No SSO integration. Identity comes from the tailnet itself. Each device install is local; devices discover and sync with each other over the user's tailnet.

A "this is me" profile is just local data, optionally synced between the user's own devices via the tailnet. The Tailscale identity (email/SSO from signup) is the de-facto user ID, visible to Ro via the tsnet local API — but Hylla doesn't store it.

The only piece of user data Hylla ever touches is **email at Stripe checkout** — for receipt + license delivery. Received via webhook; no password.

## Sync Architecture (Hub-and-Spoke)

The tailnet gives you the *network* to reach all devices. Sync logic is separate.

**Topology:** all devices push to and pull from the home agent. Home is the always-online sync hub; mobile/laptop devices are spokes that sync when awake.

**Why hub-and-spoke vs. full mesh:** with N devices, a mesh has N² relationships, conflict resolution between every pair, and N² connections. Hub-and-spoke has N relationships, single source of truth, simple catch-up for new devices. Home is virtually always online (it's a desktop/server) so the hub assumption holds.

**State representation: CRDT (Yjs or Automerge)**

- Each device makes changes locally (new tab opened, bookmark added, history entry, terminal session resumed)
- CRDT operations are commutative and associative — order of merge doesn't matter
- Conflicts resolve deterministically without locks or central authority for ordering
- Offline edits on multiple devices merge correctly when they reconnect

**Connection protocol**

- Each device opens a long-lived WebSocket to the home agent over tsnet on app foreground
- Reconnect on wake / network change with exponential backoff
- Heartbeats every ~30 seconds; reconnect on missed heartbeat
- Messages framed as length-prefixed CRDT update deltas

**Home agent storage**

- Append-only event log of all CRDT updates
- Periodic snapshots for fast new-device catch-up (e.g., daily compaction)
- Per-device vector clock / state-vector to know what each device has seen

**Catch-up protocol for new device**

1. New device joins tailnet (via QR pairing) and connects to home agent
2. New device says: "I'm at state-vector ∅" (or last-known if reconnecting)
3. Home agent sends current snapshot + all updates since
4. New device applies, now in sync
5. Switches to live delta streaming

**Fan-out is the home agent's job, not the client's**

Don't push from one device to all others. The mobile device sends one CRDT delta to home; home stores it in the log and forwards to other connected devices. If a device is offline, it catches up from the log on next connect. Each client only ever talks to home — N connections total, not N².

**Caveat:** if the home agent is offline, two mobile devices won't sync until home is back. For 99% of users this is fine because home is always on. Peer-to-peer fallback (mesh topology) is a future enhancement, not v1.

## Network Model (Client)

Three distinct paths. tsnet is per-app, not a system VPN.

1. **Sync traffic** (tabs, bookmarks, history) → tsnet → home agent → fan-out to other devices
2. **LLM calls to home Ollama** → tsnet → user's home machine on `:11434`
3. **Everything else** — LLM API calls to public providers, normal web browsing — straight out via `URLSession`. No tunnel.

License/revocation checks go to the Hylla license server — the only requests touching Hylla infrastructure. Daily/weekly cadence; no real-time chatter.

WKWebView page loads use the system network by default; nothing extra needed to keep general browsing off the tailnet.

### DERP fallback

Tailscale uses DERP relay servers when direct WireGuard connection fails (~5–15% of sessions). Traffic remains E2E encrypted. The user's tailnet uses Tailscale's DERP unless they self-host.

## Sending Page Content to Home Ollama

If the user wants to query Ollama about the current page:

1. WebView surfaces page content to Swift via `WKScriptMessageHandler`
2. Swift dials home over tsnet, sends prompt + content
3. Response comes back, Swift injects into the WebView

## Terminal Access (tmux)

Architecture: Swift app → WKWebView → xterm.js → WebSocket over tsnet → PTY server on home → `tmux attach` (or `tmux new -A -s main`) → shell.

WebKit can't open a PTY directly (sandboxed). The home agent spawns the shell via `node-pty`, Go's `creack/pty`, or similar, and pipes I/O over WebSocket. Persistent tmux sessions survive mobile reconnects.

## Mobile Background Behavior

iOS suspends Ro and its embedded tsnet node when backgrounded. Home → phone push doesn't work in that state. For "open app, see synced state" this is fine. For background notifications wake via APNs, then reconnect.

## Build Notes

- gomobile compile: `gomobile bind -target=ios ./tsnet-wrapper` → `.xcframework`
- Swift wraps the framework: `URLSession` for the open web, tsnet-backed client for sync + Ollama, license-server client for entitlements
- WebView only ever sees the open web; sync state is fetched by Swift, exposed to the WebView via `WKScriptMessageHandler` or a local data layer
- Embed the license-verification public key at build time
- Source-buildable variant has the license check stubbed out (build flag)

## ToS-Aligned Messaging

Transparency principle is also legal protection. Suggested copy:

- "Powered by Tailscale" — fine, descriptive use of the wordmark
- "Requires a free Tailscale account" — accurate and unambiguous
- ❌ "Includes Tailscale" — reads as bundled resale, avoid
- ❌ "Built-in private networking" without naming Tailscale — opaque, conflicts with transparency *and* muddies the integration relationship

## License Server Integration

License server is a separate repo (`license-server`, shared with Tillsyn). See `license-server.md` for full details. Ro-specific notes:

- Ro app embeds the license-server public key at build time
- License token payload includes `"product": "ro"`; Ro rejects tokens with other product values
- Stripe Checkout flow uses Ro's specific Stripe product ID
- Magic-link emails use Ro branding

## One-Line Architecture

Swift native shell → WKWebView for rendering → xterm.js for terminal UI → tsnet (gomobile) joins user's own tailnet → user's home agent (CRDT sync hub + tmux + Ollama proxy) → fan-out to all user devices over their tailnet. Hylla license server issues signed Ed25519 tokens after Stripe payment; verified offline. Apache 2.0 open source; pay only for official builds.
