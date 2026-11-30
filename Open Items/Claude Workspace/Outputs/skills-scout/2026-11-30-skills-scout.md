# Skills Scout — 2026-11-30

_Window: Nov 28–30 (last 1–2 days) + verified backfills not yet in the seen index. Quiet day at Tier 1. SerpAPI used (3/3 calls: site:github.com qdr:d, Anthropic announcements qdr:d [no results], Google News "Anthropic Claude MCP connector")._

## Official / Tier 1
1. **Send files to connected apps & save files from them (beta)** — Claude can now push a file it made into a connected app (e.g., Drive/Dropbox) and pull files from them, inside chat/Cowork. *Why it matters:* closes a gap in your Cowork lanes (receivables reports, monthly report sections, Talbot memos) that today end in "download, then upload" — test whether outputs can land directly in `/Apps/Cl Cowork/` or Drive. *Trust:* Anthropic-verified (release notes, Nov 24; backfill — missed on 11-25). Source: [Claude release notes](https://support.claude.com/en/articles/12138966-release-notes)
- Tier 1 sweep otherwise quiet: no Claude Code release after 2.1.332 (already surfaced 11-25); no commits to `anthropics/skills`, `anthropics/claude-plugins-official` or `anthropics/knowledge-work-plugins` since Nov 28; MCP spec repo only docs commits.

## Meridia / Hypomone — Postgres / NAS
2. **microsoft/postgres-mcp (Postgres MCP Server)** — MIT, works against *any* Postgres (local/on-prem/any cloud, not just Azure): schema exploration/design, query + analytics, performance diagnosis, connection management. Write tools are ON by default — set `access_mode: ro` and pair with a read-only DB role. *Why it matters:* a vendor-maintained option for the NAS Postgres behind integra-core and Hypomone's event/ledger spine; compare against Postgres MCP Pro (06-20) before adopting. *Trust:* Tier 2 (Microsoft first-party; published Oct 1, updated Oct 26 — backfill; only the separate Foundry connector was logged 06-24). Sources: [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/adforpostgresql/postgres-mcp-server-connect-ai-coding-agents-to-postgresql/4561273) · [github.com/microsoft/postgres-mcp](https://github.com/microsoft/postgres-mcp)

## Aegis — governance / verification patterns
3. **Enderfga/claw-orchestrator** — one runtime over Claude Code, Codex, Antigravity, Grok Build, OpenCode; a run "only counts as done when checks it didn't write pass"; cross-engine fan-out, councils, session handoff, spend caps; ships as CLI, MCP server, A2A agent. *Why it matters:* the independent-verifier gate is the same governance-not-guardrails idea Aegis encodes, and the council mode overlaps your `council` skill — worth mining for the pattern, not necessarily installing. *Trust:* Tier 3/4 (MIT, ★625, active since Jan; pushed Nov 29) — install-with-caution; review given the 11-29 TrojanPony fake-skill campaign. Source: [github.com/Enderfga/claw-orchestrator](https://github.com/Enderfga/claw-orchestrator)

## Claude Design / UI lane (open item #5)
4. **zhuyansen/awesome-claude-design-skills** — curated list of design skills/tools for Claude Code & other agents (UI style, design systems/DTCG tokens, Figma MCP, design-to-code), each entry **security-graded**. *Why it matters:* a vetted starting index for the Claude Design / mockup work, and the security grading lines up with the post-TrojanPony caution. *Trust:* Tier 3/4 (★19, license unspecified, updated Nov 29; EN/中文) — use as a list, verify each pick. Source: [github.com/zhuyansen/awesome-claude-design-skills](https://github.com/zhuyansen/awesome-claude-design-skills)

## Lanes searched, nothing new
- **Recess / K-12:** only repeats (Claude for Teachers extension, Learning Commons MCP, edu-data MCP).
- **Fintech / lending / CDFI:** only repeats (Blend, Carrington, Nymbus, LoanPro, Allocore, RelPro, Wolters Kluwer, Plaid MCP).
- **Populi / SIS / FERPA, grants, KSW:** nothing new.

**Ask:** pick any to adopt — e.g., trial #1 on one Cowork report run; stand up #2 read-only against the NAS Postgres.
