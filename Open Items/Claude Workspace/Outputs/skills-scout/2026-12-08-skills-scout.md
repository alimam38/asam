# Skills Scout — 2026-12-08

Window: Dec 6–8, 2026. Deduped against seen-index.md (checked by name and by URL). SerpAPI: 3 of 3 calls used. The site:github.com last-24h query returned nothing, so GitHub coverage comes from the GitHub search API (repos created since Dec 6) plus built-in web search.

## Official / Tier 1

- **Claude Code 2.1.339 (Dec 7)** — a large release. These are the parts that touch your setup:
  - **Scheduled-task fix:** recurring tasks no longer skip a run after a resume or restart, and no longer fire extra times on `*/11` and `*/55` schedules. This matters directly to your scout, sweep and report fleet.
  - **Plugins:** `/plugin install <name>@<marketplace>` now installs at user scope right away, and open sessions pick up newly installed plugins without `/reload-plugins`.
  - **Remote Control:** it now asks in the terminal before turning on by default. If you had set `disableRemoteControl: true`, you have to remove it to get Remote Control back. New sessions at claude.ai/code get a folder picker.
  - **Auto mode:** a warning that its built-in safety check is ending, plus a heads-up for hooks that edit tool input. It now asks you more often instead of refusing. This bears on how approvals work in Aegis's governance lane.
  - **Mods:** `$.model.complete`/`stream` accept messages, tools and a `from` option that continues a conversation from its cached prefix.
  - **Fixes:** `CLAUDE.md` imports now load when a comma or period follows; worktrees are no longer removed mid-workflow; Stop hooks no longer get a stale `last_assistant_message`.
  - Lanes: Claude Code / Cowork, scheduled tasks, plugin curation. Trust: Anthropic-verified — [changelog](https://code.claude.com/docs/en/changelog).

## Populi / SIS (Plumbline, Turner, Gammon engagement)

- **kisasa/populi-mcp (v0.4.0, `@kisasa/populi-mcp` on npm)** — an MCP server for **Populi API v2**, separate from the InquiryInstitute populi-mcp surfaced 2026-07-02.
  - **What it does:** it is read and search by default. A `populi_write` tool (create, update, delete) only turns on when you set `POPULI_ALLOW_WRITES=true`. Uploads and downloads are confined to one folder you configure. The listing recommends testing with a sandbox API key.
  - **Why it matters:** the write-off-by-default design matches your governance-first rule. It is the most direct ready-made Populi connector seen so far for Plumbline, Turner reporting (cohort summary, weekly payments) and the Gammon Populi + QuickBooks engagement. Point it at a sandbox or read-only key first.
  - **Backfill:** last updated Nov 10, when it was also listed in the official MCP Registry. It sits outside the 48-hour window but was never surfaced, and it hits a core lane.
  - **Trust:** Tier 3 (registry-listed, author org unknown; license and stars not shown). Read the code before giving it any real credentials. This run couldn't reach the repo through the GitHub API. Source: [skills-hub.ai listing](https://skills-hub.ai/mcp-servers/io-github-kisasa-populi-mcp) · github.com/kisasa/populi-mcp.

## MCP server building (Meridia / Hypomone / Aegis connectors)

- **themalmicompany/malm** — open-source evals that watch Claude Code, Codex and OpenCode actually use your CLI or MCP server.
  - **Why it matters:** it tests whether agents use the tools you build (integra-core, Hypomone, Populi connectors) correctly, not just whether the server responds. It pairs with good-mcp-server (12-05).
  - **Trust:** Tier 4 (★8, created Dec 6) — install with caution. [repo](https://github.com/themalmicompany/malm)
- **Sh0oya/mcp-contract-ci** — contract tests for MCP servers. It snapshots `tools/list` (names, input and output schemas) and fails the pull request when the contract changes.
  - **Why it matters:** it is a cheap governance gate for your own MCP servers in the asam repo (governance-not-guardrails applied to tool surfaces).
  - **Trust:** Tier 4 (★2, created Dec 7) — the idea is sound but the project is unproven. [repo](https://github.com/Sh0oya/mcp-contract-ci)

## Trust warning (scout hygiene)

- **Fake "MCP Server" repos are flooding GitHub.** Several new repos dress real topics (Terraform FinOps, Docker/K8s ops, Databricks/Snowflake) up as MCP servers while their titles read "Cheat, Trainer, Mod Menu & ESP Overlay … Windows exe". Each has 37–115 stars after one day. This is the usual pattern for malware lures with inflated stars. **Do not install any MCP server shipped as a Windows .exe from an unknown account**, and treat star counts on repos created in the last few days as meaningless. Examples: emacs596/docker-k8s-ops-mcp, wheatear3935/aws-terraform-finops-mcp, breakpoint4414/databricks-unity-mcp. Trust: Tier 4 — hostile.

## Lanes searched with no new in-window items
- K-12 / Recess: only older items (Learning Commons, ibl.ai and Claude for Teachers were already surfaced).
- Fintech / lending MCP: only already-seen launches (Nymbus, Blend, Carrington, Bud) and older vendor posts.
- Aegis governance: guides and vendor pages only, no new tooling.
- Grants: nothing new.
- Anthropic platform release notes: nothing after Dec 4.

---
**Your call:** pick what to adopt. Suggested order:
1. Update Claude Code to 2.1.339 for the scheduled-task fix.
2. Trial kisasa/populi-mcp against a Populi sandbox key, with writes left off.
3. Optionally add mcp-contract-ci to the asam MCP servers.
