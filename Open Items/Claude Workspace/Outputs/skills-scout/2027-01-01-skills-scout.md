# Skills Scout — 2027-01-01

_Window: Dec 31 2026 → Jan 1 2027 (last ~24–36h). Sources: built-in web search, GitHub search and commit checks via Composio, the Claude Code CHANGELOG.md on GitHub, SerpAPI (3 calls, all `tbs=qdr:d`: one site:github.com skills/plugins query, one site:github.com MCP-by-lane query, one Claude/Anthropic general query). Deduped against seen-index.md by name and URL._

**Top pick:** the **mcp-understudy / mcp-diet / mcp-skill-guard** trio. Together they give Ali a cheap way to (1) catch when a connector he depends on changes its tools, (2) see which of his many connectors overlap and cost tokens, and (3) scan a skill or MCP config before adopting it. All three are brand-new, one-person repos, so treat them as patterns to copy or test, not as trusted installs.

## Official / Tier 1

1. **Handsontable Skills plugin (Anthropic-verified developer tier, Claude Marketplace).** Two skills from Handsontable: `handsontable` (the JavaScript data grid: React/Angular/Vue setup, cell types, sorting, filtering, formulas, v17 migration) and `hyperformula` (a headless spreadsheet formula engine for server-side calculations, pricing engines and what-if analysis). Install in Claude Code with `/plugin marketplace add handsontable/handsontable-skills` then `/plugin install handsontable-skills@handsontable-skills`; each skill is tagged to the product version it targets.
   **Why it matters:** Plumbline / IE dashboard (an editable grid inside the executive dashboard, e.g. budget or receivables tables); Hypomone (HyperFormula as a spreadsheet-style pricing and what-if engine that runs on the NAS without Excel); Turner FY27-28 budget model work.
   **Trust:** Tier 1 listing (claude.com/plugins, "Verified" developer tier). The listing date isn't shown; it surfaced in a last-24h crawl of the marketplace, so treat "new" as likely, not confirmed. → https://claude.com/plugins/handsontable-skills · https://handsontable.com/docs/vue-data-grid/skills-for-claude-code/

_Rest of Tier 1 is quiet:_ Claude Code is still 2.1.358 (Dec 24); no commits since Dec 31 00:00 UTC to anthropics/skills, claude-plugins-official, knowledge-work-plugins, k12-teacher-skills, or the MCP spec repo. Already-surfaced dates now close: the Claude Code experimental advisor turns off **Jan 5**; auto mode needs server-side checks from **Feb 16** (Claude Code ≥2.1.345, Desktop ≥19.9903.1).

## Connectors, MCP testing & the Cowork hub

