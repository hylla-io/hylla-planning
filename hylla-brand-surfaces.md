# Hylla Brand Surfaces

Static and templated brand outputs that consume Stil's tokens but don't fit Stil's adapter model. Four small repos covering pitch decks, transactional/marketing emails, PDFs, and the canonical brand asset reference. Maintained by Hylla, Inc. Apache 2.0 open source.

Stil handles dynamic UI implementation — anything rendered via CSS/SwiftUI/lipgloss in apps, websites, Electron, native, terminal. These four repos cover everything else where Hylla's brand needs to land.

## What This Is

Beyond dynamic UI, Hylla's brand needs to appear on surfaces with their own toolchains:

- **Pitch decks** for investor pitches, conference talks, internal presentations
- **Transactional emails** — license delivery (license-server), magic links, password resets, welcome flows
- **Marketing emails** — newsletters, announcements
- **PDFs and printed reports** — Hylla's quarterly financial transparency reports, investor materials, one-pagers
- **OG images / social cards** — programmatically generated for blog posts and product launches
- **Static brand assets** — logo SVGs, font files, color swatches, photography guidelines, voice/tone document, the canonical Figma design files

Each surface has a toolchain that's incompatible with Stil's CSS/Swift/Go adapters, but all should consume Stil tokens so brand changes propagate.

## The Four Repos

```
hylla-brand/        Static assets: logos, fonts, swatches, design files, voice/tone guide
hylla-decks/        Slidev templates for pitches, talks, internal presentations
hylla-emails/       JSX-Email templates → email-safe HTML for transactional + marketing
hylla-pdfs/         Typst templates for reports, investor materials, transparency docs
```

Each is its own repo with its own toolchain. None of them publish to ecosystem registries (npm, Go modules) — they're consumed by humans (designers writing decks, support people writing emails, the team publishing financial transparency reports) rather than by other code, and they output finished artifacts (PDFs, HTML email bodies, Slidev decks) for use elsewhere.

OG images and social cards live in the Hylla websites repo as a small subdirectory using `@vercel/og` or `satori`, consuming Stil tokens. They don't need their own repo because they're tightly coupled to the marketing site that hosts them.

## How Tokens Flow

Each brand surface repo has a build step that reads `tokens.json` from a pinned version of `stil` and emits the appropriate format for its toolchain:

- **Decks** import `stil/dist/tokens.css` directly — Slidev outputs HTML and accepts CSS custom properties
- **Emails** inline token values into the HTML at build time — most email clients can't use CSS custom properties, so values are baked in
- **PDFs** read `tokens.json` and emit Typst variables — Typst's compilation produces final PDFs
- **Static brand assets** are not built — they're files referenced by everything else

When Stil bumps a token, Renovate auto-PRs the upgrade to each brand surface repo. Build artifacts (deck PDFs, email previews, report PDFs) are regenerated and committed or deployed depending on the repo.

## hylla-brand — The Static Asset Reference

The canonical visual identity. Just files — no build system, no toolchain.

Contents:

