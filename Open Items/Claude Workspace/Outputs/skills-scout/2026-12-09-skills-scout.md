# Skills Scout — 2026-12-09

_Scan window: Dec 8–9, 2026. Sources: Tier 1 changelogs (code.claude.com, platform.claude.com release notes, claude.com changelog), Intuit product pages, SerpAPI last-24h (3 calls: site:github.com skills/plugins/MCP, Google News Anthropic launches, lane MCP query), built-in web search per lane. Deduped against seen-index.md (794 lines) and skipped-log.md._

## Official / Tier 1

1. **Intuit QuickBooks plugin goes GA in Claude; old connector retiring (Dec 8)** — The beta QuickBooks plugin (connector + accounting/invoicing/payroll skills, "500+ capabilities") became the main Intuit QuickBooks plugin on Dec 8. New over the April connector: core bookkeeping (account setup, bank-feed review, bulk categorization, bills, reconciliation), with approve-before-save by default. Also new: **Intuit Accountant Suite in Claude** (separate beta plugin for accountants, US) and **QuickBooks Free** (free QBO plan started from Claude; 1 bank account). The old connector is renamed "[Retiring] Intuit QuickBooks" and sunsets early 2027; Intuit warns that running both makes Claude choose between duplicate tools.
   - *Why it matters:* Turner month-end/Talbot finance (QBO), PBC tax/consulting (Accountant Suite fits the accountant/fractional-CFO role), Gammon/systems-consulting engagements on Populi + QBO, Plumbline (QBO data). **Action:** this workspace currently has both an "Intuit QuickBooks" and an "Intuit QuickBooks Labs" connector loaded, which is the duplicate-tool situation Intuit warns about; confirm which is the new plugin and disconnect the retiring one.
   - *Trust:* Tier 1/2 — Intuit's own product page + Reuters headline; plugin listed in Claude Marketplace. [quickbooks.intuit.com/r/product-update/quickbooks-free-in-claude](https://quickbooks.intuit.com/r/product-update/quickbooks-free-in-claude/) · [Reuters via TradingView](https://www.tradingview.com/news/reuters.com,2026:newsml_P8N3Z20HF:0-intuit-announces-launch-of-quickbooks-intuit-accountant-suite-plugins-in-anthropic-s-claude/)

2. **Claude Code 2.1.340 (Dec 8)** — `lockedEffortLevel` in managed settings; Google sign-in for Vertex orgs managed in Enterprise Admin Console; warnings when an org-provisioned plugin can't install and when `claude -p` can't save its transcript; Gateway `managed.require_loaded_settings` + sign-ins/IP/user-agent in audit events; **startup warnings for four settings Claude Desktop stops accepting on Dec 17, 2026 (e.g. `chatTabEnabled`)**; live output for more cloud-session commands; Claude Tag Compliance-API record on first Slack-channel use. Accept-edits mode now asks before every `mv`.
   - *Why it matters:* Cowork/Claude Code lane and scheduled tasks (the `claude -p` transcript warning surfaces silent failures in headless runs like this scout); Aegis lane (audit events, locked settings = governance-by-config). Check the Dec 17 Desktop settings cutoff against the hub's managed settings.
   - *Trust:* Tier 1 — Anthropic-verified. [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog)

3. **Claude Platform release notes (Dec 8): workload authorization grants (beta) + Centralized Management GA + wider Compliance Activity Feed** — Managed Agents can call an OAuth-protected MCP server *as themselves* (agent identity), with no stored secret (access by request form). Centralized Management is out of beta (cross-org Admin API keys from admin.claude.com). Single-org Compliance API keys now return sign-ins/sign-outs and parent-org security changes (page until `has_more` is false).
   - *Why it matters:* Aegis (agent identity + audit trail is the governance pattern Aegis is built around); Hypomone/Plumbline (secretless agent→MCP calls to a self-hosted Postgres/NAS MCP, FERPA-friendly). Centralized Management/Compliance only matter at Enterprise scale (Turner, Gammon).
   - *Trust:* Tier 1 — Anthropic-verified. [platform.claude.com/docs/en/release-notes/overview](https://platform.claude.com/docs/en/release-notes/overview) · [request access](https://claude.com/form/workload-authorization-grants)

## Governance / audit (Aegis lane)

4. **Dark Reading: "Insecure vibe-coded MCP servers are jeopardizing the AI ecosystem" (Dec 8–9)** — Reports a Pluto Security audit finding that many publicly exposed MCP servers are poorly built and highly vulnerable.
   - *Why it matters:* Aegis + every lane that installs community MCP servers. It backs the scout's Tier-4 "install-with-caution" rule and the hostile fake-MCP-repo warning from 12-08. Read in full before adopting any community MCP server; prefer official/vendor servers (e.g., Intuit above, kisasa/populi-mcp with writes gated).
   - *Trust:* Tier 2 press reporting a vendor audit. Article body couldn't be fetched this run (site blocked the fetcher); summary is from the search snippet only. [darkreading.com](https://www.darkreading.com/vulnerabilities-threats/insecure-vibe-coded-mcp-servers-jeopardizing-ai-ecosystem)

## Lanes searched, nothing new in window
- **K-12 / Recess:** no new teacher-facing skills, MCP servers or Claude-for-education moves dated Dec 8–9.
- **Fintech / lending (Meridia/Hypomone):** lending/CU MCP hits (Nymbus, Bud, Omni-53, Allocore, Wolters Kluwer) all already seen; nothing new.
- **Populi / SIS / FERPA:** nothing new (populi-mcp surfaced 12-08).
- **Grants / KSW:** nothing new.
- **GitHub last-24h (skills/plugins/MCP):** only off-focus or already-seen repos; see skipped log.

---
**Ask (Ali):** pick what to adopt — (a) switch to the GA Intuit QuickBooks plugin and drop the retiring connector; (b) try Intuit Accountant Suite (beta) for PBC/fractional-CFO work; (c) request workload-authorization-grant access for Aegis/Hypomone agent identity; (d) check hub settings before the Dec 17 Desktop cutoff.
