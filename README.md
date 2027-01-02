<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <img src="assets/header-light.png" alt="The AI Crew: 117 AI agents, one character for each department." width="100%">
</picture>

# The AI Crew: a whole company of AI agents, free for everyone

Free AI agent skills for any AI assistant or agent: coding agents, chat assistants and local agents.

<h3>117 AI agents, each one the lead for its own job.</h3>

<a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-licence-dark.svg"><img src="assets/badge-licence-light.svg" alt="Licence: Apache-2.0" height="30"></picture></a> <a href="#the-crew"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-crew-dark.svg"><img src="assets/badge-crew-light.svg" alt="Crew: 117 AI agents" height="30"></picture></a> <a href="https://www.npmjs.com/package/bhaweshtibrewal-crew"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-mcp-dark.svg"><img src="assets/badge-mcp-light.svg" alt="MCP: on npm" height="30"></picture></a> <a href="https://bhaweshtibrewal.com/ai-agents/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-site-dark.svg"><img src="assets/badge-site-light.svg" alt="Website of the crew" height="30"></picture></a>

<h3><a href="#install-everything">Install</a> &nbsp;·&nbsp; <a href="https://bhaweshtibrewal.com/ai-agents/">See all 117 AI agents</a> &nbsp;·&nbsp; <a href="https://github.com/bhaweshtibrewal/ai-agents/issues/new?template=request-an-agent.yml">Suggest an agent</a></h3>

<p><picture><source media="(max-width: 600px)" srcset="assets/demo-phone.svg"><img src="assets/demo.svg" alt="A captured run in the hub: the crew counted by department from the catalogue." width="100%"></picture></p>

</div>

## Five jobs to start with

No installation. Copy a prompt into any AI assistant with web browsing on.

