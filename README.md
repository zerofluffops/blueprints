# Zero-Fluff Ops — 42 Free Make.com & n8n Workflow Blueprints (2026–2027)

Production-ready, importable `.json` workflow templates with **early deterministic noise filters**, **BYO-key AI routing**, and verified **2026–2027 unit-economics math**.

> **Maintained by an Official n8n.io Published Creator:** [n8n.io/creators/zoyoe/](https://n8n.io/creators/zoyoe/)  
> **Interactive Tools:** [2026 Cost Calculator](https://zerofluffops.com/) · [Free Browser-Local JSON & Jan 2027 Shutdown Auditor](https://zerofluffops.com/audit) · [48h Migration Studio ($49 Audit / $399 Sprint)](https://zerofluffops.com/migrate) · [Newsletter (Substack)](https://zerofluffops.substack.com)

---

## Dec 2026 – Jan 2027 Automation & AI API Shutdown Calendar

Run any exported n8n, Make.com, or Pipedream `.json` through our **100% browser-local scanner** (zero bytes uploaded): **[zerofluffops.com/audit](https://zerofluffops.com/audit)**

| Cutoff Date | Platform / API Change | Impact | Migration Guide |
| :--- | :--- | :--- | :--- |
| **Dec 17, 2026** | **Pipedream Workflows & String** | **Already shut down** (accelerated from Mar 31, 2027; JSON export open until Apr 30, 2027 without secrets/OAuth/Data Stores) | [Emergency Migration](https://zerofluffops.com/compare/pipedream-alternatives-2026.html) |
| **Dec 31, 2026** | **Clay Legacy Plans** | Temporary access to Workflows, Audiences, Sequencer v2, MCP/CLI/API ends; forces dual-meter plans | [Clay vs Make/n8n](https://zerofluffops.com/compare/clay-vs-make-n8n-enrichment-2026.html) |
| **Jan 1, 2027** | **Google Custom Search API (`customsearch/v1`)** | Permanent hard shutdown | [Search Alternatives](https://zerofluffops.com/compare/google-custom-search-api-shutdown-alternatives-2026.html) |
| **Jan 1, 2027** | **Gemini 3.8 / 3.6 Flash** | Promotional API rates **double (2x)** | [2027 Cost Cliff](https://zerofluffops.com/compare/2027-ai-automation-cost-cliff.html) |
| **Jan 5, 2027** | **Zapier MCP** | Shifts to **2 tasks per successful tool call** | [Zapier MCP vs n8n](https://zerofluffops.com/compare/zapier-mcp-vs-n8n-mcp-server.html) |
| **Jan 6, 2027** | **OpenAI Legacy TTS (`tts-1`, `gpt-4o-mini-tts`)** | Hard API shutdown | [Client-Side Auditor](https://zerofluffops.com/audit) |
| **Jan 14, 2027** | **OpenAI `gpt-4o`, `gpt-4.1` & Fine-Tunes** | Hard API shutdown; migrate to `gpt-6-luna` router + cached prompts | [GPT-4o Shutdown Guide](https://zerofluffops.com/compare/openai-gpt-4o-gpt-4-1-shutdown-migration-2027.html) |
| **Jan 22, 2027** | **Anthropic `claude-opus-4-5`** | Model retirement | [Client-Side Auditor](https://zerofluffops.com/audit) |

---

## 2026–2027 Apples-to-Apples Unit Economics (USD/mo)

All numbers match our open pricing source of truth ([calculator](https://zerofluffops.com/)):

| Platform / Tier | Annual Billing | Monthly Billing | Included Allowance & Key Catch |
| :--- | :---: | :---: | :--- |
| **Self-Hosted n8n Community (VPS)** | **$6.00/mo** (small) / **$12.00/mo** (medium) | **$6.00/mo** / **$12.00/mo** | $0 license, unlimited executions (up to ~15,000 runs/mo on small VPS); you own Docker & backups |
| **Make.com Core** | **$12.00/mo** | **$16.00/mo** | 10,000 credits/mo (per module op; use Instant Webhooks & early filters) |
| **Make.com Pro** | **$21.00/mo** | **$29.00/mo** | 10,000 credits/mo + priority execution & custom variables |
| **n8n Cloud Starter** | **$22.00/mo** | **$26.00/mo** | 2,500 full workflow executions/mo (loops stay 1 execution) |
| **n8n Cloud Pro** | **$54.00/mo** | **$64.00/mo** | 10,000 full workflow executions/mo |
| **Zapier (10,000 tasks)** | **$129.00/mo** | **$193.50/mo** | Per-step billing + AI 1x/3x/5x multipliers + 2x MCP tax (Jan 5, 2027) |
| **Zapier (50,000 tasks)** | **$299.00/mo** | **$448.50/mo** | High-volume multi-step AI flows scale rapidly |

---

## Complete Library: 42 Ready-to-Import Blueprints (21 Make.com + 21 n8n)

| Date (Issue) | Workflow Blueprint | Make.com | n8n | Cost Math & Setup |
| :--- | :--- | :---: | :---: | :---: |
| `2026-12-15` (021) | Zero-Fluff Ops #021 — GPT-4o / GPT-4.1 Jan 14 Migration 2-Tier Router (gpt-6-luna + gpt-6.2-sol) | [Make JSON](blueprints/make/2026-12-15-issue-021-make.json) | [n8n JSON](blueprints/n8n/2026-12-15-issue-021-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-15-issue-021.html) |
| `2026-12-13` (020) | Zero-Fluff Ops #020 — Google Custom Search API Drop-In Replacement (Firecrawl + Apify Failover) | [Make JSON](blueprints/make/2026-12-13-issue-020-make.json) | [n8n JSON](blueprints/n8n/2026-12-13-issue-020-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-13-issue-020.html) |
| `2026-12-12` (019) | Zero-Fluff Ops #019 — monday.com AI Credit Offload & Loop Guard (Self-Hosted n8n) | [Make JSON](blueprints/make/2026-12-12-issue-019-make.json) | [n8n JSON](blueprints/n8n/2026-12-12-issue-019-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-12-issue-019.html) |
| `2026-12-11` (018) | Zero-Fluff Ops #018 — Power Automate AI Builder Offload & Confidence Gate (Self-Hosted n8n) | [Make JSON](blueprints/make/2026-12-11-issue-018-make.json) | [n8n JSON](blueprints/n8n/2026-12-11-issue-018-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-11-issue-018.html) |
| `2026-12-10` (017) | Zero-Fluff Ops #017 — Zendesk Legacy Bot Offload & Confidence Router (Self-Hosted n8n) | [Make JSON](blueprints/make/2026-12-10-issue-017-make.json) | [n8n JSON](blueprints/n8n/2026-12-10-issue-017-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-10-issue-017.html) |
| `2026-12-09` (016) | Zero-Fluff Ops #016 — HubSpot Breeze Credit Offload (Self-Hosted n8n VPS) | [Make JSON](blueprints/make/2026-12-09-issue-016-make.json) | [n8n JSON](blueprints/n8n/2026-12-09-issue-016-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-09-issue-016.html) |
| `2026-12-08` (015) | Zero-Fluff Ops #015 — Jira Rovo & Automation Offload (2-Tier BYO LLM Router) | [Make JSON](blueprints/make/2026-12-08-issue-015-make.json) | [n8n JSON](blueprints/n8n/2026-12-08-issue-015-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-08-issue-015.html) |
| `2026-12-07` (014) | Zero-Fluff Ops #014 — n8n v3 Pre-Upgrade Purged-Node Scanner & Health Guard | [Make JSON](blueprints/make/2026-12-07-issue-014-make.json) | [n8n JSON](blueprints/n8n/2026-12-07-issue-014-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-07-issue-014.html) |
| `2026-12-06` (013) | Zero-Fluff Ops #013 — BYO-Key AI Support Triage (Intercom Fin Alternative) | [Make JSON](blueprints/make/2026-12-06-issue-013-make.json) | [n8n JSON](blueprints/n8n/2026-12-06-issue-013-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-06-issue-013.html) |
| `2026-12-05` (012) | Zero-Fluff Ops #012 — OpenAI Dec 11 Migration & 2-Tier Responses API Router (n8n) | [Make JSON](blueprints/make/2026-12-05-issue-012-make.json) | [n8n JSON](blueprints/n8n/2026-12-05-issue-012-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-05-issue-012.html) |
| `2026-12-04` (011) | Zero-Fluff Ops #011 — Self-Hosted n8n + Firecrawl + BYO-Key LLM Research Pipeline | [Make JSON](blueprints/make/2026-12-04-issue-011-make.json) | [n8n JSON](blueprints/n8n/2026-12-04-issue-011-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-04-issue-011.html) |
| `2026-12-03` (010) | Zero-Fluff Ops #010 — L1 AI Support Triage & Confidence Gate (98% Savings vs Intercom Fin) | [Make JSON](blueprints/make/2026-12-03-issue-010-make.json) | [n8n JSON](blueprints/n8n/2026-12-03-issue-010-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-03-issue-010.html) |
| `2026-12-02` (009) | Zero-Fluff Ops #009 — BYO-Key B2B Lead Enrichment Waterfall (87% Savings vs Clay) | [Make JSON](blueprints/make/2026-12-02-issue-009-make.json) | [n8n JSON](blueprints/n8n/2026-12-02-issue-009-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-02-issue-009.html) |
| `2026-12-01` (008) | Zero-Fluff Ops #008 — 2-Tier AI Model Router (79% Token Cut) | [Make JSON](blueprints/make/2026-12-01-issue-008-make.json) | [n8n JSON](blueprints/n8n/2026-12-01-issue-008-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-12-01-issue-008.html) |
| `2026-11-30` (007) | Zero-Fluff Ops #007 — BYO-Key ClickUp AI Triage Gateway (n8n) | [Make JSON](blueprints/make/2026-11-30-issue-007-make.json) | [n8n JSON](blueprints/n8n/2026-11-30-issue-007-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-11-30-issue-007.html) |
| `2026-11-29` (006) | Zero-Fluff Ops #006 — Scoped MCP Tool Gateway (n8n Native MCP Server Trigger) | [Make JSON](blueprints/make/2026-11-29-issue-006-make.json) | [n8n JSON](blueprints/n8n/2026-11-29-issue-006-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-11-29-issue-006.html) |
| `2026-11-28` (005) | Zero-Fluff Ops #005 — OpenAI Agent Builder Replacement & ChatKit Backend (n8n) | [Make JSON](blueprints/make/2026-11-28-issue-005-make.json) | [n8n JSON](blueprints/n8n/2026-11-28-issue-005-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-11-28-issue-005.html) |
| `2026-11-27` (004) | Zero-Fluff Ops #004 — Credit-Free Notion Doc Summarizer (n8n Self-Hosted / Cloud) | [Make JSON](blueprints/make/2026-11-27-issue-004-make.json) | [n8n JSON](blueprints/n8n/2026-11-27-issue-004-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-11-27-issue-004.html) |
| `2026-11-26` (003) | Zero-Fluff Ops #003 — Credit-Saver Webhook Guardrail & Notion Approval Queue (n8n) | [Make JSON](blueprints/make/2026-11-26-issue-003-make.json) | [n8n JSON](blueprints/n8n/2026-11-26-issue-003-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-11-26-issue-003.html) |
| `2026-11-26` (002) | Zero-Fluff Ops #002 — AI Meeting Notes to Notion & CRM Logger (n8n) | [Make JSON](blueprints/make/2026-11-26-issue-002-make.json) | [n8n JSON](blueprints/n8n/2026-11-26-issue-002-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-11-26-issue-002.html) |
| `2026-11-25` (001) | Zero-Fluff Ops #001 — Zero-Panic Inbox & Lead Triage (n8n) | [Make JSON](blueprints/make/2026-11-25-issue-001-make.json) | [n8n JSON](blueprints/n8n/2026-11-25-issue-001-n8n.json) | [Guide & Math](https://zerofluffops.com/guides/2026-11-25-issue-001.html) |

---

## How to Import
- **n8n:** Workflows → `+ Add Workflow` → `⋯` Menu → **Import from File** → select any file from `blueprints/n8n/`.
- **Make.com:** Scenarios → `+ Create a new scenario` → `⋯` Menu → **Import Blueprint** → select any file from `blueprints/make/`.
- **Want Production Extras?** Grab all 42 `.json` files + **Global Slack Error-Handler Sub-Workflow** + **Hardened n8n Docker Compose (Postgres + OOM guards)** in one ZIP ($19 one-time): [Zero-Fluff Ops Pro Kit](https://zerofluffops.gumroad.com/l/2026-cost-cut-kit).

## License
MIT License — see [LICENSE](LICENSE). Free to use, adapt, and deploy in personal or client stacks.