2. **quant-vivek/mcp-understudy** (MIT, PyPI, CI; created Dec 31). Records what an MCP server declares (tools, schemas) into a JSON file you commit. `mock` serves that file as a local stand-in so agent tests run offline with no API keys; `verify` compares the live server to the file and fails the build on breaking changes (e.g. a lower max value, a result that can now be null, a tool that's no longer read-only).
   **Why it matters:** Plumbline and the Turner reporting skills lean on Populi and QuickBooks connectors that change under them (the old Intuit QuickBooks connector stops this month). A nightly `verify` would turn "the report broke" into "the connector changed on this date". Also a clean way to test scheduled tasks offline.
   **Trust:** Tier 4 — one author, day-old repo; MIT, has CI and a PyPI release. Read it before installing. → https://github.com/quant-vivek/mcp-understudy

3. **Tarik-ys/mcp-diet** (MIT, pure-Python stdlib, zero telemetry; Dec 31). Audits MCP server token bloat from your IDE configs, diffs manifests as a PR gate, benchmarks savings, and detects **overlapping tools across servers** (Jaccard similarity on tool names/verbs). Redacts secrets when reading configs.
   **Why it matters:** Cowork hub. This very run loaded three separate QuickBooks connectors (Intuit QuickBooks, QuickBooks Labs, Meridian) plus dozens of others — exactly the overlap and context cost this tool measures. Useful input for pruning connectors before the Feb auto-mode change and for the packaged-SaaS goal (lean connector sets per tenant).
   **Trust:** Tier 4 — new single-author repo. → https://github.com/Tarik-ys/mcp-diet

4. **Kairin666/mcp-skill-guard** (MIT, zero deps; Dec 31). Pre-install static scanner for MCP configs (`mcp.json`, `claude_desktop_config.json`), `SKILL.md` skills and rule files (`CLAUDE.md`, `AGENTS.md`). 30 rules mapped to OWASP Top 10 for LLM apps: hidden Unicode (zero-width, bidi, tag blocks), fake system delimiters, tool shadowing, Markdown-image data leaks, unpinned `npx -y`, root filesystem exposure, plaintext tokens. SARIF output for CI.
   **Why it matters:** the adoption step of this scout (the "ask") and skill-forge curation — a mechanical first pass before Ali adopts anything from this digest. Pairs with the SitePoint guide "How to Vet Claude Code Skills, Plugins, and MCP Servers Before You Install Them" (Jan 1; clone first, list contents, read everything that can execute).
   **Trust:** Tier 4 — a security scanner is itself code you run; read it first. → https://github.com/Kairin666/mcp-skill-guard · https://www.sitepoint.com/how-to-vet-claude-code-skills-plugins-and-mcp-servers-before-you-install-them/

## Aegis — governance, approvals & audit

5. **viakelso/kelso** (Apache-2.0; created Dec 29, pushed Jan 1). Open-source gateway that gives an agent "a login of its own": a separate broker holds the service credentials, and agents reach GitHub, GitLab, Atlassian, Slack, Google, Linear, Notion, any MCP server or raw HTTP through it with scoped access, approvals and audit. Docker Compose path.
   **Why it matters:** Aegis governance-alert approvals (same pattern: agent asks, a human approves, everything logged); the hub's single `.env` credentials file (a broker keeps raw keys out of agent reach — relevant to the SerpAPI/Dropbox key handling in this very job); NAS/Docker lane.
   **Trust:** Tier 4 — **no release yet, unsigned local builds, breaking changes expected**; the README itself says not to put credentials behind it that you can't rotate. Study, don't deploy. → https://github.com/viakelso/kelso

6. **kmm405sa-cyber/ctxproof** (MIT; Jan 1). Offline, deterministic verification CLI for AI-made code changes: 21 diff rules (secrets, disabled TLS, skipped tests, stale docs, removed symbols), plus **task contracts** whose claims come back `verified` / `refuted` / `unverified` from repository state rather than from what the agent said; emits state-bound evidence manifests and exit codes for CI.
   **Why it matters:** Aegis audit-trail thinking ("trust the evidence, not the agent") and the asam repo's own PR gates; the verified/refuted/unverified vocabulary maps onto Ali's "validated and traceable to source" standard.
   **Trust:** Tier 4 — new single-author repo, ★4. → https://github.com/kmm405sa-cyber/ctxproof

## NAS / self-hosted MCP infrastructure

7. **VitexSoftware/mcprack** (MIT; repo from Jul 2026, active Jan 1 — first time surfaced). Self-hosted MCP and LLM gateway plus server catalog: admins register MCP servers once, each user gets one aggregate endpoint through a per-user proxy and a ready-made client config (Claude Code/Desktop, Cline, others); credentials via **Vaultwarden**; OpenTelemetry; Debian packaging.
   **Why it matters:** NAS stack (Synology DS925+ / Docker): one endpoint for Ali's self-hosted MCP servers with secrets in a vault instead of `.env`; later, a per-tenant catalog model for Plumbline/Gammon.
   **Trust:** Tier 4 — small project (★6), Flask app; .deb-first, so Docker fit needs checking. → https://github.com/VitexSoftware/mcprack

## Claude Design / UI prototyping

8. **21st-dev/claude-code-plugin** (pushed ~Dec 31). One install adds the 21st.dev remote MCP server (`https://21st.dev/api/mcp`) and 21st skills to Claude Code: `find` real UI components, themes, templates, landing sections and logos with their code; `show` options for you to pick; `check` the UI Claude wrote; `taste_recall` / `taste_learn` remember your picks. Sign-in to 21st required.
   **Why it matters:** open item #5 (Claude Design / UI mockups) and the Plumbline and SAD-website UI work — component-grounded UI instead of from-scratch markup.
   **Trust:** Tier 2/3 — known component-marketplace vendor; account and possibly paid tiers apply. → https://github.com/21st-dev/claude-code-plugin

## Lanes searched, nothing new

- **Meridia / Hypomone (fintech & lending data):** only an increment (jflamb/fdic-mcp-server v3.1.0, new FDIC fields, Dec 26) and an unnamed FDIC+NCUA call-report MCP mention — both logged to skipped.
- **Recess (K-12):** no new US K-12/FERPA tools in window; non-US or off-fit items logged.
- **Populi / QuickBooks / grants / KSW:** nothing new beyond already-seen QuickBooks plugin news.
