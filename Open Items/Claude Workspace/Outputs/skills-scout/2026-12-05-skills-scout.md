# Skills Scout — 2026-12-05

_Window: Dec 3–5, 2026 (Sat run). Deduped against seen-index. SerpAPI unavailable — used built-in search only (key fetch blocked by the run's sandbox permissions; this run did not fail over it). GitHub recency layer used the Composio GitHub search (`created:>=2026-12-04`)._

## Official / Tier 1

1. **Claude Code 2.1.337 (Dec 4)** — `/plugin install <git address>` now takes `git@`, `https://` or `owner/repo` and turns the plugin on in one step. Skills get a **"Run in background"** option in Desktop, cloud and Remote Control sessions (`background: false` in frontmatter keeps a skill inline). Hooks now receive a `built_in` flag in MCP server details, which marks Claude Desktop's own servers that can run commands or control the computer. Plugins installed from another terminal or by a SessionStart hook load without `/reload-plugins`. Fix: `/loop` and other session-only scheduled tasks no longer run twice after a fork.
   - *Why it matters:* this is the skill-forge / plugin-curation lane and the scheduled-task fleet. One-step git install makes installing from the asam repo simpler. Background skills fit long runs like the scouts and report builders. `built_in` gives Aegis-style hooks a clean signal for telling Desktop's own powerful servers apart from third-party ones.
   - *Trust:* Anthropic-verified — [code.claude.com changelog](https://code.claude.com/docs/en/changelog)
2. **File checks for Inference hooks: beta (Dec 4, Claude Enterprise)** — your own AI-security server can now allow or deny some files members upload on claude.ai *before they are stored*. This extends the inference hooks first surfaced 11-06.
   - *Why it matters:* this is the Aegis governance lane: a pre-storage approval gate on documents. It's the same "governance, not guardrails" pattern applied to uploads, and a reference design for FERPA-sensitive files (Plumbline/Turner). It's live only on Enterprise, so treat it as a pattern to study, not a tool you can use today.
   - *Trust:* Anthropic-verified — [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)

## MCP building / skill authoring

3. **glassray/good-mcp-server** — an agent skill that audits an MCP server against a 22-item checklist (ok/partial/missing, with file and line). It then fixes the issues one at a time, flagging breaking changes first, and tests the result with fresh agents that see only the tool list. MIT, v0.1.0, ★~17, created Dec 3.
   - *Why it matters:* this is the MCP-server-building lane. It's a ready QA step before shipping the Populi/Plumbline connector or any Meridia data MCP. The "fresh-agent test" matches your evaluation-checklist habit.
   - *Trust:* Tier 4 — new repo from a small vendor (glassray.ai). Read the SKILL.md before installing.

## Meridia / integra-core data · Plumbline / Gammon

4. **zinggAI/zingg-agentic-entity-resolution** — skills and a Claude Code plugin that drive open-source Zingg (entity resolution / dedup / MDM) from one prompt to resolved entities. AGPL-3.0, created Dec 4. Comes from the official Zingg org (main repo ★1.28k, active).
   - *Why it matters:* matching records across sources is a recurring problem for you. Examples: Populi students ↔ QBO customers (cohort summary, Talbot receivables), FDIC/HMDA institution names in integra-core, and Hypomone member intake. It's a known engine with an agent front end, not a toy.
   - *Trust:* Tier 3 — known OSS org. **AGPL**: fine for internal use. Check the licence before embedding it in anything you package as SaaS (your retail/SaaS end goal).

## Product dev / GTM

5. **Lkzam/shipshape** — one skill that runs a pre-ship review board: a design engineer, a security engineer and a co-founder each review the project before launch. MIT, ★6, created Dec 4.
   - *Why it matters:* a lightweight gate for taking products through stages (Plumbline/Gammon packaging, Hypomone MVP). It overlaps your council skill, so compare it against that before adopting.
   - *Trust:* Tier 4 — unknown author, install with caution.

## Lanes searched with nothing new in window
- K-12 / Recess: no new in-window teacher-AI or Claude-in-education items (Claude for Teachers results are July reruns).
- Fintech / lending MCP (Hypomone): only repeats (Blend, Nymbus, Carrington, LoanPro, Wolters Kluwer).
- Populi / FERPA / grants: nothing new.

---
**Ask:** pick any to adopt. Suggested: (1) try 2.1.337 background skills on a scout run; (3) good-mcp-server as a pre-ship check for the Populi connector; (4) Zingg as an evaluation candidate for Populi↔QBO matching.
