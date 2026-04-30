# License Server (Hylla, Inc.)

A tiny, stateless server that issues offline-verifiable licenses to Hylla's products after Stripe payment. Shared infrastructure for both Ro and Tillsyn (and any future Hylla products). Apache 2.0 open source, separate repo from the products it serves.

---

## Purpose

Sole job: take a Stripe payment, hand back a signed license token. Optionally serve a revocation list. That's it. No user accounts, no sessions, no sync data, no PII beyond email. The crypto is offline-verifiable so the products don't need to phone home on every launch — they verify the signature locally with an embedded public key.

This server is the *only* Hylla-operated infrastructure component for either product. Users' actual data — their tabs, bookmarks, tasks, terminal sessions, team coordination — never touches Hylla servers.

## Repo

`license-server` — separate Apache 2.0 repo, owned by Hylla, Inc.

```
license-server/                    (Apache 2.0, public)
├── server/              Single-binary Go HTTP server (no CGO)
├── migrations/          SQL migrations
├── deploy/              Caddy config, systemd unit, Dockerfile (optional)
├── .env.example         Documents required environment variables
└── docs/
```

The server's release cadence and audience (operators) are different enough from the client products to justify its own repo. Coordination with the clients is just the embedded public key — one constant, baked in at client build time.

## License Model

Licenses are categorized by **product** and **kind**. The product determines which app accepts the license; the kind determines how it's interpreted (per-user vs. per-team).

### Products

- `ro` — Ro browser
- `tillsyn` — Tillsyn task manager

A license token's `product` field must match the app verifying it. A Tillsyn token can't unlock Ro features, even though they share the signing key, because the client checks the product field.

### Kinds

- `mobile` — bound to a user's Tailscale identity (`subject: "user:alice@example.com"`). Unlocks features for that user across their own devices.
- `team` — bound to a team ID (`subject: "team:xyz"`). Unlocks features for *the team*, regardless of how many members it has. Members verify the token without paying.

Currently used:

- **Ro** uses `mobile` kind only — for user mobile sync to the user's home machine
- **Tillsyn** uses both `mobile` (per-user mobile sync) and `team` (per-team team mesh sync)

### Why Two Kinds

Per-user licensing fits products where the value is "this person, across their devices" — Ro browser sync, Tillsyn personal mobile sync.

Per-team licensing fits products where the value is "this group's coordination" — Tillsyn teams. Charging each team member would create paywalls between collaborators, which is fatal for OSS adoption and adds friction even in commercial use. Charging the team creator once preserves zero-friction onboarding for everyone they invite.

### Token Payload Examples

Mobile license:

```json
{
  "id": "lic_abc",
  "product": "tillsyn",
  "kind": "mobile",
  "subject": "user:alice@example.com",
  "exp": 1893456000
}
```

Team license:

```json
{
  "id": "lic_def",
  "product": "tillsyn",
  "kind": "team",
  "subject": "team:proj-xyz",
  "exp": 1893456000,
  "issued_to": "stripe_customer_alice"
}
```

The `issued_to` field on team licenses identifies the billing party for ownership/transfer purposes; it isn't required for license verification.

### How Members Verify Team Licenses (Without Paying)

When a member's daemon connects to a team, it receives the team's signed license token as part of the team's CRDT bootstrap data. The member's daemon:

1. Verifies the signature against the embedded Hylla public key (offline)
2. Confirms `kind: "team"` and `subject` matches the team ID being synced
3. Checks `exp` is in the future
4. Optionally checks the weekly-polled revocation list
5. Unlocks team mesh sync for *that team only*

The member has no personal license. If the team license expires, members lose team sync but retain local snapshots; their personal Tillsyn keeps working.

## Why Open Source

The server is open source (Apache 2.0) for the same reasons as the clients:

