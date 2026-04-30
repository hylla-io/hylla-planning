# Hylla — Connection Discovery for Validated Knowledge

A locally-runnable, open-source system that builds and queries a structured graph of peer-reviewed scientific knowledge and verifiable code, designed to surface non-obvious connections across domains. Maintained by Hylla, Inc.

**Apache 2.0 open source. Local-first; runs entirely on your hardware with your own data, OR connects to Hylla's hosted corpus for access to the maintained graph.**

This document is a living draft. Sections marked **[OPEN QUESTION]** are explicitly unsettled and will be worked through with the community. Sections marked **[CHOOSE FRAMING]** have multiple candidate phrasings inline for selection.

---

## Positioning Statement [CHOOSE FRAMING]

Four candidate framings for the top-level positioning. Pick one (or rewrite); the rest of the doc adapts to whichever is chosen.

### Option A — Lead with what Hylla concretely does

> Hylla is open infrastructure for structured, traceable, community-curated knowledge. We provide a graph of validated information with full provenance, queryable by humans and AI systems, that can serve as training data and as an ongoing reference for verification. The work is done in the open, with financial transparency, because we believe that's how this kind of infrastructure should be built. Whether our approach turns out to be better than alternatives, only time will tell — but it will be open, adaptable, and accountable to the people who use it.

### Option B — Question-driven, leaves judgment to the reader

> What if training data and verification infrastructure for AI were built openly, with traceable provenance, by a community of contributors rather than a closed team? We don't know if this approach will produce meaningfully different outcomes than the dominant model. We do know that openness, traceability, and community input are values worth pursuing on their own terms, and that they create different kinds of accountability than closed alternatives. Hylla is an attempt to build that infrastructure and find out.

### Option C — Modest, declarative

> Hylla builds open infrastructure for validated knowledge: a structured graph of peer-reviewed research and verifiable code, with full provenance, continuously refined by community input. We make this freely available to researchers and at cost to industrial users. Financial operations are transparent. Whether this approach proves valuable in the long run depends on execution and adoption. We think it's worth attempting in the open.

### Option D — Direct, plain-language, low on adjectives

> Most AI training data is scraped, opaque, and not particularly accountable to anyone. Hylla is a different shape: a structured graph of peer-reviewed and verifiable sources, contributed to and rated by a community of domain experts, with every connection traceable to its origin. The graph stays available after training, so models built on Hylla data can be checked against the same substrate that taught them.
>
> We don't claim this is better than what closed labs do internally — they don't publish their methods, so we genuinely can't compare. We claim that an open approach is worth building, that researchers and AI labs both benefit from traceable training data, and that financial transparency strengthens rather than weakens the trust contract. We're attempting it.

---

## What Hylla Is

Hylla is an attempt at a hard problem: building a structured, traceable, continuously-refined corpus of validated human knowledge — useful as training data substrate, as an ongoing verification reference, and as a research tool for finding connections across domains.

Hylla is not a chatbot, not an LLM, not a search engine. It's the substrate underneath those things — a structured graph of validated information, queryable by humans and machines, with every claim traceable to its source.

## The Connection Discovery Hypothesis

Most knowledge tools optimize for retrieval: "find me documents about X." Hylla also optimizes for **discovery**: "what does X unexpectedly connect to that I don't know about?"

The motivating example is the development of the blue LED. Shuji Nakamura's breakthrough in the early 1990s wasn't a single discovery — it was the unexpected synthesis of work on gallium nitride buffer layers, p-type doping methods adapted from a different semiconductor context, and crystal growth techniques that hadn't previously been combined. Most of the individual pieces existed in the literature for years. The connections between them were the breakthrough. A system that surfaces such latent connections automatically would be enormously valuable to researchers.

We sometimes shorthand this as a "serendipity engine," though "epistemic engine" or "epistemically-grounded discovery system" may be closer to what we're actually building — serendipity, but only across validated knowledge. The term "serendipity engine" has prior usage in HCI and information retrieval research; we'll cite specific origins as we identify them.

Hylla's bet is that, at scale, with sufficiently structured representation and continuous community refinement, such a system is buildable. We don't claim we've built it. We claim the path is worth attempting and best attempted in the open.

## Honest Capability Framing

We follow a deliberate framing structure when describing Hylla:

**What works today:** [PLACEHOLDER — to be filled in as v0.1 ships]

**What's experimental:** [PLACEHOLDER — features in active development with caveats]

