# Skills Scout — 2026-12-13

_Window: Dec 12 – Dec 13, 2026 (UTC; a Saturday–Sunday window). Sources: Tier 1 changelogs (Claude Code, claude.com/changelog, support release notes), commits since Dec 12 to anthropics/claude-plugins-official, anthropics/skills, anthropics/claude-code, modelcontextprotocol/servers and modelcontextprotocol/modelcontextprotocol (via Composio GitHub), SerpAPI (3 calls: Google last-24h site:github.com skills/plugins/MCP, Google News, Google last-24h lane query), built-in web search per lane, and GitHub repo metadata checks. Deduped against seen-index.md and skipped-log.md._

**Ask for Ali:** pick what to adopt. It's a quiet weekend: nothing new from Anthropic. Top picks: **(1) try Google's Elephant-Goldfish (EGM) plugin** on the next spec you write (Plumbline, Hypomone or a Gammon deliverable). It formalizes the "draft with context, review with fresh eyes" step in your Understand → Improve process; **(2) if Plumbline ends up needing a governed BI layer, look at the Sigma plugin**, which is now in the Claude Marketplace; **(3) bookmark Google's remote-MCP OAuth guide** for when the NAS MCP stack serves more than you.

---

## Official / Tier 1

Nothing new in the window. Claude Code is still on 2.1.346 (Dec 11, already in the index). The only claude-code commits are automated `chore: Update mods/`. There were no commits since Dec 12 to claude-plugins-official, anthropics/skills, or the MCP servers and spec repos, and no new claude.com changelog entries are indexed. News results only repeated items already logged (Duet rollout, the QuickBooks plugin, Skills over MCP, workload authorization grants, the cryptanalysis policy).

---

## Hub / SKILL.md authoring / product specs