- The clients are open source, so the license check is bypassable by anyone willing to build from source. Closing the server adds no protection against the threat that's already addressed by "anyone can build from source."
- Aligns with the transparency principle: "It isn't magic, it isn't proprietary, it is proven."
- Lets users self-host if they want (forks, internal corporate deployments, distrust of Hylla's hosted version)
- Closing it would only protect against the laziest possible bypass — not worth the contradiction

The economic model still works because the fee buys *convenience* (signed/notarized binaries, App Store distribution, ongoing maintenance), not *access to code*. Aseprite, Ardour, and historically Sublime Text prove this model works at meaningful scale.

## Stack Choices and Their Reasoning

The license server uses SQLite, Caddy, a single Go binary (no CGO), and Stripe. Each choice is deliberate; the ones most worth defending are documented here.

### Why SQLite (not Postgres)

The license server's workload is unusually small for a production backend. Concrete numbers at the 1M-licensed-entity scale:

- ~1.6 req/sec average for revocation polls (read-only, trivially cacheable; nearly all served bytes are effectively static)
- ~100 license issuances per day (writes are infrequent and bursty, not continuous)
- All queries are point reads by ID or simple appends — no JOINs, no aggregations, no analytical workload
- No real-time chatter; clients verify offline against the embedded public key and only contact the server for issuance and weekly revocation polls

For this workload, SQLite is the right choice, not a downgrade. It's faster than Postgres for point reads, eliminates an entire process and its operational surface, and ships as a library inside the binary. One process to monitor, one config file, one disk path. The simplicity is a feature, not a limitation.

The operational concerns commonly raised about SQLite in production are addressed:

- **Durability and disaster recovery:** Litestream provides continuous replication of the SQLite file to S3/B2 with sub-second granularity. Restore is `litestream restore` followed by a process start — measured in minutes.
- **Single point of failure:** the license server is *not* a critical-path service. Clients verify licenses offline against the embedded public key on every launch. The server is needed only for issuance and periodic revocation polls. A few minutes of downtime affects no end-user experience and no live workflows.
- **Concurrent writes:** SQLite serializes writes, but at ~100 writes/day, contention is non-existent.
- **Schema migrations:** trivial because the schema is three tables. The data access layer uses standard SQL with a backend-agnostic library, so a swap to Postgres is mechanical if ever needed.

SQLite is well-established in production at this kind of scale. Tailscale's control plane ran on SQLite for years. Many widely-used services ship the single-binary-plus-SQLite pattern (Miniflux, SourceHut, FreshRSS, others). The choice is boring in the good sense.

### When We Would Switch to Postgres

We're not religious about SQLite. Postgres becomes the right answer when:

- The license server needs to run in multiple regions for latency (not anticipated — verification is offline)
- A feature genuinely requires concurrent high-volume writes or analytical queries (not foreseeable for license issuance)
- Operational requirements demand multi-writer HA with automatic failover beyond what hot-standby plus Litestream provides

None of these apply at the foreseeable scale of either Hylla product. If they do later, the migration is an afternoon's work because the schema is small and the access layer is backend-agnostic.

### Why a Single Static Binary (Go)

- Deployable as a file, not a stack
- No runtime dependencies, no version drift, no language-runtime CVEs to patch separately
- Trivial cross-compilation for any target OS via standard `GOOS`/`GOARCH`
- Auditable and forkable as a single artifact, supporting the self-hosting story

We use Go for this server. Go's standard library covers HTTP, JSON, and crypto without third-party dependencies, and the deployment story (`go build` produces a single static binary for any target) is unmatched for small services.

### Why `modernc.org/sqlite` (Pure-Go SQLite Driver, No CGO)

The CGO-based `mattn/go-sqlite3` driver is faster but requires a C toolchain at build time, complicates cross-compilation, and reintroduces the very dependency-management problems Go's static binaries are meant to eliminate. `modernc.org/sqlite` is a pure-Go translation of SQLite (via ccgo) — slightly slower than the CGO version but completely irrelevant at this workload, and it preserves the "one binary, any platform, no toolchain" property that makes the whole stack story coherent.

This matters concretely: cross-compiling the license server for Linux from a Mac dev machine is a single `GOOS=linux GOARCH=amd64 go build` command. With CGO the same operation needs a Linux C cross-compiler installed and configured, which is exactly the kind of operational friction the rest of this design avoids.

### Why Caddy

- Automatic TLS via Let's Encrypt with no configuration ceremony
- Sensible defaults (HSTS, modern ciphers, HTTP/2)
- Caddyfile syntax that operators can read in 30 seconds
- One binary, no separate ACME client, no nginx-style config sprawl

### Why Stripe

- Industry-standard payment processor with predictable behavior
- Webhook-based architecture aligns with our event-driven design
- Hosted Checkout handles PCI compliance — we never see card numbers
- Mature SDKs, documented edge cases, reliable uptime

### What This Stack Deliberately Doesn't Have

Worth noting explicitly:

- **No application server framework** (Rails, Django, Express, etc.) — the standard library handles HTTP fine for this surface
- **No ORM** — three tables don't need one; raw SQL with a thin query helper is clearer and faster
- **No message queue** — there's nothing to enqueue; webhooks arrive synchronously and writes are immediate
- **No cache layer** — the workload is too small to need caching beyond what SQLite's page cache provides for free
- **No container orchestration** — a systemd unit on a VPS runs the binary; that's the entire deployment

These omissions are deliberate. Each piece of infrastructure introduces operational surface, points of failure, and onboarding friction. The license server is a strong candidate for "small enough that you don't need any of this," and we treat that as a virtue.

## Endpoints

- `POST /checkout` — creates Stripe Checkout session. Caller specifies product, kind, and (for team licenses) the team ID. Returns Stripe redirect URL.
- `POST /webhook` — handles Stripe payment-success events. Verifies webhook signature, generates and stores signed license, sends email.
- `POST /license/issue` — auto-flow: client app calls with Stripe session_id after deep-link return, gets license token immediately. Used on the purchase device for zero-copy-paste UX.
- `GET /license/:id?token=:secret` — magic-link retrieval. Idempotent (returns same signed token every time). The `token` query parameter is a per-license random secret that prevents enumeration of license IDs.
- `GET /revocations` — apps poll weekly for revoked license IDs (Bloom filter or short list).
- `GET /pubkey` — public key for transparency. Already embedded in clients at build time; this endpoint exists so anyone can verify what's being signed.
- `POST /admin/revoke` — admin only (token-gated). Adds a license ID to the revocation list.
- `POST /admin/reissue` — admin only. Generates a new license under a new ID and emails it.
- `POST /admin/transfer` — admin only. Changes the Stripe customer associated with a team license (for team-billing handoffs). Same license ID, same team ID, new payment source.

## License Delivery Flows

### Mobile Purchase (per-user)

1. User clicks "Activate mobile sync" in app → app opens Stripe Checkout with product + kind=`mobile` + user identity (their Tailscale email)
2. User completes payment → Stripe redirects via `success_url` with session_id (deep link back to app)
3. App calls `POST /license/issue` with session_id
4. Server verifies session via Stripe API, generates signed license bound to user identity, returns token
5. App stores token in OS secure storage
6. Server *also* emails the license (with magic link) as backup

### Team Purchase (per-team)

1. User creates team locally in Tillsyn (free, exists in their local CRDT, no sync yet)
2. Clicks "Activate team" → opens Stripe Checkout with product + kind=`team` + team ID as metadata
3. User completes payment → Stripe redirects via `success_url` with session_id
4. App calls `POST /license/issue` with session_id
5. Server verifies session, generates signed license bound to team ID, returns token
6. App embeds the license token in the team's CRDT root
7. Team becomes synced; team license propagates to all current and future members
8. Server emails the team license (with magic link) to the team creator as backup

### Cross-Device License Distribution

For mobile licenses: combined-QR pairing carries the license alongside the Tailscale auth key — no email needed in the common case.

For team licenses: distribution is automatic via the team's CRDT — when a new member joins and catches up, they receive the license as part of the team's data. They never need to interact with Hylla.

### Recovery / Email Fallback

User clicks magic link in email, app fetches license, stores it. Used when QR pairing isn't convenient (remote machines that can't be physically scanned), when the primary device is lost, or as a record/receipt.