**What's aspirational:** the larger vision of seamless cross-domain connection discovery, automated verification of AI claims against current literature, and community-driven knowledge curation at scale. We believe the path is right; we don't claim we've arrived.

**Where we expect to struggle:** scaling community contribution velocity, maintaining quality as the corpus grows, navigating the legal landscape of training data, attracting the breadth of expertise needed for cross-domain work. We're transparent about these because we'd rather you know going in.

**Realistic timeline:** the blue LED took thirty years from initial GaN research to Nakamura's breakthrough. We plan accordingly. Real value should appear at intermediate milestones — better cross-citation analysis, better duplicate-finding across domains, better "papers like this from other fields" recommendations — not just at the endgame. We're building a product that's useful in year one and gets meaningfully better over decades.

## What Makes Hylla Different

Several aspects, taken together, distinguish Hylla from existing knowledge graphs and AI training corpora:

### Epistemic Specialization

Hylla ingests only validated sources — peer-reviewed publications, established scientific repositories, verifiable code, government scientific output, curated datasets with clear provenance. No Twitter, no Reddit, no scraped content of unknown quality. The specialization isn't vertical (medical only, CS only) — it's epistemic. Breadth across all domains where validated knowledge exists; depth into actual content rather than abstracts.

### Structured, Traceable Connections

Every node and edge has provenance. When the system surfaces a connection, you can trace exactly which sources contributed and why. This is fundamentally different from neural network training, where learned associations exist as opaque weights.

The connection-discovery work in Hylla isn't entirely novel. Knowledge graphs combined with verification and LLM-augmented querying are an active research area. Wolfram Alpha does some of this. IBM Watson tried (and famously struggled). DeepMind's AlphaFold has structural similarities. Various academic projects do pieces of it. The novel-ish parts of Hylla are: (a) the breadth across all peer-reviewed knowledge, (b) the community-driven connection refinement, (c) the structured-traceable approach prioritized over neural opacity, and (d) the scale at which we attempt all of this together.

"AI training informed by traceable connections" is genuinely underexplored at meaningful scale. The closest comparisons would be Anthropic's interpretability work (which is post-hoc, examining trained models, not pre-hoc curating training data) and various "explainable AI" research efforts. Whether what we propose has been attempted at scale by anyone — including major AI labs internally — we genuinely cannot say, because most production AI training pipelines are not publicly documented.

### The Specific Claim We Stand Behind

**Hylla provides AI training data with traceable provenance and verifiable claim chains, enabling models trained on it to be queried about why they 'know' something with reference to actual source material.** This is the distinctive, defensible claim. It's bounded and honest.

What we're not claiming: that Hylla "eliminates AI black-box opacity." It doesn't. Once a neural network is trained, its internal representations remain opaque — the weights and activations don't tell you cleanly why the model produces what it produces. What Hylla does is provide *training data* whose lineage is traceable, and an *ongoing reference graph* that models can query at inference time. The training data has clear provenance; the trained model retains the usual interpretability limitations of neural networks. That's a different and more bounded claim.

Worth noting honestly: the human mind is a larger black box than current AI is, in many respects, and few want to admit it. Black-box dynamics may be intrinsic to anything we'd call "intelligent." What we can do is trace the *stimulus* — the data and connections an LLM was trained on. Hylla makes that traceable. That's a small but real win for human observability into AI, and a meaningful improvement over training corpora whose provenance is opaque.

### Continuously Refining Graph

Connections aren't asserted as truths. They're hypotheses with weights, refined over time by usage signals, expert review, and continuous re-evaluation against the growing corpus. When new research updates or refutes prior findings, edges weaken or strengthen accordingly.

The microplastics example is illustrative. An early body of research claimed widespread microplastic contamination in human tissue. Subsequent work found that some of those results were artifacts of laboratory glove materials contaminating samples. Later work re-confirmed widespread contamination, but at meaningfully lower levels than initially reported. A static knowledge base captures one snapshot poorly. Hylla's graph captures the trajectory: old edges weakened when contradicted, new ones formed when new evidence appeared, the literature's evolving understanding represented faithfully as it actually evolved.

This is a major capability. Most knowledge bases handle this poorly — they freeze associations at ingestion time and accumulate stale or contradicted claims. Hylla's design treats knowledge as living, with timestamps, weights, and refinement built into the graph from the start.

### Community-Driven Connection Refinement