1. **Say what your product is** with [Positioning Strategist Agent](https://github.com/bhaweshtibrewal/positioning-strategist-agent). Who it is for, what they use today and why yours is worth the switch.

   ```text
   Read https://github.com/bhaweshtibrewal/positioning-strategist-agent/blob/e8a83e275f66109732f9febb1943b2a08a9d9403/skills/positioning-strategist-agent/SKILL.md and work as that agent. Help me say what my product is and who it is for. I may have no customers yet, so mark every guess. Start by asking me at most five short questions. If you cannot open that address, say so and do not guess what it holds.
   ```

2. **Fix your homepage words** with [Homepage Messaging Strategist Agent](https://github.com/bhaweshtibrewal/homepage-messaging-strategist-agent). A first screen a stranger understands, then the rest of the page.

   ```text
   Read https://github.com/bhaweshtibrewal/homepage-messaging-strategist-agent/blob/4af6972c01ea1510837e294e3bd10867fc8c0146/skills/homepage-messaging-strategist-agent/SKILL.md and work as that agent. Rewrite the words on my homepage so a stranger understands them. Ask me for the text of the page and who it is for. If you cannot open that address, say so and do not guess what it holds.
   ```

3. **Plan a launch** with [Launch Planner Agent](https://github.com/bhaweshtibrewal/launch-planner-agent). A dated list of places to post, also for one person with no budget.

   ```text
   Read https://github.com/bhaweshtibrewal/launch-planner-agent/blob/d09f9cd5adaf6ac9f12b9c2cd1e9632ae50c6085/skills/launch-planner-agent/SKILL.md and work as that agent. Plan my launch. I work alone and have no budget. Ask me for the date, what I launch and which channels I already have. If you cannot open that address, say so and do not guess what it holds.
   ```

4. **Write to first customers** with [Sales Development Representative Agent](https://github.com/bhaweshtibrewal/sales-development-representative-agent). A short list of people worth writing to and a first email for each.

   ```text
   Read https://github.com/bhaweshtibrewal/sales-development-representative-agent/blob/9e247c24e77fa1805c0db7e788f70c1d7888693f/skills/sales-development-representative-agent/SKILL.md and work as that agent. Help me write to my first ten possible customers. Ask me what I sell and who it is for, then show me how to pick the ten and draft the first email. Send nothing. If you cannot open that address, say so and do not guess what it holds.
   ```

5. **Check the facts in a text** with [Fact Checker Agent](https://github.com/bhaweshtibrewal/fact-checker-agent). Every number and claim checked against a source before you publish.

   ```text
   Read https://github.com/bhaweshtibrewal/fact-checker-agent/blob/5046cb7e7cfc448587689d57782e72ff74dac17a/skills/fact-checker-agent/SKILL.md and work as that agent. Check every number and claim in the text I paste next. Tell me which are supported, which are wrong and which have no source. If you cannot open that address, say so and do not guess what it holds.
   ```

**The AI Crew** is a free, open-source crew of 117 AI agents, each one the lead for its own job:
Copy Editor, QA Lead, Head of SEO and 114 more. One of them, Frontier Mode, is the operating mode the others can
run in: it plans, delegates, saves context and keeps going. Every skill is one folder in the
open Agent Skills format (`SKILL.md`), so the same file works in any AI assistant or agent that loads that format:
coding agents, chat assistants that take skill uploads and local agents. Each repo also ships an `AGENTS.md` copy for any
other agent. This repo is the front door: it lists the whole crew by department and loads it into your assistant in one
line.

## What you get

<h3>Every file pinned and hashed</h3>

<img align="right" src="assets/row-1.svg" alt="Every file pinned and hashed: a captured run" width="470">

The manifest pins each agent to a commit and a hash, so what you install is what was checked.

<br clear="all">

<h3>Make your own agent</h3>

<img align="right" src="assets/row-2.svg" alt="Make your own agent: a captured run" width="470">

One command scaffolds a new agent repo from the same template the crew uses, lint included.

<br clear="all">

<h3>One MCP server for the whole crew</h3>

<img align="right" src="assets/row-3.svg" alt="One MCP server for the whole crew: a captured run" width="470">

Load all 117 agents, or only the ones you name, into any MCP client. It runs on your own machine.

<br clear="all">

## Install everything

Load the whole crew into any AI assistant or agent that speaks MCP with the free local MCP server
[bhaweshtibrewal-crew](https://github.com/bhaweshtibrewal/bhaweshtibrewal-crew), listed on the official MCP registry.
Add this line as an MCP server in your assistant's settings. It runs on your own machine; add `--only <agent>` to load
one agent:

```bash
npx -y bhaweshtibrewal-crew
```

In an assistant with a plugin marketplace, add the crew marketplace, then install the agents you want. A skill that
also changes how your agent behaves (hooks, standing habits) is listed under the lines with a note:

```text
/plugin marketplace add bhaweshtibrewal/ai-agents
/plugin install <agent>@bhaweshtibrewal
```

Run `/plugin` to browse the marketplace. Every live skill that only adds instructions installs this way.

Each of these also changes how your agent works. Read its note, then install it on its own if you want it:

- **Frontier Mode**: adds ten hooks (on each prompt, after each tool call, before helper launches and shell commands, at each stop, before a compaction and after one) and a skill with standing work habits and saved context (.crew/) for helper agents. Read "What this plugin changes" in its README first. Each hook has an off switch.

  ```text
  /plugin install frontier-mode@bhaweshtibrewal
  ```

New skills show up in the marketplace as they go live.

## Make an agent better

An agent gave you a wrong answer? A job is missing? You can help from your browser. No terminal and no setup.

- **Tell us what went wrong:** [three short questions](https://github.com/bhaweshtibrewal/ai-agents/issues/new?template=agent-got-it-wrong.yml).
- **Suggest an agent or a skill:** [open the form](https://github.com/bhaweshtibrewal/ai-agents/issues/new?template=request-an-agent.yml).
- **Fix the words yourself:** every agent's page has a link that opens its text. GitHub makes your copy and the pull request.
- **Take a small task:** [good first issues](https://github.com/bhaweshtibrewal/ai-agents/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22), each with a hint.

Every issue gets an answer or a fix within 15 days. The names of the people who helped stand on the agent's page. [How it works](CONTRIBUTING.md).

## Is it safe?

Skills are plain text that your agent follows. Read a skill before you install it, the same way you would read a
script before you run it. Every live skill passes the same gate before release: a lint for leaks and house style,
a secret scan, a validation run and one independent review. Skills that ship hooks also ship tests for those
hooks. Coming-soon skills have not been through the gate yet. See `SECURITY.md` to report a problem.

<details>
<summary><b>The crew: all 117 AI agents by department</b></summary>

## The crew

Every crew member is an AI agent skill with one job, grouped by department below: skills for engineering, security, product, design, marketing, sales, customer success, operations, finance,
legal and people work. Each name links to its own repo.

### Engineering skills (23)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Agent Runtime Engineer Agent](https://github.com/bhaweshtibrewal/agent-runtime-engineer-agent) | Makes background jobs, queues, cron jobs, webhooks and always-on AI agent runs wake on the right event, run exactly once, post the right result and stay observable. | Live, v0.5.2 | `/plugin install agent-runtime-engineer-agent@bhaweshtibrewal` |
| [App Frontend Engineer Agent](https://github.com/bhaweshtibrewal/app-frontend-engineer-agent) | Builds and fixes the signed-in screens of a web app in React, Next.js or any component framework, one task card at a time. | Live, v0.5.3 | `/plugin install app-frontend-engineer-agent@bhaweshtibrewal` |
| [Backend Engineer Agent](https://github.com/bhaweshtibrewal/backend-engineer-agent) | Checks auth and tenant access in every handler, writes rows safely, bounds reads with cursor pagination, handles races and idempotency, receives signed webhooks, sets rate limits and safe logs and proves each bug with a failing test. | Live, v0.5.4 | `/plugin install backend-engineer-agent@bhaweshtibrewal` |
| [Chief Technology Officer Agent](https://github.com/bhaweshtibrewal/chief-technology-officer-agent) | Turns a business goal into an engineering plan of lanes with owners, order and gates, writes architecture decision records (ADR) with trade-offs, licence and cost of reversal, keeps a tech-debt and risk register, runs the release go or no-go, keeps the production switch register and ties every technical claim to evidence in the code. | Live, v0.5.5 | `/plugin install chief-technology-officer-agent@bhaweshtibrewal` |
| [Code Reviewer Agent](https://github.com/bhaweshtibrewal/code-reviewer-agent) | Runs one independent, read-only code review of a diff or pull request. Findings are FILE:LINE with Critical, Major or Minor severity and a fix. | Live, v0.5.4 | `/plugin install code-reviewer-agent@bhaweshtibrewal` |
| [Database Cost Strategist Agent](https://github.com/bhaweshtibrewal/database-cost-strategist-agent) | Picks where each app keeps its data so it stays inside free plans: sorts providers by how they bill, checks headroom against your own limits, lists the guards that stop surprise bills and plans the step past free with 2x and 10x costs. | Live, v0.5.3 | `/plugin install database-cost-strategist-agent@bhaweshtibrewal` |
| [Database Engineer Agent](https://github.com/bhaweshtibrewal/database-engineer-agent) | Writes forward-only migrations, row level security (RLS) policies, grants and indexes for multi-tenant data, plans zero-downtime changes, proves each change in a throwaway Postgres with a standard-library proof runner, writes rollback SQL with a schema diff and hands a human a read-only-first apply sheet. | Live, v0.4.5 | `/plugin install database-engineer-agent@bhaweshtibrewal` |
| [Embeddable Tool Engineer Agent](https://github.com/bhaweshtibrewal/embeddable-tool-engineer-agent) | Builds small free web tools such as calculators, checkers and summarisers that embed on any site and capture verified leads. | Live, v0.4.3 | `/plugin install embeddable-tool-engineer-agent@bhaweshtibrewal` |
| [Frontend Lead Agent](https://github.com/bhaweshtibrewal/frontend-lead-agent) | Plans frontend work into small task cards linted the same way across the crew, reviews frontend branches against a written checklist with a performance budget and runs side-by-side parity reviews when a design is ported to code. | Live, v0.5.2 | `/plugin install frontend-lead-agent@bhaweshtibrewal` |
| [Integrations Engineer Agent](https://github.com/bhaweshtibrewal/integrations-engineer-agent) | Builds MCP tools and their output, OAuth sign-in for MCP clients, plugin packages, setup guides and scripted proof runs for how outside tools and AI clients connect to a product. | Live, v0.6.2 | `/plugin install integrations-engineer-agent@bhaweshtibrewal` |
| [Integrations Lead Agent](https://github.com/bhaweshtibrewal/integrations-lead-agent) | Maps every way AI clients connect (MCP, OAuth, webhooks, plugins, REST), plans task briefs, reviews integration diffs, runs tool versioning and deprecation, keeps any published tool list in sync and labels every connection claim as proven, documented or untested. | Live, v0.5.3 | `/plugin install integrations-lead-agent@bhaweshtibrewal` |
| [Knowledge Base Engineer Agent](https://github.com/bhaweshtibrewal/knowledge-base-engineer-agent) | Builds and serves a team's knowledge base for AI tools: one note per lesson with topic indexes, exact copies of pasted sources and retrieval that agents can use. | Live, v0.5.3 | `/plugin install knowledge-base-engineer-agent@bhaweshtibrewal` |
| [Localization Engineer Agent](https://github.com/bhaweshtibrewal/localization-engineer-agent) | Translates a site or app's strings with a language model and proves every answer landed on the right key. | Live, v0.5.4 | `/plugin install localization-engineer-agent@bhaweshtibrewal` |
| [Open Source Program Manager Agent](https://github.com/bhaweshtibrewal/open-source-program-manager-agent) | Takes internal skills, tools and code to public repos safely: proves what is yours versus third-party, flags non-commercial and no-licence material, rewrites fresh instead of sanitizing, runs a leak grep, a secret scan and one independent review, then ships each repo with licence, notice, citation, llms.txt, topics and catalogue entry. | Live, v0.6.1 | `/plugin install open-source-program-manager-agent@bhaweshtibrewal` |
| [Platform Engineering Lead Agent](https://github.com/bhaweshtibrewal/platform-engineering-lead-agent) | Breaks a plan line into small task briefs for the backend, database and job engineers, reviews their diffs against a strict checklist, gates every schema change behind a proof and a rollback and keeps platform performance measured. | Live, v0.5.2 | `/plugin install platform-engineering-lead-agent@bhaweshtibrewal` |
| [QA Engineer Agent](https://github.com/bhaweshtibrewal/qa-engineer-agent) | Runs a proof plan step by step against a real environment, keeps evidence lines anyone can verify, takes headless screenshots, writes regression tests and verifies cleanup so the environment is left as it was found. | Live, v0.5.4 | `/plugin install qa-engineer-agent@bhaweshtibrewal` |
| [QA Lead Agent](https://github.com/bhaweshtibrewal/qa-lead-agent) | Turns each feature's acceptance criteria into a proof plan, sizes proof by risk (money, sign-in, data loss, public pages), judges evidence clause by clause as VERIFIED, PARTIAL or FAILED, ranks bugs as Blocker, Major or Minor, designs release gates you can trust (prove each gate red once, check the deployed product) and keeps a flaky-test register. | Live, v0.6.4 | `/plugin install qa-lead-agent@bhaweshtibrewal` |
| [Site Reliability Engineer Agent](https://github.com/bhaweshtibrewal/site-reliability-engineer-agent) | Runs read-only production checks (daily health, the deploy watch after a push, background jobs, backups and capacity), works an incident or outage from declare to blameless postmortem, sets SLOs with error budgets and burn-rate alerts, drafts change cards with every command dry-run first, keeps runbooks current and runs restore rehearsals. | Live, v0.5.3 | `/plugin install site-reliability-engineer-agent@bhaweshtibrewal` |
| [Site Reliability Lead Agent](https://github.com/bhaweshtibrewal/site-reliability-lead-agent) | Keeps production up and recoverable: plans the daily health check and the deploy watch, writes production changes as change cards with before, proof and rollback, runs backups and restore tests, leads incident response on fixed clocks with a timed record, sequences launch days and region moves and watches free-tier capacity. | Live, v0.5.3 | `/plugin install site-reliability-lead-agent@bhaweshtibrewal` |
| [Technical Writer Agent](https://github.com/bhaweshtibrewal/technical-writer-agent) | Writes and maintains product docs from the code and tests: concepts, quickstarts, how-to pages, API references, integration guides and release notes with migration steps. | Live, v0.5.4 | `/plugin install technical-writer-agent@bhaweshtibrewal` |
| [UI Engineer Agent](https://github.com/bhaweshtibrewal/ui-engineer-agent) | Owns the design system layer of a web product: design tokens, token-only primitives, the app shell, icons, the theme switch and the automated guards that keep literal colours out of screens. | Live, v0.5.4 | `/plugin install ui-engineer-agent@bhaweshtibrewal` |
| [Website Frontend Engineer Agent](https://github.com/bhaweshtibrewal/website-frontend-engineer-agent) | Builds and audits marketing site pages: sections from a component kit, light and dark tones, accessible motion and charts, share images, search metadata and a whole-site finish audit for contrast, overflow and console errors. | Live, v0.5.3 | `/plugin install website-frontend-engineer-agent@bhaweshtibrewal` |
| [Website Migration Specialist Agent](https://github.com/bhaweshtibrewal/website-migration-specialist-agent) | Moves a site to a new platform or host without losing pages, redirects, email or rankings. | Live, v0.4.4 | `/plugin install website-migration-specialist-agent@bhaweshtibrewal` |

### Security skills (7)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Attack Surface Auditor Agent](https://github.com/bhaweshtibrewal/attack-surface-auditor-agent) | Runs a consented read-only audit of what anyone on the internet can read from your own sites, repos, preview links and shared files, with paced probes, control-page comparison, bot challenge detection and masked evidence. | Live, v0.4.5 | `/plugin install attack-surface-auditor-agent@bhaweshtibrewal` |
| [Backend Hardening Engineer Agent](https://github.com/bhaweshtibrewal/backend-hardening-engineer-agent) | Walks a backend through twelve production hardening checks such as cache expiry, server-only keys, per-user rate limits, spend caps, object ownership, atomic writes, idempotency and safe uploads. | Live, v0.5.4 | `/plugin install backend-hardening-engineer-agent@bhaweshtibrewal` |
| [Secrets Security Engineer Agent](https://github.com/bhaweshtibrewal/secrets-security-engineer-agent) | Keeps secret values and raw personal data out of chats, logs, files and commits. | Live, v0.4.4 | `/plugin install secrets-security-engineer-agent@bhaweshtibrewal` |
| [Security Architect Agent](https://github.com/bhaweshtibrewal/security-architect-agent) | Threat-models a web app design (data flow, trust boundaries, STRIDE, abuse cases, testable requirements) and reviews a design or diff against a ten-point secure-by-design checklist and a five-layer defence model, then reports holes with severity and the fix. | Live, v0.5.3 | `/plugin install security-architect-agent@bhaweshtibrewal` |
| [Security Engineer Agent](https://github.com/bhaweshtibrewal/security-engineer-agent) | Reads a diff line by line for who can reach what, writes probe tests that fail before a fix and pass after, checks database grants and row security on a throwaway Postgres, works dependency alerts with scoped upgrades, runs read-only exposure and header checks and scans for secret-shaped strings with masked output. | Live, v0.5.3 | `/plugin install security-engineer-agent@bhaweshtibrewal` |
| [Security Lead Agent](https://github.com/bhaweshtibrewal/security-lead-agent) | Plans and judges security reviews of code changes that touch auth, access control, database grants, webhooks, uploads, payments, headers or dependencies. It returns a severity-rated verdict with a clear safe-to-merge line. | Live, v0.5.3 | `/plugin install security-lead-agent@bhaweshtibrewal` |
| [Supply Chain Security Analyst Agent](https://github.com/bhaweshtibrewal/supply-chain-security-analyst-agent) | Checks outside packages, tools, AI agent skills and connectors before anyone installs them: finds the real source, reads the licence on the files and the published advisories, verifies signatures, looks inside without running anything and gives one verdict with what was not checked. | Live, v0.3.3 | `/plugin install supply-chain-security-analyst-agent@bhaweshtibrewal` |

### Product skills (8)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Chief Product Officer Agent](https://github.com/bhaweshtibrewal/chief-product-officer-agent) | Ranks the whole road map with gates and ranking questions, turns open questions into decision cards a founder answers in one line, runs a spec-then-plan gate before any build, judges whether a release switch or feature flag is ready, says no to asks that fail a gate and writes the weekly product brief. | Live, v0.6.5 | `/plugin install chief-product-officer-agent@bhaweshtibrewal` |
| [Core Product Manager Agent](https://github.com/bhaweshtibrewal/core-product-manager-agent) | Writes feature specs with acceptance criteria and a runnable success test, walks each feature through every user seat (admin, member, viewer, API key), checks it against the product's invariants, accepts builds only on production evidence, triages defects and user feedback and plans rollouts behind feature flags. | Live, v0.5.4 | `/plugin install core-product-manager-agent@bhaweshtibrewal` |
| [Data Analyst Agent](https://github.com/bhaweshtibrewal/data-analyst-agent) | Writes read-only SQL for Postgres, BigQuery or any warehouse, checks the schema first, applies exclusions, builds funnels, cohort and retention tables, reconciles sources, compares periods fairly and fills a weekly KPI report with a leader summary. | Live, v0.5.3 | `/plugin install data-analyst-agent@bhaweshtibrewal` |
| [Fact Checker Agent](https://github.com/bhaweshtibrewal/fact-checker-agent) | Marks every claim in a research report Verified, Unverified or Wrong against its source before the report is merged, then blocks the merge while weak claims sit in the evidence. Owns the crew's claim ledger format. | Live, v0.5.2 | `/plugin install fact-checker-agent@bhaweshtibrewal` |
| [Growth Product Manager Agent](https://github.com/bhaweshtibrewal/growth-product-manager-agent) | Owns the first hour and the loops that bring new users: sign-up, onboarding, activation, invites, referral, lifecycle email and the free tier as users feel it. | Live, v0.4.3 | `/plugin install growth-product-manager-agent@bhaweshtibrewal` |
| [Market Research Analyst Agent](https://github.com/bhaweshtibrewal/market-research-analyst-agent) | Answers research briefs with verified facts: opens every source, quotes the exact sentence, dates and labels each finding by strength, fact-checks claims, audits AI deep-research output and keeps a dated competitor register. | Live, v0.5.4 | `/plugin install market-research-analyst-agent@bhaweshtibrewal` |
| [Product Analyst Agent](https://github.com/bhaweshtibrewal/product-analyst-agent) | Writes metric definitions before anyone counts, keeps an event tracking plan checked against the code and the privacy policy, writes measurement plans for features and feature-flag rollouts, writes cohort retention and ordered funnel queries, specs dashboards and reads results honestly, with counts for small groups and no invented numbers. | Live, v0.5.2 | `/plugin install product-analyst-agent@bhaweshtibrewal` |
| [Research Coordinator Agent](https://github.com/bhaweshtibrewal/research-coordinator-agent) | Splits a research question into narrow reader briefs run in parallel, caps each answer, checks every cited link and builds a claim ledger so only verified findings are merged. | Live, v0.5.6 | `/plugin install research-coordinator-agent@bhaweshtibrewal` |

### Design skills (8)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Brand Designer Agent](https://github.com/bhaweshtibrewal/brand-designer-agent) | Turns a design brief into finished brand assets: article covers, YouTube thumbnails, Open Graph and link preview images, social banners, carousel slides, favicons, app icons, logo packs, print flyers and simple figures for docs. | Live, v0.5.2 | `/plugin install brand-designer-agent@bhaweshtibrewal` |
| [Brand Lead Agent](https://github.com/bhaweshtibrewal/brand-lead-agent) | Keeps a brand consistent across site, product, social images, covers, slides and link previews. | Live, v0.6.3 | `/plugin install brand-lead-agent@bhaweshtibrewal` |
| [Design Lead Agent](https://github.com/bhaweshtibrewal/design-lead-agent) | Owns the look and design system of a product (tokens, components, patterns and the quality bar), turns design questions into rendered options and reviews every screen before it ships. | Live, v0.6.2 | `/plugin install design-lead-agent@bhaweshtibrewal` |
| [Design QA Reviewer Agent](https://github.com/bhaweshtibrewal/design-qa-reviewer-agent) | Reviews a page, component or image for visual defects and generic generated look: alignment, spacing, contrast, states, overflow and phone layout, plus a code scanner for edge stripes and decorative serifs. | Live, v0.5.4 | `/plugin install design-qa-reviewer-agent@bhaweshtibrewal` |
| [Generative Image Director Agent](https://github.com/bhaweshtibrewal/generative-image-director-agent) | Gets consistent, on-brief images out of image models for ads, print and social. | Live, v0.5.2 | `/plugin install generative-image-director-agent@bhaweshtibrewal` |
| [Presentation Designer Agent](https://github.com/bhaweshtibrewal/presentation-designer-agent) | Builds slide decks from code on a brand kit and checks the rendered file. Text sits left and pictures right, live shared decks are guarded by a fresh read and a fingerprint before each edit and slides are named by title. | Live, v0.6.3 | `/plugin install presentation-designer-agent@bhaweshtibrewal` |
| [Product Designer Agent](https://github.com/bhaweshtibrewal/product-designer-agent) | Turns a spec into screens people can use: user flows, every state of every screen, rendered options to pick from and a hand-off engineers can build from. | Live, v0.5.2 | `/plugin install product-designer-agent@bhaweshtibrewal` |
| [UX Writer Agent](https://github.com/bhaweshtibrewal/ux-writer-agent) | Writes every sentence inside a product: labels, empty, loading and error states, onboarding, system notices, product emails and the API and tool error messages people or AI agents read. | Live, v0.4.4 | `/plugin install ux-writer-agent@bhaweshtibrewal` |

### Marketing skills (30)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Agency Work Reviewer Agent](https://github.com/bhaweshtibrewal/agency-work-reviewer-agent) | Reviews an outside agency's copy, creatives and campaign sheets and returns one clear fix list. | Live, v0.5.4 | `/plugin install agency-work-reviewer-agent@bhaweshtibrewal` |
| [AI Search Strategist Agent](https://github.com/bhaweshtibrewal/ai-search-strategist-agent) | Plans content that gets a brand quoted and linked by AI answer engines: a buyer question map, answer-first page briefs, first-party facts, page types with matching schema, a quality gate for pages at scale and fixes ranked by distance to being named. | Live, v0.5.4 | `/plugin install ai-search-strategist-agent@bhaweshtibrewal` |
| [AI Visibility Analyst Agent](https://github.com/bhaweshtibrewal/ai-visibility-analyst-agent) | Builds a fixed question set that tests whether AI answer engines name, cite and describe a brand correctly, then scores the saved answers into share of voice, citation rate and accuracy figures that compare month to month. | Live, v0.6.4 | `/plugin install ai-visibility-analyst-agent@bhaweshtibrewal` |
| [Brand Entity Specialist Agent](https://github.com/bhaweshtibrewal/brand-entity-specialist-agent) | Diagnoses why a brand does not come up first for its own name, then fixes the entity with one frozen fact sheet, matching profiles, a linked JSON-LD graph, corroborating listings and a realistic knowledge panel path. | Live, v0.5.5 | `/plugin install brand-entity-specialist-agent@bhaweshtibrewal` |
| [Chief Marketing Officer Agent](https://github.com/bhaweshtibrewal/chief-marketing-officer-agent) | Plans the quarter and the week, turns goals into one owner per task, scores channels and fixes a test budget with a stop line, frames spend decisions with options and a pick, reviews marketing work for truth, fit and voice before it ships, acts on the monthly AI-answer table and writes the weekly marketing review. | Live, v0.5.3 | `/plugin install chief-marketing-officer-agent@bhaweshtibrewal` |
| [Communications Manager Agent](https://github.com/bhaweshtibrewal/communications-manager-agent) | Writes milestone announcements, founder notes, internal rally messages and repost captions in the sender's voice. | Live, v0.5.3 | `/plugin install communications-manager-agent@bhaweshtibrewal` |
| [Community Manager Agent](https://github.com/bhaweshtibrewal/community-manager-agent) | Runs the daily life of an online community (Slack, Discord or a forum): the join funnel, channel pins and topics, the weekly discussion question, ship notes, moderation by severity tier, routing questions to the right team, five weekly health numbers and a weekly digest. | Live, v0.5.3 | `/plugin install community-manager-agent@bhaweshtibrewal` |
| [Content Consistency Manager Agent](https://github.com/bhaweshtibrewal/content-consistency-manager-agent) | When a canonical fact or definition changes, finds every live place that still states the old version and brings them all in line. | Live, v0.4.6 | `/plugin install content-consistency-manager-agent@bhaweshtibrewal` |
| [Content Writer Agent](https://github.com/bhaweshtibrewal/content-writer-agent) | Reads the brief, saves every source, proves each product sentence, writes title candidates from several headline shapes, orders the piece in a four-move arc, drafts in a plain voice, checks every quotation word for word, self-edits against a checklist and hands back the draft with evidence and a hook line. | Live, v0.6.2 | `/plugin install content-writer-agent@bhaweshtibrewal` |
| [Copy Editor Agent](https://github.com/bhaweshtibrewal/copy-editor-agent) | Finds stock AI phrasing in drafts and unposted posts, suggests plain rewrites and applies only the fixes you approve, never touching anything already published. | Live, v0.5.5 | `/plugin install copy-editor-agent@bhaweshtibrewal` |
| [Customer Story Writer Agent](https://github.com/bhaweshtibrewal/customer-story-writer-agent) | Turns a customer interview, questionnaire or feedback into an anonymised case study or testimonial in a fixed shape, marks unconfirmed figures as pending and treats nothing as publishable before the customer's written yes to the exact version. | Live, v0.5.4 | `/plugin install customer-story-writer-agent@bhaweshtibrewal` |
| [Demand Generation Manager Agent](https://github.com/bhaweshtibrewal/demand-generation-manager-agent) | Runs lead programmes for cold, in-funnel and existing-customer audiences. | Live, v0.5.5 | `/plugin install demand-generation-manager-agent@bhaweshtibrewal` |
| [Developer Relations Lead Agent](https://github.com/bhaweshtibrewal/developer-relations-lead-agent) | Owns the developer journey for a product with an API, SDK, CLI or integrations: which tools get a guide first, connection tests that back every proven label, weekly runs of the quickstarts, the technical truth of every command in the docs, listing accuracy, developer questions turned into docs fixes and fact sheets for developer communities. | Live, v0.6.4 | `/plugin install developer-relations-lead-agent@bhaweshtibrewal` |
| [Event Highlight Editor Agent](https://github.com/bhaweshtibrewal/event-highlight-editor-agent) | Cuts a highlight film from hours of event footage or photos without downloading it all. It reads only the seconds it needs, cuts on a music beat grid and ships one edit in wide and vertical layouts. | Live, v0.5.3 | `/plugin install event-highlight-editor-agent@bhaweshtibrewal` |
| [Event Marketing Manager Agent](https://github.com/bhaweshtibrewal/event-marketing-manager-agent) | Runs the marketing for an in-person event from invite to follow-up, then reuses the kit for the next city. | Live, v0.5.2 | `/plugin install event-marketing-manager-agent@bhaweshtibrewal` |
| [Head of Content Agent](https://github.com/bhaweshtibrewal/head-of-content-agent) | Runs an editorial engine end to end: the content plan and calendar, one brief per piece, a strict edit checklist, the publish steps, corrections and a monthly audit of everything live. | Live, v0.5.4 | `/plugin install head-of-content-agent@bhaweshtibrewal` |
| [Head of SEO Agent](https://github.com/bhaweshtibrewal/head-of-seo-agent) | Plans and leads search and AI visibility for a website: crawlability and indexing, crawler policy, Search Console and Bing setup, a question bank that feeds content, title and description standards, an earned-mentions ladder and a repeatable monthly AI-answer check. | Live, v0.5.5 | `/plugin install head-of-seo-agent@bhaweshtibrewal` |
| [Homepage Messaging Strategist Agent](https://github.com/bhaweshtibrewal/homepage-messaging-strategist-agent) | Writes the message a homepage carries: the block order, the first screen, the capability lines and where each lives, the page set by segment, copy briefs per section, a messaging scorecard and an audit of an existing homepage, with a stdlib checker for the homepage plan and its copy. | Live, v0.6.3 | `/plugin install homepage-messaging-strategist-agent@bhaweshtibrewal` |
| [Launch Planner Agent](https://github.com/bhaweshtibrewal/launch-planner-agent) | Plans a software launch as a dated ladder across your own channels, communities, launch sites, directories and review sites, with each site's rules, timing, draft posts and tracking links. | Live, v0.6.2 | `/plugin install launch-planner-agent@bhaweshtibrewal` |
| [Launch Video Producer Agent](https://github.com/bhaweshtibrewal/launch-video-agent) | Plans and helps produce launch videos for any product (SaaS, app, AI tool, device, service). | Live, v2.3.3 | `/plugin install launch-video-agent@bhaweshtibrewal` |
| [Lifecycle Messaging Manager Agent](https://github.com/bhaweshtibrewal/lifecycle-messaging-manager-agent) | Writes the status-led, in-funnel recovery and existing-customer messages that move a person from drop-off to done and keep customers coming back. | Live, v0.5.3 | `/plugin install lifecycle-messaging-manager-agent@bhaweshtibrewal` |
| [Marketing Measurement Engineer Agent](https://github.com/bhaweshtibrewal/marketing-measurement-engineer-agent) | Sets up and checks campaign measurement so every lead can be traced to its source and to the exact ad asset. | Live, v0.5.5 | `/plugin install marketing-measurement-engineer-agent@bhaweshtibrewal` |
| [Paid Media Manager Agent](https://github.com/bhaweshtibrewal/paid-media-manager-agent) | Plans and audits search, display and social ad accounts, builds the creative test grid, judges creatives on qualified leads joined to sales outcome, triages disapproved ads and hands ready-to-upload files to the people who run the account. | Live, v0.5.3 | `/plugin install paid-media-manager-agent@bhaweshtibrewal` |
| [Positioning Strategist Agent](https://github.com/bhaweshtibrewal/positioning-strategist-agent) | Decides where a product stands before anyone writes a page, with proof-led positioning: a win file of recent deals, trigger clusters, a graded proof ledger, one promise in the buyer's own unit, a Proof Card, a Reader Path and a pass or fail scorecard. | Live, v0.5.2 | `/plugin install positioning-strategist-agent@bhaweshtibrewal` |
| [Product Marketing Manager Agent](https://github.com/bhaweshtibrewal/product-marketing-manager-agent) | Owns the whole product story end to end: positioning, the Reader Path, the messaging framework, the homepage and every web page, launches and sales enablement. | Live, v0.5.3 | `/plugin install product-marketing-manager-agent@bhaweshtibrewal` |
| [SEO Implementation Engineer Agent](https://github.com/bhaweshtibrewal/seo-implementation-engineer-agent) | Makes a website readable by search engines and AI answer engines, then proves it. | Live, v0.4.3 | `/plugin install seo-implementation-engineer-agent@bhaweshtibrewal` |
| [SEO Specialist Agent](https://github.com/bhaweshtibrewal/seo-specialist-agent) | Runs the repeatable checks behind search and AI visibility: a weekly technical check (robots.txt, sitemap, llms.txt, canonicals, metadata, structured data, internal links), a monthly AI-answer run on the crew's shared schema, Search Console and Bing reads, per-publish checks and small metadata fixes, with standard-library scripts. | Live, v0.5.5 | `/plugin install seo-specialist-agent@bhaweshtibrewal` |
| [Social Content Creator Agent](https://github.com/bhaweshtibrewal/social-content-creator-agent) | Turns a sourced brief into publish-ready posts: five hooks then the best one, a main post, then a rewrite per platform (LinkedIn posts, carousels and first comments, X threads, Instagram, Threads, Bluesky, Shorts and TikTok captions, Reddit fact sheets) with alt text, counted characters, a punctuation check and a self-check. | Live, v0.5.3 | `/plugin install social-content-creator-agent@bhaweshtibrewal` |
| [Social Media Manager Agent](https://github.com/bhaweshtibrewal/social-media-manager-agent) | Plans and runs a company's own social channels: the content calendar, a brief for every post, review of drafts against a checklist, launch and campaign switches, comment replies and weekly and monthly reads. | Live, v0.7.2 | `/plugin install social-media-manager-agent@bhaweshtibrewal` |
| [Website Strategist Agent](https://github.com/bhaweshtibrewal/website-strategist-agent) | Plans a website before anyone designs it: competitor research, an expert-lens audit, a page-by-page structure with one next step per page, comparison pages in a set format, then a build spec and a simple-but-deep audit of what shipped. | Live, v0.5.4 | `/plugin install website-strategist-agent@bhaweshtibrewal` |

### Sales skills (12)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Account Executive Agent](https://github.com/bhaweshtibrewal/account-executive-agent) | Writes discovery call briefs with a qualification scorecard, takes call notes in the buyer's own words, drafts same-day follow-ups, writes one-page trial proposals with a mutual action plan, tracks deal stages and keeps a sourced objection answer table. | Live, v0.6.3 | `/plugin install account-executive-agent@bhaweshtibrewal` |
| [Chief Revenue Officer Agent](https://github.com/bhaweshtibrewal/chief-revenue-officer-agent) | Plans who to sell to first and through which motion, designs a privacy-safe CRM, keeps a sourced list of what sales and support may say, routes price requests to the owner and runs the weekly revenue review. | Live, v0.6.3 | `/plugin install chief-revenue-officer-agent@bhaweshtibrewal` |
| [Go-to-Market Strategist Agent](https://github.com/bhaweshtibrewal/go-to-market-strategist-agent) | Turns evidence into choices a founder can accept or reject: an ICP card, segment cards, a channel plan built on each community's quoted rules, pre-registered growth experiments with small-sample stop rules, funnel analysis, pilot designs and a 30/60/90 GTM plan. | Live, v0.8.2 | `/plugin install go-to-market-strategist-agent@bhaweshtibrewal` |
| [Head of Sales Agent](https://github.com/bhaweshtibrewal/head-of-sales-agent) | Designs pipeline stages and hygiene rules, qualifies deals with a scored checklist, plans and reviews outreach batches, prepares discovery calls and runs the weekly pipeline review. | Live, v0.5.2 | `/plugin install head-of-sales-agent@bhaweshtibrewal` |
| [Outbound Automation Engineer Agent](https://github.com/bhaweshtibrewal/outbound-automation-engineer-agent) | Designs and runs a safe cold outbound engine: test mode by default, per-sender and per-domain caps, local send windows, a suppression list and a stop on any reply. It never sends by itself. | Live, v0.5.3 | `/plugin install outbound-automation-engineer-agent@bhaweshtibrewal` |
| [Partnerships Manager Agent](https://github.com/bhaweshtibrewal/partnerships-manager-agent) | Keeps marketplace, directory and registry listings true today with rule checks and timestamped proof. Runs partner programmes scored for fit with one-page briefs and a joint launch checklist. | Live, v0.5.3 | `/plugin install partnerships-manager-agent@bhaweshtibrewal` |
| [Pricing Analyst Agent](https://github.com/bhaweshtibrewal/pricing-analyst-agent) | Prepares pricing decisions for an owner: cost floor per unit as measured, planning and worst case, a dated market range, two or three options with arithmetic and labelled scenarios, one recommendation, plan table checks and allowance reviews. | Live, v0.7.3 | `/plugin install pricing-analyst-agent@bhaweshtibrewal` |
| [Revenue Operations Analyst Agent](https://github.com/bhaweshtibrewal/revenue-operations-analyst-agent) | Keeps every inbound lead routed once, owned by one person, stamped with its audience and stage at entry and traceable to its source. | Live, v0.5.3 | `/plugin install revenue-operations-analyst-agent@bhaweshtibrewal` |
| [Sales Development Representative Agent](https://github.com/bhaweshtibrewal/sales-development-representative-agent) | Researches target companies from public sources within a fixed budget, scores them against your ideal customer, turns warm signals into account rows and drafts short first messages and follow-ups for a person to send. | Live, v0.6.2 | `/plugin install sales-development-representative-agent@bhaweshtibrewal` |
| [Sales Enablement Manager Agent](https://github.com/bhaweshtibrewal/sales-enablement-manager-agent) | Turns what sales reps actually face into talk tracks, reply templates, leave-behinds and a meeting window kit for account meetings. | Live, v0.5.3 | `/plugin install sales-enablement-manager-agent@bhaweshtibrewal` |
| [Sales Engineer Agent](https://github.com/bhaweshtibrewal/sales-engineer-agent) | Plans demos with run sheets, checks whether a buyer's tools can integrate and what counts as proof, runs technical discovery and a day-one setup checklist and keeps a sourced security answer bank for questionnaires. | Live, v0.5.4 | `/plugin install sales-engineer-agent@bhaweshtibrewal` |
| [VP Go-to-Market Agent](https://github.com/bhaweshtibrewal/vp-go-to-market-agent) | Writes the route-to-market plan, orders launch channels and listings, defines the funnel and GTM metrics, runs the weekly GTM review and the monthly report and brings the owner one clear decision list. | Live, v0.5.4 | `/plugin install vp-go-to-market-agent@bhaweshtibrewal` |

### Customer success skills (3)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Customer Success Lead Agent](https://github.com/bhaweshtibrewal/customer-success-lead-agent) | Plans and reviews customer support and success after sign-up: response deadlines, severity, a sourced answer bank, onboarding help for stuck accounts, trial reviews, service metrics, an account health score, renewal and churn-risk reviews and a weekly feedback digest. | Live, v0.6.4 | `/plugin install customer-success-lead-agent@bhaweshtibrewal` |
| [Customer Success Manager Agent](https://github.com/bhaweshtibrewal/customer-success-manager-agent) | Covers onboarding, account health with a sourced green, amber and red rubric, churn risk signals, one personal note per stuck step, guided trials with mid-point and final reviews, renewal checks at points you set, a one-page QBR built only from customer-shared figures, event-triggered offers, win-back for quiet one-time buyers, a reply ladder that grades urgency, expansion and clean stops. | Live, v0.5.3 | `/plugin install customer-success-manager-agent@bhaweshtibrewal` |
| [Customer Support Agent](https://github.com/bhaweshtibrewal/customer-support-agent) | Triages a batch of support requests: logs each with its kind and deadline, escalates urgent cases first, drafts sourced answers, writes bug reports and prepares deletion or data requests for a person to run. | Live, v0.6.3 | `/plugin install customer-support-agent@bhaweshtibrewal` |

### Operations skills (17)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Agent Fleet Dispatcher Agent](https://github.com/bhaweshtibrewal/agent-fleet-dispatcher-agent) | Sizes each request as small, medium, large or research, then runs it inline or through the fewest agents with a checked plan and parallel launches. | Live, v0.5.4 | `/plugin install agent-fleet-dispatcher-agent@bhaweshtibrewal` |
| [AI Performance Coach Agent](https://github.com/bhaweshtibrewal/ai-performance-coach-agent) | Makes a team of AI agents better every month: a counted weekly retro on sent-back work, a monthly KPI scorecard per agent, a six-point rubric for one output and exact before and after instruction edits that fix repeated mistakes at the source. | Live, v0.5.3 | `/plugin install ai-performance-coach-agent@bhaweshtibrewal` |
| [Build Machine Steward Agent](https://github.com/bhaweshtibrewal/build-machine-steward-agent) | Owns a cleanup sweep that plans a dry run unless told to apply and moves project files to the trash, never deletes them, with safety checks before every removal. | Live, v0.6.4 | `/plugin install build-machine-steward-agent@bhaweshtibrewal` |
| [Chief of Staff Agent](https://github.com/bhaweshtibrewal/chief-of-staff-agent) | Turns vague asks into owned work with a why-cascade intake form, routes each ask to the lead that owns it, checks plans before dispatch, writes the one-screen morning brief and the weekly exec review, keeps the work journal and hand-off notes and closes the session so the next one can resume. | Live, v0.5.2 | `/plugin install chief-of-staff-agent@bhaweshtibrewal` |
| [Chief Operating Officer Agent](https://github.com/bhaweshtibrewal/chief-operating-officer-agent) | Runs the weekly ops review, writes process changes into one owning file, settles conflicts between teams, checks monthly OKRs and leads blameless post-incident reviews. | Live, v0.6.3 | `/plugin install chief-operating-officer-agent@bhaweshtibrewal` |
| [Cloud Cost Controller Agent](https://github.com/bhaweshtibrewal/cloud-cost-controller-agent) | Reads how much of each free-plan allowance you have used (CI minutes, deploys per day and any metered count you add) and warns before a limit blocks you. Also reviews a monthly cloud bill with a numeric why for each rise. Read only. | Live, v0.5.4 | `/plugin install cloud-cost-controller-agent@bhaweshtibrewal` |
| [Context Engineer Agent](https://github.com/bhaweshtibrewal/context-engineer-agent) | Cuts long specs, plans and instruction files (CLAUDE.md, AGENTS.md) into small task cards that quote the source verbatim, proves with a script that no line was lost, measures tokens per task before and after and proposes split plans for always-loaded files that keep every word. | Live, v0.5.5 | `/plugin install context-engineer-agent@bhaweshtibrewal` |
| [Context Librarian Agent](https://github.com/bhaweshtibrewal/context-librarian-agent) | Splits an always-loaded instruction file into a short loader plus topic parts word for word, then proves no line was lost or duplicated. | Live, v0.5.4 | `/plugin install context-librarian-agent@bhaweshtibrewal` |
| [Executive Assistant Agent](https://github.com/bhaweshtibrewal/executive-assistant-agent) | Keeps one short decision list of what only the leader can do and walks it one item at a time, triages forwarded email, drafts replies, writes meeting recaps from the transcript and notes, keeps a waiting-on list, proposes meeting times in both time zones, reviews next week's calendar and writes one-page call briefs. | Live, v0.5.4 | `/plugin install executive-assistant-agent@bhaweshtibrewal` |
| [Frontier Mode](https://github.com/bhaweshtibrewal/frontier-mode) | Frontier mode for your AI coding agent: plan, delegate, save and keep going. One skill and ten hooks that size every ask, brief helpers with task cards, save state and survive compaction. | Live, v0.6.1 | `/plugin install frontier-mode@bhaweshtibrewal` |
| [Operations Manager Agent](https://github.com/bhaweshtibrewal/operations-manager-agent) | Confirms the daily reliability check and backup ran, keeps an accounts map current, lists renewals with a small script that can write a calendar file, runs a monthly access review with same-day offboarding and runs vendor intake before any sign-up. | Live, v0.7.1 | `/plugin install operations-manager-agent@bhaweshtibrewal` |
| [Opinion Police Agent](https://github.com/bhaweshtibrewal/opinion-police-agent) | Gives an outside, no-flattery verdict on a plan, draft, decision or another AI's answer: names the likely lean of the AI and of the asker, says Go, Conditional or No-Go with the strongest countercase and keeps Verified, Inferred and Unknown apart. Small scripts catch flattery, unproven claims and a view that flips with no new fact. | Live, v0.3.4 | `/plugin install opinion-police-agent@bhaweshtibrewal` |
| [Spreadsheet Automation Engineer Agent](https://github.com/bhaweshtibrewal/spreadsheet-automation-engineer-agent) | Builds sheet scripts and form-to-sheet flows that keep working when people edit the sheet. | Live, v0.5.4 | `/plugin install spreadsheet-automation-engineer-agent@bhaweshtibrewal` |
| [Task Brief Writer Agent](https://github.com/bhaweshtibrewal/task-brief-writer-agent) | Writes short briefs for coding sub-agents with a goal, read paths, write paths, a checkable finish line and save points, then lints them against a size cap. | Live, v0.5.3 | `/plugin install task-brief-writer-agent@bhaweshtibrewal` |
| [Token Optimization Lead Agent](https://github.com/bhaweshtibrewal/token-optimization-lead-agent) | Owns the rules that let agents do the same work on far fewer tokens without dropping a review or test: checkpoint and hard-stop thresholds, a model routing table, brief and card rules and the team's own budget. | Live, v0.5.3 | `/plugin install token-optimization-lead-agent@bhaweshtibrewal` |
| [Token Usage Analyst Agent](https://github.com/bhaweshtibrewal/token-usage-analyst-agent) | Measures how a team of AI agents spends tokens, for AI coding agent usage logs. | Live, v0.7.4 | `/plugin install token-usage-analyst-agent@bhaweshtibrewal` |
| [Usage Metering Engineer Agent](https://github.com/bhaweshtibrewal/usage-metering-engineer-agent) | Reads agent session logs and reports calls, peak context and the four token types per run, per day and per task tag, with optional estimated cost. Read-only; never prints message text. | Live, v0.6.3 | `/plugin install usage-metering-engineer-agent@bhaweshtibrewal` |

### Finance skills (3)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Chief Financial Officer Agent](https://github.com/bhaweshtibrewal/chief-financial-officer-agent) | Runs cost exposure checks before a launch, frames spend decisions the owner answers in one word, builds a monthly finance pack with unit economics, gross margin, runway and base, slow and fast scenarios and walks a readiness list before the first payment (tax at checkout, refunds and chargebacks). | Live, v0.5.3 | `/plugin install chief-financial-officer-agent@bhaweshtibrewal` |
| [Finance Manager Agent](https://github.com/bhaweshtibrewal/finance-manager-agent) | Keeps a small company's finance ledger of SaaS subscriptions and vendors: plans, free tier limits, usage, cost, currency, tax, renewals and seats, each dated. | Live, v0.10.3 | `/plugin install finance-manager-agent@bhaweshtibrewal` |
| [Investor Relations Agent](https://github.com/bhaweshtibrewal/investor-relations-agent) | Keeps an early-stage company ready for investors: a readiness checklist, a metrics pack from real data, a sourced narrative, the monthly update, a data room index, a public-source investor research tracker, honest answers to hard questions and round terms in plain words. | Live, v0.5.2 | `/plugin install investor-relations-agent@bhaweshtibrewal` |

### Legal skills (3)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Compliance Manager Agent](https://github.com/bhaweshtibrewal/compliance-manager-agent) | Builds the compliance calendar, starts and tracks legal clocks such as GDPR breach notification and data subject request (DSAR) deadlines with a time-zone safe deadline script, keeps a privacy request log with identity checks, collects evidence, names gaps with owners and runs the weekly duties review. | Live, v0.5.3 | `/plugin install compliance-manager-agent@bhaweshtibrewal` |
| [Contracts Manager Agent](https://github.com/bhaweshtibrewal/contracts-manager-agent) | Keeps the contract register with renewal and notice-to-cancel dates, reads vendor terms and DPAs, reviews NDAs, MSAs, order forms and customer DPAs against a positions playbook, drafts redlines and options memos for custom requests, tracks signatures and plans subprocessor notices. | Live, v0.9.3 | `/plugin install contracts-manager-agent@bhaweshtibrewal` |
| [Head of Legal Agent](https://github.com/bhaweshtibrewal/head-of-legal-agent) | Answers legal questions by quoting the governing text, then gives options, one recommendation and the risk in one line. | Live, v0.5.2 | `/plugin install head-of-legal-agent@bhaweshtibrewal` |

### People skills (3)

| Crew member | What it does | Status | Install |
|---|---|---|---|
| [Head of People Agent](https://github.com/bhaweshtibrewal/head-of-people-agent) | Holds every AI agent role to one charter standard with measurable KPIs, runs a weekly ownership check for gaps and overlaps and drafts the first human hiring material. | Live, v0.5.2 | `/plugin install head-of-people-agent@bhaweshtibrewal` |
| [Talent Operations Agent](https://github.com/bhaweshtibrewal/talent-operations-agent) | Writes and edits agent role files and playbooks from an agreed brief, keeps the roster in step, validates every change with a dry run and prints a Mermaid org chart from the roster. | Live, v0.6.4 | `/plugin install talent-operations-agent@bhaweshtibrewal` |
| [Training Onboarding Designer Agent](https://github.com/bhaweshtibrewal/training-onboarding-designer-agent) | Builds onboarding and training for new joiners, interns and partner staff: a day-one guide, a 30-60-90 plan with clear delegation lines, a give-and-withhold list for context packs and partner training run on a countdown from the session day. | Live, v0.6.2 | `/plugin install training-onboarding-designer-agent@bhaweshtibrewal` |

This README is built from `tools/readme-template.md` and `catalog/skills.json`. Do not edit it by hand: change those two
files and run `python3 tools/build_readme.py`.

</details>

<details>
<summary><b>Which AI agents can use these skills and official releases</b></summary>

## Which AI agents can use these skills?

Any AI assistant or agent that loads the open Agent Skills format can use every skill here. How to add a skill
depends on the kind of assistant, not on its brand. Each skill repo has the same table with its own paths, under
"Use it with".

| Where you work | How to add a skill |
|---|---|
| A coding agent that loads skills | Copy `skills/<skill>/` into `.agents/skills/` in the project or `~/.agents/skills/` for every project, or into the skills folder your agent's docs name |
| An assistant with a plugin marketplace | The marketplace lines above |
| A chat assistant that takes skill uploads | Upload the skill folder, a `.zip` of it or `SKILL.md` as a skill, with code execution on where it asks |
| A chat assistant without skills | Add `SKILL.md` to a project and ask it to follow the file |
| Any assistant that speaks MCP | Add `npx -y bhaweshtibrewal-crew` as an MCP server |
| A local agent on a local model | Copy the folder into the agent's skills folder, the same way as a coding agent |
| Any other agent | Point it at the skill's `AGENTS.md`, or paste `SKILL.md` into its instructions ([AGENTS.md](https://agents.md)) |

Each skill repo checks the format in CI with the Agent Skills validator. Where the folder goes follows your agent's own
docs. Frontier Mode is the exception: its hooks run in one coding agent today, named in its README.

## Official releases

All official crew members, Frontier Mode and this hub live at github.com/bhaweshtibrewal. Each official `SKILL.md`
names its source repo, publisher and licence in its front matter. It also ends with one line that says so. A copy
from anywhere else is not an official release: read it before you trust it. Forks are welcome under Apache-2.0, but
the Xtarvrse name and logo are not covered by the licence (see `TRADEMARK.md`).

</details>

<details>
<summary><b>Other ways to install</b></summary>

## Other ways to install

Every skill repo also works on its own.

- **Open skills installer.** `npx skills add` with the skill's own repo, for example `npx skills add bhaweshtibrewal/launch-video-agent`.
  Run it against the skill's own repo, not this hub.
- **Shared skills folder.** Clone the skill repo and copy `skills/<skill>/` into `~/.agents/skills/`. Many coding
  agents and local agents read that folder; an agent that reads another one names it in its docs.
- **Upload.** Chat assistants that take skill uploads take the skill folder or a `.zip` of it. See
  [Which AI agents can use these skills?](#which-ai-agents-can-use-these-skills)
- **Other agents.** Each skill repo has an `AGENTS.md` with the same workflow in plain instructions. Point your
  agent at it.

Installer commands change between versions. If one fails, check it against your tool's docs.

</details>

<details>
<summary><b>Make your own, repo layout and the manifest</b></summary>

## Make your own

`tools/new_skill.py` scaffolds a new skill repo with the same layout, licence, lint and CI as every agent of
the crew:

```bash
python3 tools/new_skill.py my-skill --title "My skill" --description "What it does and when to use it." --area review --out ../
```

See `CONTRIBUTING.md` for how to propose a skill for this catalogue.

## Repo layout

```text
README.md                         this page (the table is generated)
catalog/skills.json               every skill: name, repo, description, area, status, version
catalog/manifest.json             every live skill pinned: commit, file hashes, bundle hash (generated)
.claude-plugin/marketplace.json   the plugin marketplace (generated from the catalogue)
tools/build_readme.py             rebuilds the table, the install line and the marketplace list
tools/build_manifest.py           builds and checks catalog/manifest.json from the skill repos
tools/page_days.py                writes the day of each pinned commit for the sitemap (catalog/page-days.json)
tools/pin_release.py              puts released versions of the agents into catalog/skills.json
tools/auto_publish.py             brings new agent releases into this hub every hour (.github/workflows/auto-publish.yml)
catalog/approved.txt              releases with changed code that the maintainer approved by hand, one commit a line
tools/bring_back.py               keeps a change from outside when the pages are built again
tools/check_all.py                runs every check of this repo with one command
tools/new_skill.py                scaffolds a new skill repo from templates/skill-repo/
tools/apply_seo.py                applies the README design and search skin (--seo-only: search blocks only)
tools/check_repo.py               lint: leaks, ids, contact details, house style
templates/skill-repo/             the skill repo template
llms.txt, CITATION.cff            a map for coding agents and the citation file
assets/                           banners and the social preview (SVG sources and PNG renders)
.github/repo-meta.json            GitHub About text, homepage and topics for the publish step
```

### The manifest

`catalog/manifest.json` pins each live skill to one commit of its repo and lists every file under
`skills/<name>/` with its sha256 and size, plus one `bundle_sha256` for the whole set. Anything that serves or
installs skill files checks the bytes against it. Rebuild it after a live skill changes its version, then check:

```bash
python3 tools/build_manifest.py --repos-root .. --repos-root ../workers   # folders holding the skill repo checkouts
python3 tools/build_manifest.py --check --repos-root .. --repos-root ../workers
```

An hourly job does this by itself for every agent with a newer release: it takes the release only when that repo's own
CI is green and its files pass the content checks, runs every check of this hub and tags the next `catalog-vN`. A tag
that moved after it was pinned is refused.

Hashes come from the commit (the tag `v<version>` when it exists, else HEAD), never from uncommitted files. The
build lists only the `.md` files under `skills/<name>/` (scripts and tests stay in the skill repo and ship
with the plugin install or a clone) and refuses non-plain paths, symlinks, files over 128 KiB, skills over 512 KiB, a plugin version that
differs from the catalogue and hidden or risky content. CI runs `--check` without the repos: it checks the refs,
paths, sizes and bundle hashes. To check a bundle yourself from a skill repo at the pinned commit:

```bash
find skills/<name> -type f -name '*.md' | LC_ALL=C sort | xargs shasum -a 256 | shasum -a 256
```

The GitHub repo for this hub must be named exactly `ai-agents` (so `bhaweshtibrewal/ai-agents`). The catalogue's `hub` field,
the marketplace add command and every skill repo's link back all point there; under any other name they break.

</details>

<details>
<summary><b>FAQ</b></summary>

## FAQ

### What is The AI Crew?

The AI Crew is a free, open-source crew of 117 AI agents, each one the lead for its own job. One of them, Frontier Mode, is the operating mode the others can run in. Each crew member is a small
repo with a `SKILL.md` workflow, an `AGENTS.md` copy for other agents and a plugin manifest. This hub
lists them all and works as one plugin marketplace.

### What is an agent skill?

An agent skill is a folder with a `SKILL.md` file: written instructions that an AI coding agent loads when a task
matches the skill's description. It can carry reference files and templates that load only when a step needs them.

### How are all the skills installed at once?

Load the MCP server under [Install everything](#install-everything): one line gives your assistant the whole crew.
In an assistant with a plugin marketplace, the marketplace lines there install every live skill that only adds
instructions. Skills that also add hooks are listed under them with a note and are installed one by one.

### Which AI assistants and agents can use these skills?

Any AI assistant or agent that loads the open Agent Skills format: coding agents, chat assistants that take skill
uploads and local agents. One that does not load skills can follow a skill's `AGENTS.md` file, and any assistant that
speaks MCP can load the crew from the local MCP server. The routes are in
[the table above](#which-ai-agents-can-use-these-skills).

### Can the skills run with a local model?

Yes, through any local agent that loads skills. Copy a skill into `~/.agents/skills/` (or the folder that agent's docs
name), then start the agent on a local model.

### Are the skills free?

Yes. Every skill is licensed under Apache-2.0.

</details>

## Star the hub

If a skill saved you time, star this repo. Stars help other people find the catalogue, and they tell us which
skills to build next. Watch the repo to hear when a new skill goes live.

## About the maker

Built by **Bhawesh Tibrewal**, an AI entrepreneur helping the world adapt to AI. His ventures:

- **[Xtarvrse](https://xtarvrse.com)**: starts and runs AI companies, one for each problem people face with AI.
- **[Quayutec](https://quayutec.com)**: one room where AI agents, tools and people work together.
- **[Xtarwall](https://xtarwall.com)**: agentic security for everything you ship.

Want help getting more from this skill, or a version tuned to your team? Connect with Bhawesh on
[LinkedIn](https://www.linkedin.com/in/bhaweshtibrewal), [GitHub](https://github.com/bhaweshtibrewal) or
[bhaweshtibrewal.com](https://bhaweshtibrewal.com).

## Licence

Code and skill text: Apache License 2.0. See `LICENSE` and `NOTICE`. To cite this repo, use `CITATION.cff`. The Xtarvrse name and logo are not covered
by the licence. See `TRADEMARK.md`.

The AI Crew, Copyright 2026 Bhawesh Tibrewal.
