# Skills Scout — 2026-12-03

_Window: last ~24–48h. SerpAPI used (3 × qdr:d). Deduped against seen-index. Focus v3 (2026-08-02) + venture STATUS files read._

## Official / Tier 1

1. **Claude Code 2.1.335 (Dec 3)** — `claude mcp add --web` adds a remote MCP server as a claude.ai connector straight from the terminal (paid plans); **cloud sessions now load plugins/mods from a repo's `.claude/skills`** (hooks that reach out with `../` fail there); new `/claude-api harness-audit` (finds harness code written for older models — loop limits, sub-agents, injected reminders — and proposes a diff); new `Interrupt` hook event (says whether a person, another session or the system stopped a turn); `requiredByOrganization` in `claude plugin list --json`; `/access` shows verification programs; `/schedule` now lists org self-hosted environments (fix); `/claude-api prompt-audit` now flags always-delegate / broad ask-first rules.
   - *Why it matters:* the cloud-session `.claude/skills` loading directly affects **asam** repo scheduled runs like this one (repo skills such as `recess-competitive` can now load in cloud) — check any hook using `../`. `harness-audit` + `prompt-audit` are a fit for auditing Plumbline/Hypomone agent code and our scheduled-task prompts. `Interrupt` hook + `requiredByOrganization` are clean audit-trail primitives for **Aegis**. `mcp add --web` = fastest path to register self-built MCP servers (Meridia/integra-core) as connectors.
   - *Trust:* Anthropic-verified — [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog)

2. **Claude Sonnet 4.5 retired on the Claude API (Nov 30)** — `claude-sonnet-4-5*` now returns errors; Opus 4.8 fast mode removed. Also: Enterprise Analytics API adds new-projects usage endpoint; Compliance API covers new projects (`chan_` IDs, `project_ids[]` filter).
   - *Why it matters:* **action check** — grep scripts (sosmon, integra-core, any Populi/QBO automations) for `claude-sonnet-4-5` model strings; they will now hard-fail. Compliance API projects coverage is relevant to **Aegis** audit patterns.
   - *Trust:* Anthropic-verified — [platform.claude.com release notes](https://platform.claude.com/docs/en/release-notes/overview)

3. **Claude available on-premises via AWS (Dec 2)** — AWS bringing Claude into customer data centers (AI Factories) for the first time.
   - *Why it matters:* watch item for **Meridia/EIG** data-sovereignty story (corpus on own hardware); enterprise-scale, not NAS-scale — not actionable now.
   - *Trust:* Tier 2 press on a Tier 1 partnership — [TechCrunch](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/); verify terms before relying.

## Fintech / lending — Hypomone / Meridia

4. **finlynq/finlynq** — open-source (AGPL-3.0) personal-finance app with a **first-party MCP server**; self-host via Docker; query your ledger from Claude. ★39, actively pushed (Dec 3; created Apr 2026).
   - *Why it matters:* reference implementation of "ledger-as-spine + MCP read layer + Docker self-host" — the same shape as Hypomone's event/ledger Postgres on NAS. Mine the MCP tool design; AGPL means don't vendor code into a commercial product.
   - *Trust:* Tier 4 community → install-with-caution — [github.com/finlynq/finlynq](https://github.com/finlynq/finlynq)

## Postgres / NAS ops

5. **pgEdge/ai-dba-workbench** — Postgres monitoring system combining an MCP server, web UI and data collector (query/analyze/manage via agent). PostgreSQL license, ★51, pushed today (repo from Nov 2025; first time indexed here).
   - *Why it matters:* candidate monitoring layer for the Synology/Docker Postgres behind Meridia + Hypomone; distinct from the pgEdge MCP server already seen.
   - *Trust:* Tier 2/3 known vendor (pgEdge) — [github.com/pgEdge/ai-dba-workbench](https://github.com/pgEdge/ai-dba-workbench)

## Skill curation / supply-chain hygiene

6. **ThomasXin50/skillscout** — find, security-vet and **pin-install** Claude Code skills, MCP servers and plugins per project. ★2, created Dec 2.
   - *Why it matters:* overlaps this scout's own job; the pin-install idea is the right answer to TrojanPony-style fake-skill campaigns (11-29). Read for patterns, don't install blind.
   - *Trust:* Tier 4 → install-with-caution — [github.com/ThomasXin50/skillscout](https://github.com/ThomasXin50/skillscout)

7. **loverobusta/claude-gatekeeper-plugin** — Claude Code plugin that swaps secrets/IPs/DB hosts for placeholders before they reach the model (`{{SERVER_IP}}`), restoring them locally. ★2, created Dec 2.
   - *Why it matters:* matches the hub rule "never print secret values" (.env handling) and FERPA-minded Plumbline work; pattern worth knowing, code unvetted.
   - *Trust:* Tier 4 → install-with-caution — [github.com/loverobusta/claude-gatekeeper-plugin](https://github.com/loverobusta/claude-gatekeeper-plugin)

## Lanes searched, nothing new
- **K-12 / Recess:** only pre-window Claude for Teachers coverage (Jul/Nov items already seen).
- **Agent governance / Aegis:** nothing beyond the 2.1.335 hook items above.
- **Populi / SIS, grants / KSW, Claude Design:** no in-window items.

## Ask
Pick any to adopt: (1) run `/claude-api harness-audit` on Plumbline/Hypomone code, (2) grep scripts for Sonnet 4.5, (3) study finlynq's MCP layer for Hypomone, (4) evaluate ai-dba-workbench on the NAS.
