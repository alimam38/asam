# Skills Scout — 2026-12-14

_Window: Dec 13 – Dec 14, 2026 (UTC; a Sunday–Monday window). Sources: the Claude Code CHANGELOG, Releasebot's Anthropic feed and the Claude Desktop changelog; commits since Dec 13 to anthropics/claude-code, claude-plugins-official, anthropics/skills, modelcontextprotocol/servers and modelcontextprotocol/modelcontextprotocol (via Composio GitHub); new awesome-claude-code submissions (#3992–#4028); SerpAPI (3 calls: Google last-24h site:github.com skills/plugins/MCP, Google News, and a Google last-24h query for the education and lending lanes); built-in web search for each lane; GitHub repo metadata checks. Deduped against seen-index.md and skipped-log.md._

**Ask for Ali:** pick what to adopt. Anthropic was quiet again. This run's finds are community tools, so all are Tier 2–4. Top picks: **(1) Aegis: read Holdpane and WithHuman as reference designs** for the approval-gate pattern. Holdpane holds a risky command, shows what it would touch, and makes Cancel the default. WithHuman traces each tool call back to what caused it. Read them for the pattern; don't install them on your machine. **(2) Hub: try account-inventory.** It keeps a list of which keys and services each project uses, without storing the secret values, which fits the single-`.env` rule. **(3) Hypomone: bookmark Papermark's official plugin** for when the founding-member or capital packet needs a tracked data room.

---

## Official / Tier 1

