# Product-Job-Search-Automation
Daily PM Jobs Digest — Agentic Job Search Automation

A Claude Code agent that runs daily, searches 9 job board sources, filters and scores senior PM roles against a personal CPO career framework, and delivers a curated digest by email. Built to solve a specific problem: traditional job boards return too much noise and require manual triage every day.


What it does

Each run the agent:


Loads previously seen job URLs from Gmail drafts to deduplicate against past results
Searches 9 job board sources with domain-anchored queries (not generic PM searches)
Validates each URL — dead links, duplicates, and already-closed roles are filtered before any enrichment
Enriches surviving roles: fetches the full JD, researches the company's funding stage, founders, and investor network
Applies a multi-gate quality filter based on a personal CPO career roadmap
Scores each surviving role 1–10 across location, stage, domain, seniority, and founder pedigree
Creates a Gmail draft (for deduplication memory) and sends the digest to a second email address via Gmail API



The filtering logic

Most job search tools filter on title and keywords. This agent filters on company quality — the underlying thesis being that the manager and sponsor quality matters more than the role title or domain.

Hard discard gates (in order)

Gate 0 — Known company list
Pre-evaluated companies are tracked as approved, already-applied, or disqualified. Disqualified companies (e.g. acquired, wrong domain, no network) are skipped before any processing.

Gate 1 — Domain blocklist
Hard kills: pure B2C consumer apps with no platform layer. Everything else is evaluated individually rather than killed by category — this was deliberately narrowed after observing that an overly broad blocklist produced an empty funnel.

Gate 2 — Funding recency
Series A or B with a round in the last 18 months, or Series C+ with a tier-1 VC (Sequoia, a16z, Accel, Index, Balderton, Lightspeed, GV). Elite large-cap companies (Stripe, Klarna, Datadog, Spotify) pass as "stability plays" regardless of funding date.

Gate 3 — Founder / manager pedigree
Requires at least one of: confirmed prior exit, tier-1 company background (Stripe, Datadog, Airbnb, Google, Meta, OpenAI), or tier-1 investor as proxy. If no founder data is findable and no tier-1 investor is present, the role is discarded.

Gate 4 — Location
Remote EU, worldwide remote, or Berlin/Lisbon hybrid only. Onsite outside Berlin, UK-only, US-only, or country-restricted remote roles are excluded.

Domain tier classification (affects score, not discard)

TierWhat qualifiesTier 1AI infrastructure, LLM tooling, inference, embeddings, RAG, agent infrastructure, AI workflow automation, developer tooling, fintech infrastructure with genuine platform architectureTier 2 (!)B2B SaaS with elite founders, fintech without AI layer, GTM/revenue tools, climate infrastructure — evaluated on founder/stage signalTier S (★)Elite large-cap stability plays — Stripe, Klarna, Datadog, Spotify, SAP, AdyenTier 3 (!!)Consumer SaaS, vertical SaaS in weak domains — only surfaces if digest is otherwise empty


Scoring model (1–10)

DimensionMax pointsLocation (remote EU / worldwide)3.0Stage (Series A/B = 2.0, Series C = 1.5, stability play = 1.0)2.0Domain tier (Tier 1 = 2.0, Tier 2 = 1.2, Tier S = 1.2)2.0Role seniority (Head/Director/Principal/Lead = 1.0, Senior PM = 0.7)1.0Founder pedigree (confirmed exit/tier-1 = 2.0, C-suite reporting = 1.5, investor proxy = 1.0)2.0Timeline urgency (EOR/Portugal eligible = +1.0, remote EU = +0.5)1.0Path bonus (Path A = +0.5, Path B = +0.3)0.5

Threshold for main digest: ≥ 5.0. Roles scoring 3.5–4.9 appear in a below-threshold section. Below 3.5 are omitted entirely.


Output format

📌 3 roles already in active pipeline (skipped) · 2 new opportunities below

──────────────────────────────────────────
🔵 PATH A · 8.5 | Principal PM, AI Platform | Company Name
📍 Remote EU · Series B · March 2026
💡 2-sentence strategic fit + founder signal
🔗 https://jobs.ashbyhq.com/...
──────────────────────────────────────────
⚫ PATH C (★ stability play) · 6.0 | Senior PM, Data | Klarna
📍 Remote EU · Public
💡 ...
🔗 ...
──────────────────────────────────────────

Below threshold:
Path A (!) · Senior PM · CompanyX · 4.5 · https://...

Generated: 2026-07-16 · 9 sources searched
Filtered out: 3 dead · 12 duplicates · 8 snippet-filtered · 2 pre-disqualified · 
5 domain-blocked · 9 stage-gated · 4 pedigree-gated · 6 no-path · 11 location-filtered
Above threshold: 2 roles


Job board sources searched


Ashby (AI-native + CoS roles)
Greenhouse (AI-native + CoS roles)
Lever (AI-native + CoS roles)
WeWorkRemotely
Himalayas
Remotive
jobs.berlin
englishjobs.de
Elite large-cap companies by name (Stripe, Klarna, Datadog, Spotify, SAP, Adyen, Revolut, N26, Booking.com)



Delivery mechanism

The agent uses two Gmail mechanisms in parallel:

Gmail MCP connector — creates a draft in elena.mostowowa@gmail.com. This draft serves as the agent's memory — the next day's run reads the last 5 drafts to extract seen URLs for deduplication.

Gmail API via Python (send_email.py) — sends the actual digest to a second email address. Authenticated with OAuth2 (token.pickle), so no manual approval needed on each run.


How to run

bashcd "Agentic Automation"
claude pm_jobs_digest_final.md

Runs the full agent in one command. Output appears in the terminal and the digest is emailed automatically.


What this demonstrates

Building this required making real product decisions about filtering logic, scoring weights, and what "quality" means in the context of a specific career strategy. The agent went through several iterations:


v1 — broad keyword search, high false positive rate (Hostaway, SoSafe, Cognigy all scored highly)
v2 — added domain blocklist, but too broad — killed legitimate fintech and B2B SaaS roles
v3 — narrowed blocklist to structural disqualifiers only, moved domain judgment to tier scoring
v4 — added pipeline awareness (agent now knows what's already been applied to), stability-play carve-out for large-cap employers, and urgency modifier reflecting real-world constraints


Each iteration taught something specific about the gap between filtering by category vs. filtering by company quality — which turned out to be the same insight that applies to any recommendation system built on sparse, heterogeneous signals.


Tech stack


Claude Code (agent runtime)
Claude claude-sonnet-4-6 (enrichment and scoring reasoning)
Gmail MCP connector (draft creation)
Python 3 + Gmail API OAuth2 (email sending via send_email.py)
9 web search sources via Claude's web search tool
