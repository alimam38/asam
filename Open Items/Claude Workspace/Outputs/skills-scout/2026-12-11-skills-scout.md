# Skills Scout — 2026-12-11

_Window: Dec 10 – Dec 11, 2026 (UTC). Sources: Tier 1 changelogs (Claude Code, claude.com/changelog, platform release notes), anthropics/claude-plugins-official commits (via Composio GitHub), Google News + Google (SerpAPI, 3 calls), built-in web search, and new GitHub repos since Dec 9 (GitHub search). Deduped against seen-index.md._

**Ask for Ali:** pick what to adopt. Top picks for today: **(1) Claude Code 2.1.345** (it fixes the bug where subagents in a scheduled task got the whole task); **(2) decide whether Claude Duet (now out of preview) should take over any of your recurring scheduled tasks**; **(3) try Quiver** to lighten your very heavy plugin load (Tier 4: test on one machine first).

---

## Official / Tier 1

**1. Claude Code 2.1.345** (latest; 2.1.342–344 skipped in the changelog)
- **What:** You can now resume failed or stopped workflows (press `p` in `/workflows`; agents that already finished don't run again). It **fixes subagents in a scheduled task getting the whole task and sometimes doing all of it** (#115578). It also fixes MCP servers being skipped for up to 15 minutes after a settings fix, and "Prompt is too long" loops when MCP tool definitions are too big. Background/async hook failures are now visible. Auto mode now **ignores approvals from hooks of skills, commands and agents** (only your settings and plugins can approve). New managed setting `sandbox.allowManagedExcludedCommandsOnly`. `/release-notes` is now `/changelog`. Hooks now receive `model` and context-window size.
- **Why it matters:** Your scheduled-task fleet (skills-scout, sosmon, weekly payments and others) and the hub's hook-based setup: the subagent fix and the visible hook failures cut down silent failures. The auto-mode change means **any plugin-skill hook you relied on to auto-approve will now ask**. Check this before the next unattended run. The exit-code-2 async hook behaviour also matters for Baton-style Stop hooks.
- **Trust:** Tier 1, Anthropic-verified ([changelog](https://code.claude.com/docs/en/changelog)).

**2. Claude Duet is out of research preview (Dec 10)**
- **What:** Claude Duet, the proactive agent that checks connected tools (email, calendar) and picks up tasks without being asked, is now generally out of preview on Pro, Max, Ultra and Team. Press coverage (Dec 10–11) says the waitlist is gone and it is available in 150+ countries.
- **Why it matters:** Cowork / scheduled tasks lane, plus Turner ops (accounting@ sends, weekly reports). Duet overlaps the "standing watch" role your scheduled tasks play. Worth deciding which recurring checks belong in Duet (event-driven, inbox-aware) and which stay as scheduled tasks (deterministic, repo-logged). Governance angle for Aegis: it is a live example of approve / never-allowed action tiers.
- **Trust:** Tier 1 ([claude.com/changelog](https://claude.com/changelog)); press: [The Defiant](https://thedefiant.io/frontier/ai/anthropic-drops-the-waitlist-for-its-claude-duet-app), [Telecompaper](https://www.telecompaper.com/news/anthropic-launches-claude-duet-ai-work-agent-in-more-than-150-countries--1591572) (Tier 2). This is an increment on the Nov 6 research-preview item already in the seen index.

**3. security-guidance plugin: crypto and post-quantum warnings, live key search (Dec 9–10)**
- **What:** A run of commits to the official `security-guidance` plugin. It now asks for stronger keys, ciphers, TLS and signature hashes; adds post-quantum warnings with fewer false crypto warnings (citing the Dec 8 cryptanalysis Usage Policy update); detects keys in rebased or replaced commits and in strings joined at runtime; keeps encrypted files out of scans; and installs the Agent SDK in the plugin's own data folder.
- **Why it matters:** Meridia / Hypomone (member and lending data, Postgres on the NAS) and the Aegis audit posture. If the plugin is enabled, your fintech code gets crypto-strength review for free. It is also the plugin side of today's Claude Code cryptanalysis model-switch change.
- **Trust:** Tier 1 ([anthropics/claude-plugins-official commits](https://github.com/anthropics/claude-plugins-official/commits/main), PRs #7342/#7344/#7348). This is an increment on the security-guidance items seen 09-10 and 11-10.

**4. Claude apps, Dec 10: accept artifact invites with your existing Claude account**
- **What:** You can accept an artifact share invite with your current Claude account even when it was sent to a different email address.
- **Why it matters:** Sharing artifacts with Turner people (the Controller, Dr. Davis, the IE office) who have Claude on a personal address: fewer "can't open it" failures when you send dashboards or memos as artifacts. Small but practical.
- **Trust:** Tier 1 ([claude.com/changelog](https://claude.com/changelog)).

**5. Claude Platform, Dec 10: Admin API for project tags (beta) and Message Batch OTel spans**
- **What:** Enterprise orgs can list tag keys, add values and set tags on claude.ai projects from their own systems (beta). The API now emits `anthropic.messages.create` OpenTelemetry spans for Message Batch requests. These can include prompts and replies with Full content; you opt out per batch via `traceparent`.
- **Why it matters:** Aegis lane, as a reference pattern for cost and usage classification by project (client, tenant) and batch-level audit traces. Not adoptable on your plan today. Note for Plumbline multi-tenant design.
- **Trust:** Tier 1 ([platform release notes](https://platform.claude.com/docs/en/release-notes/overview)).

---

## Claude Code / Cowork tooling (community)

**6. Kawuboo/Quiver: keep plugins installed, load them only when a task needs them**
- **What:** A Claude Code / desktop plugin that "stashes" seldom-used plugins in a local vault. One small gatekeeper skill names every stashed skill and loads the full one when a task matches. It has a local dashboard (127.0.0.1, random port, token URL, stops after 30 idle minutes) showing per-plugin token cost, with profiles (Dev / Minimal / custom per project), a settings diff and a backup before apply. Its own measurement with 30 plugins: about 9.2k fewer startup tokens (−21%), 88 fewer MCP tools loaded, agents cut from 27 to 13. MIT, Python stdlib only, created Dec 10.
- **Why it matters:** Cowork setup and skill/plugin curation. Your sessions load hundreds of skills and dozens of connectors (skill descriptions get truncated past the cap, so the right skill is harder to pick). Per-project profiles would map onto your hub lanes (TAX-OS, Turner, PBD-OS). Caveats: hooks and local-MCP plugins can't be stashed; stashed plugins don't bring back their MCP connectors; it edits `~/.claude/settings.json` `enabledPlugins`.
- **Trust:** Tier 4, unknown author, 1★, a day old. **Install with caution:** read `scripts/stash.py` first and try it with `claude --plugin-dir` before installing ([github.com/Kawuboo/Quiver](https://github.com/Kawuboo/Quiver)).

## Governance / audit patterns (Aegis)

**7. lou1sxluv2302/trust-the-exit-code: "push rules from agent memory to a failing build"**
- **What:** A Claude Code plugin with a coordinator-led agent team (critic, builder, adversarial-reviewer that keeps only findings a command proves, security-auditor that never edits, guardrail-engineer that turns repeated mistakes into checks). It uses a seven-layer audit (shape, static analysis, tests, formal methods, runtime, feedback loop, agent judgment) and an opt-in Stop hook that blocks while commits lack a review record. MIT, forked from pstack and mattpocock/skills, created Dec 10.
- **Why it matters:** Aegis "governance not guardrails": a concrete pattern where owner-only gates (red nodes) are explicit and everything else is deterministic checks. The `mistakes-to-checks` skill fits your "every correction becomes durable" process. You already have mattpocock-skills installed, so take the pattern, not the whole kit.
- **Trust:** Tier 4, 3★, a day old. Install with caution ([github.com/lou1sxluv2302/trust-the-exit-code](https://github.com/lou1sxluv2302/trust-the-exit-code)).

## Education / K-12 (Recess)

**8. Standards-grounded K-12 lesson tooling for Claude Code (glama listing)** [backfilled, date not verified]
- **What:** An MCP standards server built from openly licensed public data, plus two reference wikis and a renderer that outputs a Teacher Edition and a Student Edition. It is pitched explicitly as giving Anthropic's two K-12 teaching skills their standards grounding **outside** Claude for Teachers (where the Learning Commons connector ships). It comes with a full CC BY 4.0 grade 9–10 geometry unit as a sample.
- **Why it matters:** Recess / Shadow Rock: standards-aligned materials and prerequisite routing without needing a Claude for Teachers account. Pairs with the Learning Commons Knowledge Graph connector already in your workspace.
- **Trust:** Tier 4. Directory listing only: author, license of the code and recency not verified ([glama.ai/mcp/servers/mxwv961a2g](https://glama.ai/mcp/servers/mxwv961a2g)).

---

## Lanes searched, nothing new in window
- **Fintech / lending / CDFI MCP:** no new in-window items. The hits (Allocore, LoanPro, Nymbus, Bud, Carrington, Impala philanthropy MCP) are all already seen or skipped.
- **Populi / FERPA / SIS:** nothing new since kisasa/populi-mcp (12-08).
- **NAS / Docker / Postgres MCP, grants, KSW music-ed:** nothing in window.

## Run notes
- SerpAPI: 3 of 3 calls used. Google News (last 24h) returned 100 results. The two `site:github.com` and lane-specific Google queries with `qdr:d` returned zero results (the OR-heavy queries were too narrow for a 24-hour window). GitHub's own repo search covered that gap.
