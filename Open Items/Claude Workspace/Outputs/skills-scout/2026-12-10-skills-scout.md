# Skills Scout — 2026-12-10

_Run: scheduled, cloud-only. Window: last 24–48h (Dec 8–10), plus three backfills not yet in the seen index. SerpAPI used (3/3 calls: GitHub last 24h, Google News last 24h, lane query last week). Deduped against seen-index.md and skipped-log.md._

**The ask:** pick which of these to adopt. The quickest wins are #4 (Origen Capital, for Hypomone) and #6 (GrantSights, to compare against Granted/Kindora). Both are free, read-only remote MCPs.

## Official / Tier 1

1. **Claude Code 2.1.341 (Dec 9)**: The fix that matters most for this hub: **scheduled tasks no longer run in multiple sessions at once, or stop running after a background session restarts.** That failure mode affects the morning-scout and weekly-report task fleet. Other changes:
   - Claude.ai connectors that your org limits now **ask before every use**.
   - Sandboxed commands **no longer read saved SSH/cloud logins by default**. Re-allow them with `sandbox.filesystem.allowRead` or `sandbox.credentials.preset`. Check any local script that relies on ambient credentials.
   - New `--callback-port` flag for MCP sign-in.
   - New `customHeadersHelper` setting.
   - Plugins load faster.
   - _Why:_ Cowork/Claude Code lane, scheduled-task reliability. _Trust:_ Anthropic-verified. [changelog](https://code.claude.com/docs/en/changelog)
2. **Claude Platform, Dec 9: async tools, plus a governance set for Managed Agents.**
   - **Async tools:** on the Messages API, and in beta for Managed Agents (`async_tools: {"type":"enabled"}`). A slow tool can return `status:"running"` and send its result later.
   - **Custom tool permissions:** `auto` (the server checks each call) or `always_ask` (you approve each call).
   - **Pause an agent:** for self-hosted Managed Agents. One request interrupts running sessions and blocks new work.
   - Also: IP-allowlist Admin API (beta); connectors readable via a Compliance Access Key; Purview labels in the Activity Feed; Security posture GA; telemetry-destination changes locked to Console or admin sign-in.
   - _Why:_ `always_ask` + pause is the approval/kill-switch pattern Aegis's governance-alert approvals are designing toward. Async tools fit slow Populi API2 and QBO pulls in Plumbline. _Trust:_ Anthropic-verified. [release notes](https://platform.claude.com/docs/en/release-notes/overview)
3. **Claude apps, Dec 9: Explore page (beta), plus Microsoft 365 connector write tools.**
   - **Explore page:** a new page on web and desktop for finding and building on artifacts that coworkers share.
   - **M365 write tools:** these were off by default and are now gradually turning on, set to *Always ask*, for connectors added before Nov 9.
   - _Why:_ Explore is how shared live artifacts (Plumbline-style dashboards) get found inside an org. The M365 change only matters if Turner's tenant uses that connector. _Trust:_ Anthropic-verified. [changelog](https://claude.com/changelog)

## Meridia / Hypomone (fintech & lending data)

4. **Origen Capital MCP**: a free lookup of **US community lenders by county**: CDFIs, low-income-designated and minority-depository credit unions, SBA microlenders, and ITIN-friendly nonprofits. It also shows **who approves home loans in each county (HMDA)**. English and Spanish.
   - Endpoint: `https://origencapital.co/api/mcp`. Tool: `origen_financing_lookup`.
   - Sources: NCUA call report 2026-06 and the CDFI Fund certified list of Aug 14, 2026, refreshed quarterly.
   - _Why:_ It maps where misbanked operators in the Atlanta metro can already get credit: Hypomone's competitive and partner landscape, and CRA/CDFI context for integra-core. _Trust:_ install-with-caution. It is a directory listing and the operator is unverified. Use it read-only and cross-check against your own FDIC/NCUA loaders. (Promoted from the 12-07 skipped log now that its sources and dates are published.) [listing](https://mcpservers.org/servers/origencapital-co-developers)

## Recess (K-12)

5. **Padlet MCP** (Claude marketplace connector; `https://mcp.padlet.com`):
   - **Read:** padlets, posts and comments. Admins can review student posts.
   - **Write:** create and edit padlets, freeze them, grade posts and **sync grades to the LMS**.
   - Acts with the user's own permissions. Padlet says it keeps no copy or index of padlets.
   - School admins can turn MCP off for students, teachers, or both under Settings → Permissions → Connected apps. Admins can't see who has connected.
   - _Why:_ If Shadow Rock teachers use Padlet, this is a ready teacher-facing connector for the Recess pilot. The grade-sync write path needs a FERPA/COPPA look first. _Trust:_ known vendor docs. Backfilled: the help article dates from Jun 17 and was refreshed this week. [setup](https://padlet.help/l/en/article/pofbiabhv1-padlet-mcp-server-setup)

## Grants (Turner grant system · KSW)

6. **GrantSights MCP**: a public endpoint with **no key and no cost**: `https://mcp.grantsights.com/mcp`.
   - Coverage: US federal, state, foundation and corporate grants.
   - Tools: `search_grants`, `get_grant`, `assess_grant_fit` (checks an applicant against one grant and cites evidence), `find_organization` (returns the EIN), `find_funders` (ranks foundations using 990-PF data), `get_funder`.
   - Limit: 60 requests/min. No bulk copying and no AI training on its data.
   - _Why:_ `assess_grant_fit` plus funder ranking is the step the Turner grant system and the KSW PG-2 work need. This overlaps Granted/Kindora (already connected), so run a head-to-head on one real Turner ask before adopting. _Trust:_ install-with-caution. Vendor page; the operating entity isn't named. [developers](https://grantsights.com/developers)

## Aegis (governance, audit, security)

7. **Sprinto MCP (Dec 7)**: GRC workflows inside Claude, ChatGPT and other assistants.
   - **Read:** failing checks and open evidence requests.
   - **Write:** add evidence, update policies, record access-review decisions, update vendor risk.
   - Controls: access runs through the user's own login; admins have an org-wide on/off switch; questionnaire answers are approved before they're finalized. The release does **not** describe an audit trail.
   - _Why:_ Reference design for Aegis: real write tools behind approve-before-finalize. The missing audit trail is the gap Aegis should close. Not a tool to adopt. _Trust:_ known vendor (press release). [PR Newswire](https://www.prnewswire.com/news-releases/sprinto-launches-mcp-to-run-grc-workflows-inside-claude-chatgpt-and-other-ai-assistants-302957893.html)
8. **cloudflare/security-audit-skill**: a defensive, source-first security-audit skill.
   - Method: a coverage ledger, then hunting waves by isolated agents, then fresh verifiers on each candidate.
   - Output: `findings.json` checked by schema and validator scripts, plus a report.
   - Profiles: quick, standard, deep. Validation runs sandboxed and local-only, with no live probing.
   - _Why:_ Run it on the Aegis FastAPI backend, the Plumbline repo and the Hypomone ledger before any FERPA or member data touches them. Its separate-verifier design is the same review discipline Aegis encodes. _Trust:_ known author (official Cloudflare org, about 22.9k★). Backfilled; licence not confirmed. Check before vendoring. [SKILL.md](https://github.com/cloudflare/security-audit-skill/blob/main/skills/security-audit/SKILL.md)

## Lanes searched with nothing new
- **Populi / SIS / FERPA:** nothing new in the window.
- **Claude for Teachers / K-12 (beyond Padlet):** only coverage that is already indexed.
- **KSW music/education:** nothing.
- **NAS / Docker / Postgres MCP:** nothing new. The lipmichal HMDA MCP is logged as skipped (it duplicates integra-core).
