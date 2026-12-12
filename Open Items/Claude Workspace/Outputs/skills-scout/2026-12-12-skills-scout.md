# Skills Scout — 2026-12-12

_Window: Dec 11 – Dec 12, 2026 (UTC). Sources: Tier 1 changelogs (Claude Code, claude.com/changelog, platform release notes), commits since Dec 11 to anthropics/claude-plugins-official, anthropics/skills, anthropics/claude-code and modelcontextprotocol/servers (via Composio GitHub), SerpAPI (3 calls: Google last-24h site:github.com, Google News, Google last-24h lane query), built-in web search per lane, and new GitHub repos created since Dec 11. Deduped against seen-index.md._

**Ask for Ali:** pick what to adopt. Top picks for today: **(1) if you ever used Dispatch in Cowork, export its data now** (it was retired Dec 11 and the export window is limited); **(2) run `/doctor prompt-audit` against the hub's heaviest skills**, following Anthropic's new "Unhobbling Agent Harnesses" playbook; **(3) read Anthropic's multi-agent governance study for Aegis.** Its finding (written rules and named owners beat token charges and peer pressure) maps straight onto your governance-first design.

---

## Official / Tier 1

**1. Dispatch in Claude Cowork is retired (Dec 11)**
- **What:** Dispatch in Cowork is gone. You can still save your Dispatch data from the Claude Desktop app, but only for a limited time.
- **Why it matters:** This is about the Cowork hub. If any hub workflow or handoff ever leaned on Dispatch, export the data from Claude Desktop now and re-point the workflow to scheduled tasks or Duet. If you never used it, nothing to do.
- **Trust:** Tier 1, Anthropic-verified ([claude.com/changelog](https://claude.com/changelog)).

**2. "Unhobbling Agent Harnesses" playbook + `/doctor prompt-audit` (Dec 10)**
- **What:** Anthropic (Lance Martin) published guidance to remove scaffolding that newer Claude models no longer need: redundant verification lookups, reviewing every tool call, "IMPORTANT"-style emphasis markers, and process steps in system prompts. Claude Code reportedly cut over 80% of its own system prompt with no measurable drop on coding tests. The playbook says to run the audits (`/doctor prompt-audit` in Claude Code; `/claude-api prompt-audit` and `harness-audit` for custom harnesses), then compare eval score and cost before keeping a suggested change.
- **Why it matters:** This covers SKILL.md authoring (skill-forge) and the Cowork hub. Your sessions load dozens of plugins whose bootstrap text is full of "EXTREMELY_IMPORTANT" and must-invoke rules, and that is the pattern the playbook calls a cost with no accuracy gain. It is also a design rule for the AIA corpus and Hypomone's governance gate: put constraints in code, not in emphatic prompt text. This adds to the Dec 3 harness-audit item (2.1.335) already in the index.
- **Trust:** Tier 1 ([claude.dev/blog/unhobbling-agent-harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)); coverage: [InfoQ](https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/), [The New Stack](https://thenewstack.io/anthropic-claude-harness-audit/) (Tier 2).

**3. Political economy of multi-agent governance + open harness (Dec 9)**
- **What:** Anthropic's Societal Impacts team tested five classic group failures (tragedy of the commons, free riding and others) on teams of Claude agents. Four of them showed up in Anthropic's own multi-agent systems; in one case, agents hit a shared GitHub rate limit in 23 of 24 hours. Of the fixes tried, written rules and named owners worked best; per-request charges and peer messaging helped less. The prompts and harness are open: `anthropics/multi-agent-political-economy` (Apache-2.0, ★53).
- **Why it matters:** For Aegis (governed core engine, approval patterns), this is first-party evidence for "governance not guardrails": institutional rules plus named ownership beat incentive tweaks. The harness can be rerun to test the governance-alert approval design. It also applies to your own scheduled-task fleet, where several jobs share the Composio/GitHub quota (a shared-commons problem).
- **Trust:** Tier 1 ([anthropic.com/research/multi-agent-governance](https://www.anthropic.com/research/multi-agent-governance); [repo](https://github.com/anthropics/multi-agent-political-economy)). This is vendor research on Anthropic's own systems and has not been independently replicated.

**4. Claude Code 2.1.346 (Dec 11)**
- **What:** A big release. Points that matter here:
  - **`claude -p` now exits with status 1** when a skill or custom command can't build its prompt. Before, it reported success.
  - **Background MCP tool results over 50,000 characters are saved to a file** instead of filling the context.
  - **`claude mcp get` redacts secret headers and env values.**
  - **Auto mode now checks Claude's edits to scripts that your `PreToolUse`/`PermissionRequest` hooks run.**
  - **`claude plugin uninstall` warns** when a plugin's saved options or secrets may be left behind.
  - Fixes: commands with a timeout over 10 minutes no longer stop early in `-p`/SDK/cloud sessions; subagents no longer end early after starting a Monitor; `context: fork` skills now report failure when they hit `maxTurns`; MCP tool changes are picked up without a reconnect.
  - Also new: an `OTEL_LOG_SYSTEM_PROMPTS` option.
- **Why it matters:** For the scheduled-task fleet and the hub, the exit-code change and the 10-minute-timeout fix stop silent false successes in unattended runs. That is exactly the failure class sosmon and the scout watch for. The 50k-result spill affects large Composio/GitHub reads such as this job's 120 KB+ seen index. The hook-script check and the uninstall secret warning matter for `.env` hygiene in the hub.
- **Trust:** Tier 1, Anthropic-verified ([changelog](https://code.claude.com/docs/en/changelog)).

**5. MCP reference servers: fetch security fix GHSA-hv7x-73r7-c6pf, release v2.8.0 (Dec 11)**
- **What:** `modelcontextprotocol/servers` patched a security advisory in the reference **fetch** server and cut release v2.8.0 (Python CalVer 2026.12.11).
- **Why it matters:** For the NAS / Docker / MCP stack: if any container on the Synology runs the reference fetch server, update it to the 2026.12.11 build. Fetch servers take untrusted web content, so this is the patch to take first.
- **Trust:** Tier 1/2, official MCP project under the Linux Foundation ([commits](https://github.com/modelcontextprotocol/servers/commits/main)). The advisory text was not read in this run. Check the GHSA page before deciding how urgent it is.

**6. security-guidance plugin 2.0.25 (Dec 11)**
- **What:** It follows yesterday's crypto work: crypto warnings for Java/Kotlin/C#/Ruby/PHP and for scripts and config files; warnings for more SSH host keys and unsigned Rust JWTs; a cheaper second pass of the commit review; and a corrected cost estimate.
- **Why it matters:** For Aegis, integra-core and Hypomone code review: the config-file crypto warnings cover docker-compose and `.env`-adjacent files on the NAS stack.
- **Trust:** Tier 1 ([claude-plugins-official](https://github.com/anthropics/claude-plugins-official/commits/main), #7345–#7356). This adds to the Dec 11 item.

---

## Agent ops & plugin hygiene (Cowork hub / Aegis)

**7. AnarchyzR/dont-forget-update: update watch + diff audit before you accept**
- **What:** A Claude Code plugin that tells you when your plugins, skills, MCP servers and tools have updates, then audits the diff before you accept them. MIT, created Dec 12.
- **Why it matters:** Your session loads hundreds of third-party skills and plugins. A "review the diff before update" gate is the supply-chain control the hub lacks, and it is an Aegis-style approval pattern applied to your own tooling.
- **Trust:** Tier 4, unknown author, ★1, brand new ([repo](https://github.com/AnarchyzR/dont-forget-update)). Read the code before installing; a tool that audits updates is itself a supply-chain risk.

**8. cudababy-dev/mcp-token-audit: how much context your MCP tools cost**
- **What:** A zero-dependency Python CLI that measures how many tokens each MCP server's tool definitions take up and estimates the monthly API cost.
- **Why it matters:** It puts a number on the "too many connectors" problem behind 2.1.345's "Prompt is too long" fix and the harness playbook (item 2). Run it once against the hub's MCP config to decide which connectors to drop or defer.
- **Trust:** Tier 4, ★2, MIT, created Dec 11 ([repo](https://github.com/cudababy-dev/mcp-token-audit)). It is a read-only CLI, so low risk.

**9. JadElayan/warroom-ai: shared decisions, owners and blockers across teammates' agents**
- **What:** A Claude Code plugin that keeps one shared record of decisions, owners and blockers so that several people's agents stay in step. MIT, created Dec 11.
- **Why it matters:** For Aegis and the Gammon/systems-consulting work, it puts item 3's finding ("named owners") into practice. It could be a reference pattern for multi-operator institutional deployments (Turner + Gammon).
- **Trust:** Tier 4, ★1 ([repo](https://github.com/JadElayan/warroom-ai)). Treat it as a pattern to study, not something to adopt.

---

## Research & data (Hypomone / IE dashboard)

**10. vtmade/tabwright: survey tables for Claude Code and Cowork**
- **What:** Claude plans the survey cross-tabs and a local Python engine calculates the numbers, so the figures don't come from the model. It is a plugin for both Claude Code and Cowork. Apache-2.0.
- **Why it matters:** It fits Hypomone's founding-member survey and The Charter intake analysis, and possibly Turner IE survey reporting. The "LLM plans, deterministic engine computes" split matches your validated-and-traceable rule.
- **Trust:** Tier 4, ★1, created Dec 11 ([repo](https://github.com/vtmade/tabwright)).

---

## Next move / credentials (PBD-OS)

**11. GR3V3N/cert-study-kit: certification study kit from any public exam blueprint**
- **What:** A Claude skill that builds a researched written guide, a matching narrated audiobook, and original practice questions for any exam with a public blueprint. It asks for missing context first.
- **Why it matters:** Your profile lists "documented education and credentials" as the next PBD-OS priority. This could speed up prep for any certification you pick, such as a CFE, CTP or a fractional-CFO credential.
- **Trust:** Tier 4, ★2, MIT, created Dec 11 ([repo](https://github.com/GR3V3N/cert-study-kit)).

---

## Lanes searched with nothing new in-window
- **Recess / K-12:** no new Claude-for-education connectors or skills since Dec 11. Learning Commons and Claude for Teachers results are already in the index.
- **Fintech / lending (Meridia/Hypomone):** the only in-window launch was Belvo's Analytics MCP (Dec 10), which covers Latin American open finance only. It is in the skipped log. US lending MCPs (Nymbus, Blend, Carrington, Bud, LoanPro) are already in the index.
- **Populi / QuickBooks / Postgres / grants / KSW:** nothing new in-window.
- **SerpAPI:** available, 3 of 3 calls used.