**1. Google Elephant-Goldfish Model (EGM) plugin** _[backfilled — announced Oct 22, missed by earlier runs; repo pushed Dec 13]_
- **What:** An open-source plugin for Claude Code, Codex and Antigravity, with setup notes for Claude Cowork. An "elephant" agent that holds the full project context drafts the design doc. "Goldfish" subagents, which have no prior context, then review it in stages: comprehension, design critique, implementation readiness, and a synthesizer. `/egm-review-loop` lets you pick your own reviewers and standards for documents that aren't software specs. Install: `claude plugin marketplace add google/elephant-goldfish-model` then `claude plugin install egm@egm`.
- **Why it matters:** For product development and specs (taking ideas through gates), this is a ready-made version of your standing process: step 4 (expert-editor self-review) done by reviewers who can't share the author's blind spots. It also fits spec work across Plumbline, Hypomone and Gammon, and SKILL.md authoring (skill-forge), since you can review a skill draft with goldfish before shipping it. One caution: it overlaps with plugins you already load (`proposal-review`, `council`, `megapowers:independent-review`). Pick one review method rather than stacking all of them.
- **Trust:** Tier 2/3. It's a Google GitHub org repo, Apache-2.0, ~27k★, but the README says it is **not an officially supported Google product**. The "thousands of Google engineers use it" claim is Google's own ([repo](https://github.com/google/elephant-goldfish-model); coverage: [digitalapplied](https://www.digitalapplied.com/blog/google-elephant-goldfish-agent-design-review)).

---

## Plumbline — embedded analytics / semantic layer

**2. Sigma plugin now in the Claude Marketplace (blog ~Dec 12)**
- **What:** Sigma bundled its MCP server with skills it maintains into one Claude plugin. It lets Claude search and query governed Sigma data (data models, semantic definitions, workbooks) with Sigma permissions enforced, and build dashboards and apps. It pairs with "Send to Sigma", which turns a Claude dashboard draft into a governed Sigma workbook. Developer skills are open (`sigmacomputing/sigma-agent-skills`, Apache-2.0).
- **Why it matters:** For Plumbline (executive dashboard and Populi overlay), this is the pattern you're building: the AI answers from a governed semantic layer and permissions carry through to the answer. It's a reference design for Plumbline's semantic layer and FERPA scoping. Adopting it outright only makes sense if a client already runs a cloud warehouse (Snowflake, BigQuery and the like). Turner and Gammon don't, so treat it as a model to study, not a dependency.
- **Trust:** Tier 2, vendor announcement; listed at [claude.com/marketplace/plugins/sigma](https://claude.com/marketplace/plugins/sigma) ([Sigma blog](https://www.sigmacomputing.com/blog/sigma-plugin-claude); [skills repo](https://github.com/sigmacomputing/sigma-agent-skills)). Exact listing date unverified beyond the search index (~13h old at scan time).

---

## Aegis / Hypomone — governance, identity and audit for agents

**3. Google: securing remote MCP servers with per-user OAuth 2.0 + PKCE (guide, ~Dec 12)**
- **What:** A Google guide comparing five OAuth 2.0 options for remote MCP servers. Its core point: once an MCP server moves from local stdio to HTTPS and every caller shares one static API key or service account, you lose per-user permissions and audit trails. It recommends pre-registered 3-legged OAuth with PKCE against a corporate identity provider, and walks through a Python server on Cloud Run.
- **Why it matters:** For Aegis (audit trails, approvals) and the NAS/Docker MCP stack: Hypomone's governance gate and Plumbline's FERPA scoping both depend on knowing *which person* an agent acted for. The guide gives you the identity pattern to use before any NAS-hosted MCP server is exposed to staff or members. It complements Anthropic's workload authorization grants (Dec 8, already in the index), which cover the agent's own identity.
- **Trust:** Tier 2 (Google Developer forums / Cloud blog) ([guide](https://discuss.google.dev/t/how-to-secure-remote-mcp-servers-on-cloud-run-with-oauth-2-0-pkce/419309)). The Gemini-specific steps don't carry over to Claude; the OAuth pattern does.

---

## Practice ops — PBC tax lane (not in current-focus; surfaced so it isn't siloed)

**4. filedcom/opentax — open-source US federal tax engine built for agents**
- **What:** A single-binary CLI (macOS, Linux, Windows) meant to be run by AI agents, with all data kept local. It includes fix-loop commands against Form 1040 test cases.
- **Why it matters:** For PBC Management Services' tax practice: you could use it as a second, independent computation to check TaxAct returns during review, the way OpenAccountants (already in the index, Dec 6) covers the rules side. It is not a filing tool, so TaxAct stays the return of record.
- **Trust:** Tier 4 (AGPL-3.0, ★149, last push Dec 3; not formally verified) ([repo](https://github.com/filedcom/opentax)). Install with caution, and never feed it real client PII until it has been reviewed.

---

## Design / souvenir-ad production

**5. Adobe expands its AI-assistant connectors, including Claude (Dec 10)**
- **What:** Adobe announced expanded creativity and productivity capabilities for Claude (and Microsoft Copilot, and Meta's Muse). This run did not read the details of the post.
- **Why it matters:** For the monthly souvenir-booklet ads: the Adobe connector is already in your session toolset. Check whether the update adds layout or print-export features worth using in the Elder Hudson / Dr. Neal workflow.
- **Trust:** Tier 2, vendor blog ([blog.adobe.com](https://blog.adobe.com/en/publish/2026/12/10/adobe-expands-ai-assistant-connectors)). The feature scope here is unverified.

---

## Lanes searched, nothing new
- **Recess / K-12:** only Claude for Teachers coverage already in the index; no new K-12 MCP servers or skills in the window.
- **Meridia / Hypomone (fintech / lending / CDFI):** only older lending MCPs (Blend, nCino, LoanPro, Nymbus, Carrington), all seen or off-window.
- **Populi / SIS / FERPA:** only the ibl.ai higher-ed MCP guide and course pages (guide already seen Jun 22); no Populi-specific items.
- **Postgres / NAS / Docker MCP, KSW (grants / music), WayPoint:** nothing in window.

_SerpAPI: 3/3 calls used (key fetched via Dropbox; temp env copy deleted)._