Cross-domain connection quality cannot be assessed by any single team. A medical researcher can verify whether a medical-to-mathematics connection makes sense; a mathematician can verify the inverse; a coral biologist can validate connections involving reef ecology. Hylla is built on the premise that this work must be distributed across the actual community of domain experts. Open development isn't just philosophically aligned with our values — it's operationally necessary for the product to work at all.

### The Community Moat

A FAANG fork captures none of this by spending money. They could clone the code and ingest the same open-access data, but they can't clone the community of contributors. They'd have to either build their own community (which fragments the field and weakens both efforts) or operate without one (which means they hit the wall on connection-quality assessment quickly). This is a genuinely strong moat — the kind Wikipedia has, the kind Linux has, the kind that money alone can't break.

## Graph Structure

Hylla's graph is structured at multiple levels of granularity.

The atomic unit is the **passage node** — a paragraph, equation, code function, or comparable small unit of content extracted from source material. Passage nodes aggregate hierarchically into **document nodes** (papers, repositories, books) via parent-child edges.

Both passage and document nodes connect, via concept edges, to **concept nodes** — abstract ideas, methods, phenomena, or entities (e.g., "garbage collection," "photosynthesis," "knot theory") that exist independent of any single source.

Concept nodes themselves form a hierarchy of generality, with edges connecting specific concepts to more general ones. This means a graph traversal from a low-level passage about Go's garbage collector can, in principle, navigate up through "memory management," "computational optimization," "resource cycling in systems," and eventually arrive at concepts like "energy efficiency in biological processes" — surfacing the latent connection to photosynthesis. Whether such a connection is meaningful is exactly what the system, and its community, exists to evaluate.

Connections aren't asserted as truths — they're hypotheses with weights, refined over time. The graph encodes what *might* be related; the community and ongoing analysis decide what *is*.

Every node carries license metadata, ownership/credit metadata, source attribution, and confidence weight. Every edge carries timestamps, contributing-source attribution, and weight. Provenance is first-class throughout — a non-negotiable property of the data model.

## Architecture

```
hylla binary (Go, single static binary, no CGO)
  ├── dgraph storage backend
  ├── ingestion pipeline (PDF parsing, code analysis, entity extraction)
  ├── query engine (graph traversal + vector search + keyword search)
  ├── connection discovery layer
  ├── HTTP+WebSocket API on localhost
  ├── MCP server mode (--mcp flag, stdio)
  └── Electron app for primary UI

Local mode (free, runs on user's machine):
  hylla binary + user's own dgraph + user's own ingested data
  No connection to Hylla, Inc. infrastructure required, ever.

Hosted mode (Hylla, Inc.-operated):
  Same hylla binary + Hylla, Inc.'s maintained corpus + auth/metering layer
  Customers query via API; auth gate is hylla-cloud-auth (separate repo)
```

The local binary and the cloud-hosted version run the same code. The only difference is data and deployment configuration. Customers can verify this is true by reading the source.

We use the unbranded name "Hylla" for both. When disambiguation matters, we say "Hylla running locally" or "Hylla hosted by Hylla, Inc." No sub-brand for the hosted version.

## Surfaces

**Electron desktop app** — primary UI. Designed for non-developers: researchers, students, knowledge workers. Beautiful, fast, native-feeling. The first impression of Hylla. This is where most users will encounter the product.

**MCP server** — first-class feature, available day one. Lets AI agents (Claude, Cursor, etc.) query Hylla over stdio. The MCP integration is core to the AI-substrate use case.

**CLI** — basic commands for scripting and automation. Day-one feature. `hylla query "..."`, `hylla ingest path/to/data`, etc.

**TUI** — eventually, for power users and SSH workflows. Nice-to-have, not v1.

**HTTP API** — for programmatic access from any language or tool. Used by all the above surfaces internally; also exposed for direct use.

Distribution emphasis: **Hylla is meant to be easy to install and use for non-developers.** A researcher should be able to install Hylla via their platform's native package manager (brew, apt, pacman, scoop, etc.) and start using it within a few minutes — not by cloning a repo and running `make`.

## Stack

- **Language:** Go (single static binary, no CGO via `modernc.org/sqlite` for any local SQLite needs)
- **Graph database:** dgraph
- **Vector search:** [PLACEHOLDER — to be specified; likely something embeddable]
- **Ingestion:** custom Go pipeline + standard library parsers + selective use of established tools
- **UI:** Electron (Astro + Solid TypeScript codebase)
- **Distribution:** brew, apt, pacman, scoop, Windows installer, official binaries