- **Logos** — SVG marks in all approved variants (full lockup, mark only, monochrome, reversed for dark backgrounds)
- **Fonts** — licensed font files for the brand typography, with license documentation
- **Color swatches** — exported in multiple formats (hex, RGB, HSL, Pantone, CMYK) for use in non-code contexts (Figma, print vendors, slide tools that don't read Stil)
- **Photography and illustration guidelines** — examples and rules for imagery
- **Voice and tone document** — written guidance on how Hylla writes copy
- **Figma file references** — link to the canonical Figma design file (Figma files don't version well in git, so we reference rather than commit)

Versioned because brand books drift over time. When the brand evolves, the changes are reflected here first, then propagated to Stil tokens, then to every surface.

This is the only brand-related repo that's referenced by humans rather than consumed by build tooling.

## hylla-decks — Slidev for Code-Based Decks

Slidev is the most mature code-based deck tool. Outputs HTML, accepts any CSS, has live preview, exports to PDF. Built on Vue but slides are mostly Markdown plus optional components, so framework choice is mostly invisible.

Why Slidev over alternatives:

- **Slidev** wins on ecosystem maturity and the Markdown-first authoring experience
- **MDX Deck / Spectacle** are React-based but less actively maintained
- **reveal.js** works but is older, less polished out of the box
- **Google Slides / Keynote / Pitch** are not code-based, so brand updates require manual sync

What ships in `hylla-decks`:

- **Templates** — investor pitch template, conference talk template, internal all-hands template, demo template
- **Theme** — Slidev theme that imports `stil/dist/tokens.css`, applies Hylla typography, color palette, layout conventions
- **Snippets** — reusable slide components (data charts with brand styling, comparison tables, quote slides, the Hylla wordmark on cover slides)
- **Examples** — past decks committed as references (with sensitive content redacted)

Output workflow: someone wants to make a deck → clones a template → writes Markdown → runs `pnpm dev` for live preview → exports to PDF for distribution.

When Stil tokens change (e.g., brand color shift), the theme's CSS reference updates, and every deck re-renders with the new color on next build. Older committed PDFs don't auto-update — they're snapshots at the time of export.

## hylla-emails — JSX-Email for Transactional and Marketing

JSX-Email is a modern, framework-agnostic email template tool with Solid support. Builds JSX components into email-safe HTML with inlined CSS — necessary because most email clients (Gmail, Outlook, Apple Mail) can't reliably handle CSS custom properties, modern selectors, or external stylesheets.

Why JSX-Email over alternatives:

- **JSX-Email** is component-based, framework-agnostic, has Solid bindings (matches the rest of our web stack)
- **MJML** is mature and proven but XML-based, awkward to compose
- **React Email** is React-only and we don't ship React anywhere else
- **Maizzle** is Tailwind-based, not aligned with our token-based approach

What ships in `hylla-emails`:

- **Transactional templates**:
  - License delivery (consumed by `license-server` for both Ro and Tillsyn purchase flows)
  - Magic-link recovery
  - Stripe receipt and renewal notifications
  - Welcome flow per product (Ro-Email, Ro-Browse, Tillsyn, Hylla)
  - Team license invitations (Tillsyn)
- **Marketing templates** — newsletter, product announcements, transparency report announcements
- **Build pipeline** — reads `tokens.json`, inlines token values into HTML at build time, outputs ready-to-send HTML
- **Preview server** — local dev server for iterating on templates

Integration with `license-server`: license-server has a small templating layer that fetches the appropriate compiled HTML from `hylla-emails` (via `@hylla/emails` npm package or git submodule) and substitutes per-recipient variables (license key, product name, magic-link URL).

The emails repo is also where copy lives — the actual words in transactional emails. Voice/tone matches `hylla-brand`'s voice guide; designers can iterate on copy here without touching license-server code.

## hylla-pdfs — Typst for Reports

Typst is a modern alternative to LaTeX — much faster compilation, cleaner syntax, designed for technical and business documents. Outputs PDFs.

Why Typst over alternatives:

- **Typst** is fast, ergonomic, has good charting and table support, growing ecosystem
- **LaTeX** is the academic standard but slow and arcane; not justified for our use case
- **Pandoc** can produce PDFs but the default styling is limited and customization is painful
- **HTML → PDF** (via Puppeteer or similar) works but layout fidelity for print suffers
- **Adobe InDesign / Affinity Publisher** are not code-based; brand updates require manual sync

What ships in `hylla-pdfs`:

- **Quarterly transparency report template** — Hylla committed (per `hylla-project.md`) to publishing revenue, expenses, payroll philosophy, payouts, and operational costs quarterly. This template is the format.
- **Investor one-pagers** — concise summary documents for investor outreach
- **Annual report template** — longer-form yearly summary
- **Custom report templates** — for specific commitments like profit-sharing payout reports
- **Build pipeline** — reads `tokens.json`, generates Typst variables for colors and typography, compiles to PDF
- **CI/CD** — quarterly transparency reports build on a schedule and PR for human review before publishing

Consumers (the team writing reports) edit Typst source files, run `typst watch` for live preview, get final PDFs from CI. Brand updates to Stil propagate through Typst variables at build time.

## Why Separate Repos Rather Than One "hylla-brand-surfaces" Repo

Each toolchain is genuinely different — Slidev's dev server, JSX-Email's preview tooling, Typst's compilation pipeline don't share much beyond consuming the same `tokens.json`. Combining them would mean four sets of dependencies, four configs, four CI pipelines under one umbrella.

The trade-off:

- **Separate repos**: each evolves at its own cadence, smaller cognitive load per repo, easier for designers/writers to clone just what they need
- **One combined repo**: fewer repos to track, single CI surface, but every contributor sees four toolchains they don't all care about

Separate wins for our case. The "five extra repos" feels heavy on paper, but each is small (~hundreds of lines) and they're consumed by humans rather than other code, so version coordination matters less. Most contributors will only ever touch one of the four.

## Stil Isn't a Design Tool — It's the Implementation

Worth being explicit: Stil is code that implements the brand. The actual *designing* happens in Figma. The Figma file lives in `hylla-brand`. Designers iterate in Figma, then those decisions flow into Stil's tokens and CSS. The deck/email/PDF templates use Stil's implementation but designers can also reference the Figma file directly when building new templates that go beyond what Stil's primitives cover.

Order of authority when a brand decision is being made:

1. The Figma file in `hylla-brand` is the design intent
2. Stil tokens implement that intent in code
3. Brand surface repos consume Stil tokens

When intent and implementation drift, Figma is right and Stil gets updated. When code and Figma agree but a brand surface repo has hardcoded values, the surface repo is updated to consume tokens properly.

## Auto-Update Workflow

Same Renovate pattern as Stil and the adapters. See `stil-project.md` for the full cross-repo cascade. Brand-surface-specific notes:

- Each brand surface repo pins to a specific `stil` version
- Stil bumps trigger Renovate PRs to all four repos
- Patch and minor token changes auto-merge after CI passes (CI verifies the templates still build correctly with the new values)
- Major brand changes (e.g., a brand color overhaul) surface as PRs for human review since visual review is needed

## Distribution & Licensing

- **License**: Apache 2.0 across all four repos
- **Source**: public
- **Use**: free for any purpose

Templates are open source partly because there's no value in closing them and partly because forks can use them as starting points for their own brands. The Hylla wordmark and logo are trademarks (handled separately from the Apache 2.0 source license — see `hylla-brand` for trademark notice).

## Build Order

In the broader Hylla sequence (see `stil-project.md`):

1. stil core (tokens + bindings + CSS)
2. stil-solid, stil-swift, Lykta
3. **hylla-brand** — static assets, exists from project start, evolves continuously
4. **hylla-emails** — needed early, used by `license-server` from first license issuance
5. **hylla-decks** — needed for fundraising and external pitches
6. **hylla-pdfs** — needed before the first quarterly transparency report

## What These Repos Don't Do

- **Don't define brand identity** — that's `hylla-brand` (specifically Figma + voice/tone). These repos implement the identity in their respective output media.
- **Don't ship code consumed by other code** — they output finished artifacts (HTML emails, PDFs, deck files) for use by humans or by `license-server`. They're not libraries other developers import.
- **Don't host marketing content** — blog posts, landing pages, etc. live in the Hylla websites repo. These four are templating infrastructure, not content.

## ToS-Aligned Distribution

These are just template repos — no third-party services, no Tailscale, no special constraints beyond the licensing of any third-party fonts in `hylla-brand` (documented per-font with the font files).

## One-Line Architecture

Stil emits `tokens.json` → four brand surface repos each consume it via their own toolchain: `hylla-brand` (static asset reference, just files), `hylla-decks` (Slidev → HTML/PDF for pitches and talks), `hylla-emails` (JSX-Email → inlined HTML for transactional and marketing email, consumed by license-server), `hylla-pdfs` (Typst → PDFs for transparency reports and investor materials). Renovate cascades token bumps automatically. Apache 2.0 open source; the brand identity lives in Figma in `hylla-brand`, gets implemented in Stil tokens, and propagates through every surface where Hylla shows up.