## License Token Semantics

`GET /license/:id` is **idempotent** — returns the same signed token every time. Reasons:

- Email links get clicked multiple times (preview crawlers, manual click)
- User may legitimately fetch on multiple devices
- Token is already signed with expiration; cycling on fetch creates state headaches without security benefit

Magic-link URL contains a random secret (`?token=xyz`) stored alongside the license. Without the secret, license IDs aren't enumerable.

If a license needs invalidation (compromised email, abuse, refund): manual admin flow — `POST /admin/revoke` then `POST /admin/reissue`. Two-step support tool, not user-facing.

## Team License Lifecycle

**Activation:** team created locally → user pays → license issued bound to team ID → embedded in team CRDT → propagates to members.

**Renewal:** Stripe subscription renews; server reissues license with extended expiration; new token replaces old in team CRDT.

**Lapse:** team CRDT data still exists locally on each member's machine. New changes don't propagate. Team creator gets renewal nudge. They renew, sync resumes, no data lost.

**Ownership transfer:** `POST /admin/transfer` changes the Stripe customer associated with the team's subscription. License ID unchanged. Team ID unchanged. Members notice nothing. Useful when an OSS maintainer steps away, when corporate budget responsibility shifts, etc.

**Sponsorship pattern:** for community-funded OSS projects, the maintainer-of-record is the Stripe customer. The project's GitHub Sponsors / OpenCollective / corporate sponsor reimburses them externally. Hylla doesn't need to know; it's just normal billing on the maintainer's side.

## Email Compromise Threat Model

Low concern for this system. If an attacker gets the user's email and the magic link:

**For mobile licenses:**
- They get the license token, can unlock the paid feature in their copy of the app
- They do *not* get user data (all on user's tailnet, encrypted, behind separate Tailscale auth)
- They do *not* get access to the user's devices
- Worst case: free copy of the paid feature for the attacker, user covers the payment

**For team licenses:**
- Attacker gets a license that unlocks team features for *that specific team ID*
- They cannot use it to unlock teams they don't own
- They cannot join the team without being added by an existing member (membership is enforced by the team's CRDT, not the license)
- Worst case: attacker has a useless token bound to someone else's team

Annoying, not catastrophic. Revoke-and-reissue handles it. The local-first architecture means "leaked email ≠ leaked data" — that nightmare scenario doesn't exist here.

## Crypto

- Ed25519 keypair: private key on server, public key embedded in app at build time
- License = base64-encoded signed payload (see Token Payload Examples above)
- App verifies signature on launch with embedded public key — fully offline
- Online network call only for the weekly revocation poll
- Same signing key for all products and license kinds; payload fields prevent cross-product / cross-kind misuse

## Database (3 tables, SQLite or small Postgres)

- `customers` — `id, email, stripe_customer_id, created_at`
- `licenses` — `id, customer_id, product, kind, subject, signed_token, magic_link_secret, issued_at, expires_at, revoked_bool, revoke_reason`
- `payments` — `id, customer_id, stripe_payment_id, amount_cents, currency, product, kind, license_id, created_at`

The `subject` column on `licenses` holds either a user identity (`"user:..."`) or a team ID (`"team:..."`) depending on `kind`. SQLite is fine for any plausible scale; Postgres if there's a reason to want it (multi-region replication, etc.).

## Server Secrets — Not in the Public Repo

These live in environment variables, a `.env` file (gitignored), or a secrets manager. **Never** committed:

- `LICENSE_PRIVATE_KEY` — Ed25519 signing key. **The most important secret, and the actual single point of failure that matters for this system.** Losing the database is recoverable from Stripe history (worst case, you reconstruct customer/license records); losing the signing key is *not* — you'd have to ship a client update with a new public key and re-sign every outstanding license. Keep an off-site copy in cold storage (encrypted USB in a safe, password manager with the team principals, etc.) separate from your live deployment secrets. If leaked, regenerate immediately, ship a client update with the new public key, revoke all outstanding licenses signed with the old key.
- `STRIPE_SECRET_KEY` — Stripe API secret
- `STRIPE_WEBHOOK_SECRET` — for verifying webhook authenticity
- `SMTP_PASSWORD` (or `SENDGRID_API_KEY` / `POSTMARK_TOKEN`) — for sending license emails
- `ADMIN_API_TOKEN` — for revoke/reissue/transfer admin endpoints
- Database connection string (if Postgres)
- Backup destination credentials (S3/B2 keys)

The repo includes an `.env.example` documenting each variable. The `LICENSE_PUBLIC_KEY` is intentionally public — it's embedded in client builds and served at `GET /pubkey`.

## Operations

- Single static binary (Go, no CGO via `modernc.org/sqlite`); SQLite for state; Caddy for auto-TLS; Stripe for payments
- Daily SQLite snapshot to S3/B2 for backup
- A $5/month VPS handles any plausible scale — at 1M licensed entities (mobile users + teams) polling weekly, ~1.6 req/sec
- No PII beyond email; no user data, no sync data, no Tailscale credentials, no team data
- Standard observability: structured logs, basic metrics (requests/sec, errors, license issuance count by product/kind)
- Health check endpoint for uptime monitoring

## Deployment Target

Pick whatever's easiest. Recommendations:

- A small VPS (Hetzner, DigitalOcean, Linode, Fly.io machine) with Caddy + the binary + SQLite. Cheapest, most control.
- A managed platform (Fly.io, Railway, Render) if operations isn't your area. Slightly more expensive, but zero infra to maintain.
- Avoid AWS / GCP unless you already use them — the complexity premium isn't worth it for a tiny stateless server.

## Self-Hosting (For Forks / Internal Use)

The repo includes deployment recipes for self-hosting. Anyone can:

1. Generate their own Ed25519 keypair
2. Build the clients (Ro, Tillsyn) from source with their own public key embedded
3. Run their own license server with the matching private key
4. Sell or distribute their own builds under their own brand

This is the Apache 2.0 license at work. Fork-friendly by design. Hylla's value-add is maintaining the official builds, not gating the technology.

## One-Line Architecture

Stripe Checkout → webhook → server signs Ed25519 license token with `product`, `kind` (`mobile` or `team`), and `subject` (user identity or team ID) → token delivered via deep link (auto) and email (backup); team licenses additionally propagate via team CRDT to all members → client verifies signature offline against embedded public key → app unlocks paid feature for the authorized user (mobile) or all team members (team). Tiny single-binary server, three-table DB, $5/month VPS, no user data ever. Apache 2.0, self-hostable.