## Repo Structure

`hylla` monorepo:

```
hylla/                             (Apache 2.0, public, owned by Hylla, Inc.)
├── core/                Go: graph engine, query, connection discovery
├── ingestion/           Go: PDF/code/text ingestion pipeline
├── api/                 HTTP+WS server
├── mcp/                 MCP stdio bridge
├── cli/                 Command-line interface
├── electron/            Electron app (Astro + Solid)
├── tui/                 [Future] terminal UI
└── docs/
```

Related repos:

- `hylla-cloud-auth` — auth/metering service for the hosted corpus, separate Apache 2.0 repo
- `license-server` — for Ro and Tillsyn (sibling Hylla, Inc. products); Hylla itself doesn't use it

## Tenets

These are non-negotiable principles that govern Hylla's design and operation. Not features to be added later — properties of the project itself.

### Openness

Apache 2.0 source. All of it. Including the auth/metering service. Including infrastructure code. The only things kept private are operational secrets (API keys, signing keys, customer-specific deal terms) and customer data we hold in trust.

### Financial Transparency

Hylla, Inc. is a for-profit company with full financial transparency. We publish revenue, expenses, payroll philosophy, payouts to contributors and copyright holders, and operational costs on a regular cadence (target: quarterly). Specifics of this commitment, including what investors should expect, are documented in `hylla-investor.md`.

If a controversial customer pays Hylla for access, that fact and the amount become public record. We may decline some business on values grounds (see "What We Don't Do," below). We will not hide what business we do.

### Privacy for Users

Hylla's transparency about *itself* does not extend to its users. We design for user privacy:
- Local Hylla never reports usage to Hylla, Inc.
- Hosted Hylla does not log query content or response content — only operational metadata needed for billing and rate limiting.
- Anonymized telemetry, where collected, is documented and opt-in.

User research patterns can reveal sensitive information (a pharma researcher's queries reveal R&D priorities; a journalist's queries reveal stories in progress). We treat that information as the user's, not ours.

### Provenance and Credit

Every piece of data in Hylla carries metadata about its source, copyright holder, and (where distinguishable) author. We acknowledge contributions and we pay creators when we make money from their work — including creators of open-source projects who never expected to be paid. Algorithmic specifics for how this is calculated are an open question for the community to help develop.

### Civilian and Public-Good Use [OPEN QUESTION]

We are working through the question of what kinds of customers we will and won't do business with. Tentative principle: Hylla is for civilian, research, educational, and public-interest use. Whether to formalize a "no weapons systems" policy or maintain a case-by-case approach is an open decision we're working through. The financial transparency means whatever we decide, the decisions are visible to everyone.

### Community Stewardship

Hylla, Inc. is the canonical maintainer, but the project belongs to its contributors and the broader public it serves. Decisions about methodology, weighting, what to ingest, and how to evaluate quality are made publicly with community input. Hylla, Inc. has stewardship responsibility but does not "own" the community's contributions to graph quality.

## Pricing and Access

Hylla, the local software, is **free and open source forever.** No license server. No tier. Apache 2.0. Install it, run it, use it, fork it.

Hosted Hylla has tiered access designed to be free for almost everyone and modest cost for industrial users. Specific limits are starting points to be revised based on actual usage.

### Starting Limits [OPEN QUESTION — numbers are v1 starting points]

**Free, no questions asked:**
- All human-rate access via the Electron app, CLI, MCP integration. Even power users at human query rates won't hit limits.
- Basic programmatic access at modest scale.

**Free with verified academic email (student/educator/researcher discount):**
- Substantially higher programmatic limits. Realistic numbers TBD; current thinking is on the order of 100K-500K calls per month for individual researchers, with university-level negotiated access for larger workflows.

**Researcher-with-real-project — contact us:**
- Serious computational research workflows that need deep traversal across the corpus. We work with the researcher; usually free if the project will produce published research; may be modest fee otherwise.

**Modest paid tier:**
- Triggered by sustained high-volume programmatic use that doesn't fit the academic categories.
- Pricing covers operational cost contribution, not artificial scarcity.

**Enterprise:**
- Custom training data licensing arrangements, dedicated corpus snapshots for AI labs, SLAs.

The volume separation does most of the filtering. Researchers running queries normally never hit limits. AI labs running training-data extraction at industrial scale do. We are not trying to exclude any specific company class — we're identifying "this user is using Hylla as commercial infrastructure."