Nothing new in the window. Claude Code is still on **2.1.346** (already in the index). The only claude-code commit is an automated `chore: Update mods/`. There were no commits since Dec 13 to claude-plugins-official, anthropics/skills or modelcontextprotocol/servers. The MCP spec repo got one docs-only commit (#3641, jsonc code blocks). A Releasebot snippet mentions "session continuity in Claude Code and new third-party admin controls" on Dec 12, but no Anthropic changelog confirms it yet, so it went to the skipped log as unverified.

---

## Aegis — governance / approval / audit patterns for agents

**1. Holdpane** (Claude Code mod)
- **What:** Holds risky Bash or PowerShell commands (`rm -rf`, `git reset --hard`, force-push, migrations). It works out, without running them, which files they would change or delete, then waits for Proceed or Cancel, with **Cancel already selected**. It is built for Windows and based on Anthropic's "Blast Radius" mod sample.
- **Why it matters:** Aegis already records governance-alert approvals (PR #8). This is a small, readable example of the step before that: show the impact, default to deny, and let a person approve. The same shape fits the Hypomone ledger (writes) and QBO postings.
- **Trust:** Tier 4. Apache-2.0, ★2, active Dec 13 ([repo](https://github.com/FlyinSteve/holdpane); submitted as awesome-claude-code [#4010](https://github.com/hesreallyhim/awesome-claude-code/issues/4010)).

**2. WithHuman** (withhuman-core)
- **What:** A runtime guard for Claude Code that fails closed. It traces each tool call back to what caused it: your request, or a file, web page or MCP result. It blocks calls that injected content steered. It hooks in at project, user or managed-settings scope, runs locally in Docker Compose, and masks secrets before it stores anything.
- **Why it matters:** "Which input caused this action" is the audit question Aegis and the governance-not-guardrails patent need answered. That makes this a useful reference for the Trust Index and FPS work, and for agents that read outside data (Populi exports, email, web).
- **Trust:** Tier 4. MIT, ★21, active Dec 13 ([repo](https://github.com/BobWithHuman/withhuman-core); [#3992](https://github.com/hesreallyhim/awesome-claude-code/issues/3992)).

**3. Boxdawn guard**
- **What:** A plugin that copies the project's files before each shell command, so `/boxdawn-guard:undo` can restore anything a command deleted or broke. A PreToolUse hook also blocks or asks about deletes outside the project, force-pushes and dropping a database, and gives its reason. It works across Claude Code, Codex, Copilot CLI and others. It doesn't cover `.git`, node_modules, databases, or files over 50 MB.
- **Why it matters:** Its undo feature is the "reversible by default" half of the approval pattern. It's the most practical of the three for day-to-day safety on scripts that touch the NAS or Dropbox.
- **Trust:** Tier 4. Apache-2.0, ★3, active Dec 14 ([repo](https://github.com/boxdawn/guard); [#4020](https://github.com/hesreallyhim/awesome-claude-code/issues/4020)).
- _Pick one:_ these three overlap with each other and with the security-guidance plugin you already have. Read 1 and 2 for design; consider installing 3 only if you want undo.

---

## Hub / Cowork / skill curation

**4. account-inventory** (Claude Code plugin)
- **What:** As you code, it keeps a Markdown list of the accounts, API keys, servers and service connections behind each project, without storing secret values. It includes an offline diagram viewer, a repo scanner, and checklists for removing a service.
- **Why it matters:** The hub keeps every key in one `.env`, but nothing records which lane, script or scheduled task uses which key. This would give you that map, useful for rotating keys and for the Gammon or Plumbline handoff, where someone else needs to know what's connected.
- **Trust:** Tier 4 ([repo](https://github.com/RheinSyntax/account-inventory); [#3996](https://github.com/hesreallyhim/awesome-claude-code/issues/3996)). Check what the scanner reads before pointing it at the hub.

**5. skill-check**
- **What:** A plugin that warns, in one line and without blocking anything, when an installed skill is out of date. It reads `metadata.source` and `metadata.version` in each SKILL.md and compares them with the upstream version and its commit history.
- **Why it matters:** For SKILL.md authoring (skill-forge), the useful part is the convention, not the tool: if your own skills carry `metadata.source` and `metadata.version`, any checker can track them. It's an increment over dont-forget-update (12-12).
- **Trust:** Tier 4. Apache-2.0, ★0 ([repo](https://github.com/louis8408/skill-check); [#4006](https://github.com/hesreallyhim/awesome-claude-code/issues/4006)).

---

## Turner / PBC — accounting tooling

**6. Rastrata**
- **What:** Open-source double-entry accounting for US small businesses. It comes with Claude Code skills for bookkeeping and plugin building, a local SQLite MCP server and a Go CLI. Its core ledger math is proved in Lean 4, and a reconciliation closes only at $0.00. Everything runs locally.
- **Why it matters:** It isn't a QBO replacement for Turner. It is a pattern for the Hypomone event/ledger spine and for PBC client books: a ledger whose rules are proved, exposed over MCP. It is also a comparison point for the "institutional software set" end goal.
- **Trust:** Tier 4. **AGPL-3.0** (copyleft; don't embed it in a product you'll sell), ★1, created Nov 27 ([repo](https://github.com/Gant-Street/rastrata); [#4015](https://github.com/hesreallyhim/awesome-claude-code/issues/4015)).

---

## Hypomone / Meridia — capital and member documents

**7. Papermark official plugins and skills**
- **What:** Papermark's own plugin and skills for Claude Code, Codex, Cursor, Grok Build and Gemini CLI. They drive Papermark's virtual data rooms and secure document sharing: sharing links, data rooms, and tracking who viewed what.
- **Why it matters:** Hypomone's founding-member survey, the Charter, and the capital-readiness packet for Keena will need a tracked, access-controlled place to share documents. Papermark is open-source and can be self-hosted, which fits the NAS posture.
- **Trust:** Tier 2/3. It's the vendor's own org, but MIT and ★3; repo pushed Dec 13 ([repo](https://github.com/papermark/skills)).

---

## Lanes searched, nothing new
- **Recess / K-12:** no new education connectors or skills. Results repeated Claude for Teachers and the Learning Commons connector (already logged).
- **Lending, Plaid, CDFI:** the one new launch was LMAX's MCP server for FX and crypto market data, which went to the skipped log. Banking MCP results (Nymbus, Narmi and Grasshopper, Blend Autopilot) are from earlier in 2026.
- **Populi / SIS, grants / KSW, NAS / Postgres:** nothing new in the window.
