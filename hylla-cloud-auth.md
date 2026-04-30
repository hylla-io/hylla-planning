# Hylla Cloud Auth — API Auth and Metering Service

The auth and metering service that gates access to Hylla, Inc.'s hosted corpus (working name: Hylla Atlas / Karta — naming TBD; see hylla-project.md). Validates API keys, enforces rate limits, accumulates usage records for billing and quota management.

**Apache 2.0 open source. Open through and through — including the auth/billing layer.**

---

## Why This Service Is Open Source

Hylla, Inc.'s philosophy is full transparency. That extends to the billing and metering infrastructure. Customers can read the exact code that determines whether their API calls succeed and how their usage is counted.

This matters for trust. When a customer suspects they're being under-counted (paying too much) or over-counted (hitting limits prematurely), they can verify against the actual implementation. Same for any auditor or compliance reviewer.

We don't expect anyone to self-host this. The service exists to gate access to *Hylla, Inc.'s* hosted corpus, which only Hylla, Inc. operates. But the source being public is the philosophical commitment we made; we honor it everywhere.

## Scope (Distinct from License Server)

This service is **not** the license server used by Ro and Tillsyn. Different workload entirely:

- **License server** (Ro, Tillsyn): issues a signed token after Stripe payment. Verified offline by the client. Server contacted ~weekly per user. ~1.6 req/sec at scale.
- **Hylla Cloud Auth** (this service): validates API keys on every Hylla Cloud API call. Tracks usage for rate limiting and billing. Hot path. ~60 req/sec per active user, potentially thousands of active users concurrent.

The two use cases share zero workload characteristics. Keeping them as separate services with separate deployments avoids contention, scaling coupling, and security-domain conflation.

## Repo

`hylla-cloud-auth` — separate Apache 2.0 repo, owned by Hylla, Inc.

```
hylla-cloud-auth/                  (Apache 2.0, public)
├── server/              Go HTTP service, no CGO
├── migrations/          SQL migrations
├── deploy/              Caddy config, systemd unit, deployment recipes
├── .env.example         Documents required environment variables
└── docs/
```

## Endpoints

- `POST /v1/auth/validate` — validates an API key, returns rate limit status. Called on every request to the corpus service. Hot path; must be fast.
- `POST /v1/usage/record` — records a usage event. Called by the corpus service after fulfilling a request.
- `GET /v1/account/usage` — customer-facing endpoint for checking their current usage and limits.
- `POST /v1/account/keys` — customer-facing endpoint for managing API keys.
- `POST /v1/billing/checkout` — Stripe Checkout flow for upgrades, custom plans, etc.
- `POST /v1/billing/webhook` — handles Stripe events (plan changes, payment success/failure).
- `POST /v1/admin/...` — admin operations (token-gated): create/revoke keys for support purposes, adjust customer limits, etc.

## Stack

- **Language:** Go (single static binary, no CGO)
- **Hot-path counter storage:** [PLACEHOLDER — Postgres-only at start; Redis/Valkey for hot counters when scale demands it]
- **Durable record storage:** Postgres
- **TLS termination:** Caddy
- **Payment processing:** Stripe

### Why Postgres (Not SQLite)

Unlike the license server, this service has high write throughput on the hot path: every API call is a counter increment. Writes are concurrent and continuous. SQLite's serialized writes would create contention.

Postgres handles the workload directly with proper indexing on the hot tables. This is the workload Postgres is designed for.

### When We Add Redis/Valkey

When sustained write throughput on counter updates becomes a Postgres bottleneck. Realistic trigger: when median latency on `/v1/auth/validate` consistently exceeds 5ms. At that point, we add Redis/Valkey for hot counters (current-window rate limits) and roll up to Postgres periodically for durable record. Until then, simpler is better.

The point: don't add Redis prematurely. Postgres at proper hardware can handle a lot before contention matters, and the operational simplicity of one storage system beats theoretical optimization.

## Database Schema

Three primary tables. Specifics will evolve.

- `accounts` — customer accounts. `id, email, stripe_customer_id, plan_id, created_at, ...`
- `api_keys` — issued API keys (hashed). `id, account_id, name, key_hash, created_at, last_used_at, revoked_bool, ...`
- `usage_events` — append-only record of usage. `id, account_id, key_id, endpoint, units, timestamp, ...`
- `rate_limits` — current-window counters. `account_id, window_start, count, ...` (could move to Redis when scale demands)

## Authentication

API keys are generated server-side, returned to customers once at creation, stored on the server only as hashes (Argon2id or similar). Customers cannot retrieve a key after initial generation; if lost, they revoke and create a new one.

Keys are bearer tokens passed in `Authorization: Bearer <key>` headers. Keys carry no embedded data — they're random strings hashed for storage.

This is intentionally simpler than the license server's Ed25519 model because the workload is different. Hot-path validation requires a server lookup anyway (to check rate limits and current usage), so signed tokens that could be verified offline don't add value.

## Rate Limiting

Multiple windows tracked per key:

- Per-second rate (e.g., 60 req/sec for free tier)
- Per-day quota (varies by tier)
- Per-month quota (for billing periods)

All checked on validation. If any window is exceeded, `/v1/auth/validate` returns deny with a reason and a retry-after.

Free-tier limits are deliberately generous — researchers at human query rates should never hit them. Limits exist primarily to prevent automated industrial-scale extraction by users who haven't moved to a paid tier.

## Billing Integration

Stripe is the payment processor. Standard flows:

- Free tier: no Stripe interaction. Account is created, free-tier limits apply.
- Upgrade: customer initiates Checkout, Stripe handles payment, webhook updates the account's plan.
- Renewal: Stripe handles automatically, webhook confirms.
- Lapse: Stripe webhook reports failed payment, account drops to free tier with a grace period.
- Custom enterprise contracts: handled outside this service via direct relationship; account flag set manually.

## Telemetry and Privacy

The service logs request metadata (timestamps, account IDs, endpoints, response codes) for operational and billing purposes. It does **not** log query content, response content, or any data about what specifically the user is querying.

This is important: queries to Hylla can reveal what the user is researching, which can be sensitive (a pharma researcher's query patterns reveal R&D priorities; a journalist's queries reveal stories in progress). Hylla, Inc. designs the auth service to never see this content.

Logs are retained for the minimum period needed for billing reconciliation and operational debugging, then aged out.

## Server Secrets

Same pattern as the license server. Environment variables, gitignored `.env`, secrets manager. Never committed:

- `DATABASE_URL` — Postgres connection string
- `STRIPE_SECRET_KEY` — Stripe API secret
- `STRIPE_WEBHOOK_SECRET` — for verifying webhook authenticity
- `ADMIN_API_TOKEN` — for admin endpoints
- `KEY_HASH_PEPPER` — secret added to API key hashing for defense against database leaks

## Operations

- Deployed as a single Go binary alongside Postgres
- Caddy for auto-TLS
- Standard observability: structured logs, metrics for requests/sec, latency percentiles, rate-limit hit rates by tier
- Health check endpoint
- Daily Postgres backups, off-site

## One-Line Summary

A small, focused, open-source auth and metering service that gates Hylla Cloud API access. Designed to be readable by customers who want to verify how their usage is counted. Not used by Ro or Tillsyn (those use the separate license-server). Postgres-backed because the workload demands it; will add Redis when scale demands it. Apache 2.0, like everything else.