### Goal: Universities as First and Largest Investors

We deliberately design pricing and structure with university endowments and research institutions as a target investor and customer base. The premise: a Stanford, MIT, Caltech, or Berkeley faculty member should be able to use Hylla freely (or via their institution's subscription) for any research purpose. Their institution should see Hylla as research infrastructure worth funding. We believe institutions with substantial endowments and a public-good mission are natural fits to invest in open knowledge infrastructure that returns value to their faculty, students, and the broader scientific community.

This is documented in detail in `hylla-investor.md`.

## Revenue Model

We commit to operational sustainability through a combination of:

**1. Training data licensing to AI labs.** Custom corpus snapshots with full provenance and license metadata, sold to AI labs for model training. Major revenue stream.

**2. Commercial API tier.** Pharma R&D, materials science labs, IP discovery firms, defense research, financial firms — paying for sustained programmatic access. Subscription pricing.

**3. Specialized model offerings.** Hylla, Inc. may train and offer purpose-built models that use the Hylla graph — domain-focused models with the cross-domain connections built in, such that their reasoning is more grounded and traceable than general-purpose models. We may sell access to these models, or sell training data for others to build similar models, or both. The exact mix is to be determined.

**4. Foundation grants and institutional support.** Open scientific infrastructure is fundable via NIH, NSF, ERC, Sloan, Moore, and similar foundations.

**5. University and institutional investment.** As described above.

**6. Strategic VC investment.** Backing the thesis that better-curated training data and traceable AI substrate represents a meaningful shift in how AI infrastructure is built.

### What We Don't Do

- We do not lock features behind paywalls in the local software.
- We do not give anyone preferential placement in the graph in exchange for payment.
- We do not exclude users from the free tier on the basis of their employer.
- We do not sell user data. (We don't have user data — local Hylla runs locally; hosted Hylla doesn't log query content.)
- We do not accept "sponsored ingestion" payments to add specific content to the corpus. (This was considered; rejected because it creates pay-to-influence dynamics that conflict with our values. See "Ingestion Requests" below for how content gets in.)

## Ingestion Requests

Anyone can request that specific sources be ingested into the public corpus. There is no payment to add content. Hylla, Inc. evaluates requests against open heuristics. Initial focus: open-access scientific publications (arXiv, PubMed Central OA, OpenAlex), verifiable open-source code (GitHub, GitLab), government scientific output (NIH, NSF, NIST publications).

We expand to subscription-licensed content (Nature, Science, Elsevier, IEEE) as Hylla, Inc. negotiates text-and-data-mining licenses with publishers.

The principle: requests for inclusion are evaluated on epistemic and curation grounds, not on who is asking or what they're willing to pay. Heuristics for evaluation are public and refined with community input.

## Source Data and Licensing

Hylla ingests only validated content. Three categories with different rules:

**Open access content** (default, primary source): arXiv, PubMed Central open subset, OpenAlex, Wikipedia, GitHub open-source code, government scientific output. Legally clean to ingest, link, and serve. Most have attribution requirements which we honor through metadata.

**Subscription publisher content** (Nature, Science, Elsevier, IEEE, etc.): requires text-and-data-mining (TDM) licenses negotiated per-publisher. Hylla, Inc. negotiates and pays for these to expand the hosted corpus. Customers querying ingested content covered by such licenses see results subject to the license terms.

**Sponsor-funded ingestion:** removed from v1. May return in v2+ if the community helps design a system that prevents pay-to-influence dynamics.

Every node carries license metadata. Customers receiving training data from Hylla receive full license documentation alongside it — clear chain of title is increasingly important for AI labs given the evolving legal landscape around training data.

### What This Means for Users

Researchers, developers, students using Hylla for personal research, learning, code-writing, etc., do not need to worry about copyright payments. Hylla, Inc. handles publisher licensing on the corpus side. Users querying the corpus are not redistributing it; their use is analogous to using a library — they read, learn, cite, but don't pay the author every time they check out a book.

Complications appear only when a user is itself: (1) redistributing large amounts of corpus content, (2) an AI lab using Hylla as a training data source at industrial scale, (3) creating a derivative product that competes with publishers' own offerings. For 99%+ of users, these don't apply.

## Profit-Sharing With Source Creators [TENET — IMPLEMENTATION OPEN]

Hylla stands for proper credit and revenue to the creators of the data we ingest. This includes: published authors, copyright holders, code repository maintainers (yes, even small open-source projects with 100 stars), and other contributors of source material.

Hylla, Inc. shares revenue from its own training data sales and API access with creators whose work contributed. Specifically:

- **What Hylla, Inc. controls:** revenue from our own training data sales, our own API access, our own model offerings. We share a portion of this with creators based on contribution weighting.
- **What Hylla, Inc. cannot control:** downstream use by our customers. If an AI lab buys training data from Hylla and then sells access to a model trained on it, that downstream revenue is between the lab and its customers; we cannot reach into it. We provide full provenance manifests with all training data so downstream contributor relationships *can* exist if buyers choose to honor them, but we cannot enforce that.

### Author vs. Copyright Holder Split

For most content, the author of the work and the copyright holder are different parties. For Nature articles, Springer Nature holds copyright; the actual author may have signed away rights. We pay both — payment goes to the author and to the copyright holder, with the split and weighting to be determined with the community. We err toward paying creators even when the legal copyright holder is a separate entity. Specifics of how to do this fairly are an open question.

### Operational Realities [OPEN QUESTION]

A handful of issues that need resolution before this can ship at scale:

- **Payout thresholds.** At small scale, per-creator payouts may be fractions of a cent. We will need a threshold system (credits accumulate until they reach a meaningful payout sum).
- **Unreachable creators.** Repository maintainers whose contact information is stale, authors who have died, anonymous contributors. Funds should not vanish — held in trust, possibly donated to a fund supporting open knowledge work, or returned per stated policy.
- **Weighting algorithm.** How much does a single passage cited in a training corpus contribute, weighted against the larger document, weighted against other contributing sources? This is a methodological question we work through publicly with community input.
- **Ledger and audit.** Payouts are public (per the financial transparency tenet). Recipients are listed (with privacy options for those who don't want their names public).

We are explicit that this is a stated commitment from launch with implementation details refined over time. We will start with a transparent, simple, possibly-imperfect system and improve it openly. We err on the side of paying creators something rather than waiting for a perfect algorithm before paying anyone.

### What Happens at the Sale Endpoint

Profit-sharing applies to revenue Hylla, Inc. itself collects. Once training data is sold to a customer, that transaction is complete from Hylla's accounting standpoint. The customer's downstream revenue is theirs. Provenance manifests travel with the data so downstream relationships can exist if the buyer chooses.

## Strategic Approach: Open from the Start

The competitive concern: well-funded AI companies could fork Hylla, throw resources at it, and try to outpace us before we have a community.

Our answer: **community velocity is the moat, not source-code secrecy.**

By the time FAANG-scale efforts notice us, we have a community. By the time they try to clone, the community has invested in us. Wikipedia survived Google's Knol attempt. Stack Overflow survived multiple corporate competitors. Linux survived Microsoft. The pattern: open + community-led + early beats closed + secret + delayed.

Practical sequence:
1. Small internal team builds v0.1 (3-6 months of quiet build with a small corpus).
2. Ship v0.1 publicly when it does one specific thing well.
3. Develop everything else in the open from that point forward.
4. Build community over 1-2 years before commercial conversations.
5. Begin training data licensing once corpus is large enough to be valuable.
6. Continue scaling.

## What "Community-Driven AI Development" Means in Practice

We are not asking the community to build proprietary value for a company. We are asking the community to participate in shaping infrastructure that the entire field will benefit from.

We want community involvement in:

- **Connection assessment.** Domain experts rating whether surfaced connections are meaningful. Highest-value contribution and the hardest thing to do without community.
- **Corpus expansion.** Identifying important sources we haven't ingested yet, especially in underrepresented research traditions or non-English-language scientific publications.
- **Methodology refinement.** Improving connection discovery algorithms, ingestion pipeline, verification mechanisms.
- **Software contributions.** The Hylla binary itself, the Electron app, integration tools.
- **Critical examination.** Finding where the system goes wrong, makes erroneous connections, misses obvious ones. As valuable as positive contributions.

We treat community contribution as core, not adjunct. Decisions about methodology, weighting, what to ingest, and how to evaluate quality are made publicly with community input.

### Contribution Credits [FUTURE DIRECTION — NOT V1]

A planned mechanism: contributors who provide useful feedback (rating connection quality, flagging errors, providing domain expertise) earn retrieval credits — i.e., free access to higher-volume Hylla usage in exchange for contributions that improve the graph.

The challenge is gaming. AI-generated false reports, low-quality automated submissions, and other gaming strategies could ruin the graph if credits are simple to earn. The system needs heuristics — possibly AI-assisted — to weight the value of contributions, and to prioritize input from verified domain experts.

This is a v2+ feature noted as a goal so the community can help design it without gaming pressure. v1 has no credit system; contributions are voluntary and motivated by the goal itself.

## Hylla, Inc.'s Role

We are the maintainers of the canonical Hylla project and the operators of the hosted corpus. Our role:

- Steward the open-source codebase
- Operate the hosted infrastructure for those who choose to use it
- Negotiate publisher licenses to expand the public corpus
- Provide commercial offerings that fund operational costs
- Distribute profit-sharing payments to source creators
- Ensure project longevity through commercial sustainability

We do not own the community's contributions to methodology, connection assessments, or corpus design. Those are public goods. We benefit from them like anyone else.

Hylla, Inc. is a for-profit company with controlling decision-making by a select group. The first shareholder, in the sense of who we serve, is the public — but the actual corporate structure is conventional. Decisions are made by Hylla, Inc.'s leadership, informed by community input but not bound by it. The financial transparency means decisions are visible.

## Open Questions Tracker

This section explicitly tracks unresolved decisions. We work through these in conversation with the community and document the resolution as it happens.

### Settled-Pending-Confirmation

- **[H1]** Architecture: hylla binary unified across local and hosted modes. ✓ Settled.
- **[H3]** License: Apache 2.0 for everything Hylla, Inc. ships. ✓ Settled.
- **[H6]** Specialization principle: epistemic, not vertical. ✓ Settled.
- **[H7]** Graph structure: passage / document / concept node hierarchy. ✓ Settled at the conceptual level.
- **[H15]** Naming: just "Hylla," with disambiguation by context. ✓ Settled.
- **[H16]** Electron-first UI, non-developer audience. ✓ Settled.
- **[H17]** Open from the start, with quiet 3-6 month build to v0.1. ✓ Settled.

### Currently Open

- **[POSITIONING]** Choose framing for top-level positioning statement (Options A/B/C/D above, or rewrite).
- **[H2-A]** Author-vs-copyright-holder profit-sharing split: "pay both" is the principle; specific weighting is open.
- **[H2-B]** Payout thresholds and unreachable-creator funds policy.
- **[H2-C]** Weighting algorithm for contributions to revenue-sharing.
- **[H8-A]** Specific free-tier limits for verified academic users.
- **[H8-B]** Specific paid-tier pricing.
- **[H10]** Specific commercial API tier pricing.
- **[CIVILIAN-USE]** Whether to formalize a "no weapons systems" use policy or handle case-by-case.
- **[VECTOR-SEARCH]** Vector search backend choice.
- **[TELEMETRY]** What signals to collect (anonymized) for connection-quality refinement, and how to do it transparently.
- **[EXPERTISE-WEIGHTING]** How to identify and weight contributions of actual domain experts in connection-quality assessment without compromising privacy or creating gameable systems.
- **[CREDITS-V2]** Specific design for contribution-credits system.
- **[INGESTION-V2]** Whether and how to allow community-driven ingestion sponsorship in v2+ without enabling pay-to-influence.
- **[DGRAPH-SCALE]** Verify dgraph horizontal scaling claims at hundreds-of-millions-of-nodes scale; design fallback if scaling encounters limits.
- **[GRAPH-VERSIONING]** Single graph with versioned edges/nodes for repo history (cleaner semantics) vs. ID references between versions (lighter storage). Working assumption: single graph with versioning, revisit if scale forces it.

### Filled As Project Develops

- "What works today" / "what's experimental" sections — populate as v0.1 ships.

## What's Specifically Not in This Document

For investor-specific material, including financial transparency operational details, university-investor outreach approach, YC-application framing, comparable companies analysis, and traction expectations: see `hylla-investor.md`.

For the auth/metering service specification: see `hylla-cloud-auth.md`.

For Ro and Tillsyn (sibling Hylla, Inc. products): see `ro-project.md`, `tillsyn-project.md`, `license-server.md`.

## One-Line Summary

Hylla is structured, traceable, community-curated knowledge infrastructure designed for an era that needs better substrate than the open web — open source from the start, free for the community forever, sustainable through commercial offerings to those using it as industrial infrastructure, with profit-sharing to source creators as a stated tenet from launch.
