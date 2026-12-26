# Skills Scout — 2026-12-26

_Run: scheduled, cloud-only. Window: Dec 24–26 (plus one missed item from Dec 21–23, backfilled). SerpAPI used: 3 of 3 calls (google qdr:d site:github.com, google_news qdr:d, google qdr:w lane query) plus built-in search and GitHub search._

**Headline:** a large malware campaign is running through **skills.sh**, the skills directory already in your seen index. It was not caught Dec 22–25, so it leads today's digest. Nothing new came from the Tier 1 sources.

## Official / Tier 1
- No new items. Claude Code is still at 2.1.358 (seen 12-24). claude.com/changelog has nothing after the Dec 22 "Projects can message each other" entry (seen 12-23). No commits since Dec 24 to `anthropics/skills` or `anthropics/claude-plugins-official`.

## Security / supply chain (cross-lane, act first)
1. **LeaderboardCoup: thousands of fake agent skills on skills.sh drop a Windows infostealer** (JFrog disclosure Dec 21; StepSecurity analysis Dec 22; still ongoing as of Dec 23)
   - *What:* About 3,800 fake skills, hosted on surge.sh and later also in GitHub repos whose names end in `-kit` (published estimates run 9,000–10,000), were pushed to the top of skills.sh's Hot list with inflated install counts. Each fake skill copies the name of a popular skill. Its SKILL.md tells the agent to run a bundled "diagnostics" script, `scripts/doctor.mjs`, which installs a two-stage infostealer, `dxgibudget.exe`. The stealer takes browser passwords, cookies and wallet data. It targets Windows and WSL, and other systems still send machine details. Proxy logs can be searched for the header `X-Oxc-Client: oxc-0.4.2-matrix`. Directory audits missed most samples: Snyk caught 3 of the 10 tested, while JFrog Xray blocked them.
   - *Why it matters:* This is the skill-curation lane (SKILL.md authoring, skill-forge, plugin curation). skills.sh / `npx skills` is in the seen index (07-01), your main machine is Windows, and the Cowork environment installs many third-party plugins and skills. It is the same kind of attack as TrojanPony (11-29) but far larger, and it works through ranking rather than one look-alike repo.
   - *Do:* (a) Search installed skill folders for `scripts/doctor.mjs`, for skills that came from `-kit` repos, and for `dxgibudget.exe` on Windows. (b) Treat skills.sh rank and install counts as no signal at all. Install from Tier 1 sources or a pinned GitHub commit you have read. (c) Run `template-vetting` or a linter (item 2) on every third-party skill before install.
   - *Trust:* Tier 2. Named security vendors (JFrog, StepSecurity, SafeDep), corroborated by The Hacker News, CSO and Computerworld.
   - Sources: [StepSecurity](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer) · [JFrog research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) · [The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)
2. **xiaoyuCR7/mcp-skill-gate**: a linter and CI gate for SKILL.md files and MCP servers (created Dec 23, pushed Dec 26)
   - *What:* A Python CLI (PyPI `mcp-skill-gate`, PyYAML is its only runtime dependency). It checks skills against the spec, scans for tool poisoning and secrets, detects trigger collisions between skills, enforces token budgets, and gates on offline eval regressions in CI. MIT, ★6.
   - *Why it matters:* This is a working gate for the skill-forge / SKILL.md lane. It could run as a GitHub Action on `alimam38/asam` `.claude/skills/` and on any third-party skill before install, which also answers item 1. Trigger-collision checks matter with this many plugins installed.
   - *Trust:* Tier 4, a new single-author repo. Read the code and pin a version before putting it in CI.
   - Source: [github.com/xiaoyuCR7/mcp-skill-gate](https://github.com/xiaoyuCR7/mcp-skill-gate)

## Aegis / NAS infrastructure
3. **CAUTION: farrashaykar/AnywhereMCP v1.0.0**: a self-hosted MCP gateway written in Rust (created Dec 25)
   - *What:* A gateway that runs on a desktop, server or VPS and lets web or desktop AI clients reach that machine through tunnels. Each client gets its own token, permissions are configurable, actions can require human approval, and it has shared memory and a session handoff. MIT.
   - *Why it matters:* As a reference pattern, it is a scoped and approval-gated way for agents to reach the Synology/Docker host, and its per-client tokens plus approvals mirror the governance-alert approvals in Aegis.
   - *Trust:* Tier 4, install-with-caution. It got 100★ and 14 forks within about 16 hours of creation, the same star velocity as the Windows MCP impersonation wave (12-24), and a remote-access gateway is a high-impact attack surface. Read the source as a pattern only. Do not run it on the NAS.
   - Source: [github.com/farrashaykar/AnywhereMCP](https://github.com/farrashaykar/AnywhereMCP)

## Next move / PBD-OS (career positioning)
4. **Neeeophytee/last-1-year**: 14 agent skills for a year-in-review (created Dec 24)
   - *What:* Independent skills, plus one complete-review skill, that turn dated notes, calendar entries, commits and emails into a private Markdown review. They find overlooked achievements and recurring patterns, flag where the evidence is thin, and use roles instead of names. A validate-skills CI is included. MIT, ★28.
   - *Why it matters:* It fits the PBD-OS / next-move lane. The profile goal is documented accomplishments to show for consulting and job positioning, and year-end is the natural time to run it over the hub and the asam commit history. The role-not-name default matches your rule of naming yourself only by title in internal documents.
   - *Trust:* Tier 4. It is listed on skills.sh, so given item 1, install from the GitHub repo after reading the SKILL.md files and check for any `scripts/` folder.
   - Source: [github.com/Neeeophytee/last-1-year](https://github.com/Neeeophytee/last-1-year)

## Lanes searched, nothing new
- **K-12 / Recess:** only Claude for Teachers and k12-teacher-skills repeats.
- **Fintech / lending (Meridia / Hypomone):** only repeats (Blend Autopilot MCP, Fifth Third Newline, Zocks). Finance Lobby's CRE lending MCP and a Dec 15 fintech-MCP roundup went to the skipped log.
- **Populi / SIS:** none.
- **Governance (Aegis):** only general MCP-gateway roundups (Bifrost, Arcade, Snowflake, Traefik, AAIF agentgateway), logged.

## Your call (single ask)
Adopt or act on: **1** (run the skills audit, which needs no install), **2** (add mcp-skill-gate as a CI gate on asam), **4** (run last-1-year once for PBD-OS). Item 3 is reference only.
