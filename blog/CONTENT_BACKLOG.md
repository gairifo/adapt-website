# Adapt Systems — SEO Content Backlog

Articles are picked in priority order (P0 first). When published, move the entry to the "Published" section at the bottom with the publish date.

---

## Queue

### P00 — Growth Lab experiment AD-06: migration-pair pages (added 17 Nov 2026 — pick these before anything else)

> Experiment AD-06 (registry: `02 - Areas/Sales & Marketing/Growth Lab/experiments.json` in Pedro's vault). Hypothesis: one deep page per migration pair, with a worked per-screen effort/cost table, outranks generic blog posts and gets cited by AI answers. Control = the regular blog posts published in the same window. Each page MUST: target one "X to Y migration" query; include a "what moves automatically / what needs a human" table; an effort table per screen complexity tier (S/M/L/XL) with ranges, not promises; a short FAQ; a CTA to /replatforming-audit with `?utm_campaign=AD-06`. Clean-room wording only: work from client-owned inputs (schema, source code, PL/SQL, API contracts, screen recordings, official exports) — never "reverse engineering" and never parsing OML/FMB/proprietary model files. Tone on OutSystems: these are migrations TO OutSystems or inside the OutSystems estate — no anti-vendor framing.

- [x] **Mendix to OutSystems Migration: What Moves Automatically and What Doesn't**
  - Target keyword: `mendix to outsystems`, `mendix to outsystems migration`, `migrate mendix app`
  - Angle: our only proven public capability (automatic Mendix→OutSystems conversion). Unclaimed in search.
- [x] **OutSystems Traditional Web to Reactive: A Screen-by-Screen Migration Guide**
  - Target keyword: `outsystems traditional to reactive`, `traditional web to reactive migration`
  - Angle: the official Conversion Kit does not cover Traditional apps — fill the gap, help the ecosystem.
- [x] **OutSystems 11 to ODC: Migrating Your Data, Not Just Your Apps**
  - Target keyword: `outsystems odc data migration`, `o11 to odc migration`
  - Angle: the Conversion Kit has no data migration; explain the data path and effort.
- [x] **ASP.NET Web Forms to OutSystems 11: From Source Code to a Running App**
  - Target keyword: `asp.net web forms migration`, `web forms to low code`, `web forms to outsystems`
  - Angle: real measured scope example (anonymised public-sector app: 129 pages, ~110K LOC, 0 stored procedures) — no client name.


### P00b — Growth Lab experiment AD-12: clusters we already rank for (added 23 Nov 2026 — pick right after the AD-06 pages)

> Experiment AD-12 (registry: Growth Lab `experiments.json`). Evidence: Google Search Console, 3 months to 23 Nov 2026 — adapt-systems.com gets impressions at ~position 10 for VB6 queries (`vb6 migration` 16, `vb6 application support` 16, `visual basic 6 migration` 15, `is visual basic still used in 2026` 14, `vb6 modernisation` 8, `vb6 end of life`) and COBOL queries (`cobol modernization` 11, `what risks should organizations plan for during cobol modernization?` 9, `cobol migration`). Goal: move these to top 5. Same rules as AD-06: clean-room wording (rebuild from client-owned source code, schemas, data and observed behaviour — never decompiling compiled VB6 binaries or any proprietary format), effort tables with ranges not promises, short FAQ, CTA to /replatforming-audit with `?utm_campaign=AD-12`. Do not cannibalise: if a VB6/COBOL post already exists, deepen and update it instead of writing a new one.

- [ ] **VB6 in 2026: Support, End of Life and Your Migration Options**
  - Target keyword: `vb6 migration`, `vb6 application support`, `is visual basic still used in 2026`, `vb6 end of life`
  - Angle: answer "is VB6 still supported / still used?" honestly first, then the three paths (keep and contain, rewrite, rebuild from source with automation) with an effort table.
- [ ] **COBOL Modernization Risks: What to Plan For Before You Start**
  - Target keyword: `cobol modernization`, `cobol migration`, `what risks should organizations plan for during cobol modernization?`
  - Angle: the question people literally ask — a risk checklist (data, batch windows, business rules buried in code, testing/parity, skills), with how parity testing against the legacy system reduces each risk.

### P0 — High intent, direct commercial relevance

- [x] **The True Cost of Staying on OutSystems: A 5-Year TCO Analysis**
  - Target keyword: `outsystems cost`, `outsystems pricing`, `outsystems tco`
  - Angle: Model the 5-year cost of staying (AO growth, hiring niche devs, ODC migration) vs. exiting. Include a worked example.
  - Internal links: /outsystems

- [x] **Oracle Forms Migration: APEX vs Spring vs High-Code — How to Choose**
  - Target keyword: `oracle forms migration`, `oracle forms modernization`, `oracle forms to java`
  - Angle: Compare the three main exit paths. Position Adapt's AI factory as the fastest for high-code targets.
  - Internal links: /oracle-forms

- [x] **ColdFusion End of Life: What Are Your Options in 2026?**
  - Target keyword: `coldfusion end of life`, `coldfusion migration`, `coldfusion replacement`
  - Angle: Adobe's roadmap, the shrinking talent pool, realistic exit paths. Position Adapt for the high-code conversion.
  - Internal links: /coldfusion (once built)

- [x] **Why AI-Accelerated Replatforming Is 3–5× Faster Than a Manual Rewrite**
  - Target keyword: `ai migration`, `ai replatforming`, `automated code migration`
  - Angle: Explain how AI source parsing + target generation works (without giving away IP). Contrast with traditional SI approach. Use Adapt's factory as the proof point.
  - Internal links: /#how-it-works

### P1 — Long-tail, high-intent queries

- [x] **Mendix vs OutSystems in 2026: Which Low-Code Platform Should You Stay On (or Leave)?**
  - Target keyword: `mendix vs outsystems`, `mendix alternative`, `outsystems alternative`
  - Angle: Honest comparison. Both have exit triggers. Position Adapt as the exit partner for either.
  - Internal links: /outsystems, /mendix (once built)

- [x] **How to Build a Business Case for Legacy Migration (Template Included)**
  - Target keyword: `legacy migration business case`, `replatforming roi`
  - Angle: Provide a downloadable framework. Board-level framing: cost of inaction vs. cost of migration.
  - Internal links: /#process

- [x] **.NET Framework 4.x End of Support: Migration Paths to .NET 8+**
  - Target keyword: `.net framework migration`, `.net framework end of life`, `.net 4 to .net 8`
  - Angle: Microsoft's support timeline, what breaks, realistic effort estimates, Adapt's AI-accelerated path.
  - Internal links: /dotnet-framework (once built)

- [x] **AngularJS to React Migration: A Step-by-Step Guide for Enterprise Teams**
  - Target keyword: `angularjs migration`, `angularjs to react`, `angularjs end of life`
  - Angle: Component-by-component migration strategy. Emphasize no big-bang cutover.
  - Internal links: /angularjs (once built)

- [x] **COBOL Modernization in 2026: Options Beyond "Just Rewrite It"**
  - Target keyword: `cobol modernization`, `cobol migration`, `cobol replacement`
  - Angle: The mainframe skills cliff. Why rewrites fail. AI-assisted extraction of business rules.
  - Internal links: /cobol (once built)

- [x] **Visual Basic 6 Migration: Why Companies Are Finally Moving in 2026**
  - Target keyword: `vb6 migration`, `visual basic 6 replacement`, `vb6 to .net`
  - Angle: The Windows compatibility ticking clock. Modernization options ranked by effort.
  - Internal links: /vb6 (once built)

### P2 — Thought leadership, brand building

- [x] **The Replatforming Decision Matrix: When to Stay, When to Exit, When to Modernize in Place**
  - Target keyword: `replatforming decision`, `application modernization strategy`
  - Angle: Framework for CTOs. Not every system needs a full rewrite. Help readers self-assess.

- [x] **What Happens When Your Low-Code Vendor Gets Acquired**
  - Target keyword: `low code vendor risk`, `low code lock in`
  - Angle: Mendix/Siemens, OutSystems PE ownership, Power Platform licensing changes. Vendor risk is real.

- [x] **PowerBuilder Migration: A Practical Guide for Enterprises Still Running PB Apps**
  - Target keyword: `powerbuilder migration`, `powerbuilder modernization`
  - Angle: The shrinking talent pool, compatibility issues, realistic exit paths.
  - Internal links: /powerbuilder (once built)

- [x] **How We Use AI to Parse Legacy Codebases (Without Hallucinating Business Logic)**
  - Target keyword: `ai code migration`, `llm code conversion`
  - Angle: Technical credibility piece. Explain the difference between "ask GPT to rewrite" and deterministic AST-level parsing with AI-assisted generation.

- [x] **OutSystems ODC Migration: What Customers Need to Know**
  - Target keyword: `outsystems odc`, `outsystems developer cloud migration`
  - Angle: ODC is itself a forced migration. Why not migrate to something you own instead?
  - Internal links: /outsystems

- [x] **The Hidden Costs of Low-Code: Licensing, Lock-In, and the Talent Tax**
  - Target keyword: `low code hidden costs`, `low code disadvantages`
  - Angle: Balanced analysis. Low-code has real benefits — but the costs compound. Adapt helps when the math flips.

- [x] **Enterprise Application Portfolio Rationalization: A CTO's Guide to Deciding What to Migrate**
  - Target keyword: `application portfolio rationalization`, `application modernization roadmap`
  - Angle: Not everything needs to move. Framework for triage: retire, retain, replatform, rebuild.

- [x] **ServiceNow vs Custom Development: When Does It Make Sense to Build Instead of Buy?**
  - Target keyword: `servicenow alternative`, `servicenow vs custom`
  - Angle: Platform-as-a-service can become its own lock-in. When does custom make more sense?

- [x] **How to Evaluate a Replatforming Partner: 10 Questions CTOs Should Ask**
  - Target keyword: `replatforming partner`, `migration vendor evaluation`
  - Angle: Buyer's guide. Position Adapt's approach (audit first, fixed price, phased) as the gold standard.

- [x] **Legacy Migration Risks: How to Avoid the 5 Most Common Failures**
  - Target keyword: `legacy migration risks`, `application migration failures`
  - Angle: Pattern-match from real engagements (anonymized). Big-bang cutover, feature-parity obsession, ignoring data migration, no equivalence testing, underestimating change management.

---

## Published

<!-- Move articles here when published. Format: -->
<!-- - [x] **Title** — published YYYY-MM-DD, slug: /blog/slug -->

- [x] **ASP.NET Web Forms Migration to OutSystems 11: From Source Code to a Running App** — published 2026-12-14, slug: /blog/aspnet-web-forms-migration
- [x] **OutSystems 11 to ODC: Migrating Your Data, Not Just Your Apps** — published 2026-12-07, slug: /blog/outsystems-odc-data-migration

- [x] **The True Cost of Staying on OutSystems: A 5-Year TCO Analysis** — published 2026-06-23, slug: /blog/outsystems-tco-analysis
- [x] **Oracle Forms Migration: APEX vs Spring Boot vs High-Code — How to Choose** — published 2026-06-23, slug: /blog/oracle-forms-migration-options
- [x] **ColdFusion End of Life: What Are Your Options in 2026?** — published 2026-06-29, slug: /blog/coldfusion-end-of-life-2026
- [x] **Why AI-Accelerated Replatforming Is 3–5× Faster Than a Manual Rewrite** — published 2026-06-29, slug: /blog/ai-accelerated-replatforming
- [x] **Mendix vs OutSystems in 2026: Which Low-Code Platform Should You Stay On (or Leave)?** — published 2026-07-17, slug: /blog/mendix-vs-outsystems-2026
- [x] **How to Build a Business Case for Legacy Migration (Template Included)** — published 2026-07-17, slug: /blog/legacy-migration-business-case
- [x] **.NET Framework 4.x End of Support: Migration Paths to .NET 8+** — published 2026-08-10, slug: /blog/dotnet-framework-migration
- [x] **AngularJS to React Migration: A Step-by-Step Guide for Enterprise Teams** — published 2026-08-10, slug: /blog/angularjs-migration-to-react
- [x] **COBOL Modernization in 2026: Options Beyond "Just Rewrite It"** — published 2026-10-16, slug: /blog/cobol-modernization-2026
- [x] **Visual Basic 6 Migration: Why Companies Are Finally Moving in 2026** — published 2026-10-16, slug: /blog/vb6-migration-guide
- [x] **The Replatforming Decision Matrix: When to Stay, When to Exit, When to Modernize in Place** — published 2026-10-19, slug: /blog/replatforming-decision-matrix
- [x] **What Happens When Your Low-Code Vendor Gets Acquired** — published 2026-10-19, slug: /blog/low-code-vendor-acquisition-risk
- [x] **PowerBuilder Migration: A Practical Guide for Enterprises Still Running PB Apps** — published 2026-10-26, slug: /blog/powerbuilder-migration-guide
- [x] **How We Use AI to Parse Legacy Codebases (Without Hallucinating Business Logic)** — published 2026-10-26, slug: /blog/ai-legacy-code-migration
- [x] **OutSystems ODC Migration: What Every Customer Needs to Know** — published 2026-11-02, slug: /blog/outsystems-odc-migration
- [x] **The Hidden Costs of Low-Code: Licensing, Lock-In, and the Talent Tax** — published 2026-11-02, slug: /blog/low-code-hidden-costs

- [x] **Enterprise Application Portfolio Rationalization: A CTO's Guide to Deciding What to Migrate** — published 2026-11-09, slug: /blog/application-portfolio-rationalization
- [x] **ServiceNow vs Custom Development: When Does It Make Sense to Build Instead of Buy?** — published 2026-11-09, slug: /blog/servicenow-vs-custom-development
- [x] **OutSystems Traditional Web to Reactive: A Screen-by-Screen Migration Guide** — published 2026-11-30, slug: /blog/outsystems-traditional-to-reactive-migration
- [x] **Mendix to OutSystems Migration: What Moves Automatically and What Doesn't** — published 2026-11-23, slug: /blog/mendix-to-outsystems-migration
