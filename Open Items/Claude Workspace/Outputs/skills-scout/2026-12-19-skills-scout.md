# Skills Scout — 2026-12-19

_Window: Dec 18 ~11:35 UTC → Dec 19 11:35 UTC. Sources: Claude Code CHANGELOG (2.1.353); anthropics/* and modelcontextprotocol/* commits since Dec 18 11:00 (claude-plugins-official, knowledge-work-plugins, skills, financial-services-plugins, claude-agent-sdk-python, MCP spec, servers, registry); hesreallyhim/awesome-claude-code submissions (none after #4142); SerpAPI last-24h (3/3 calls: GitHub skills/MCP, Google News, lane query); GitHub repo search for the lending, K-12, SIS/FERPA, governance, accounting and grants lanes; web search for the claude.com changelog and Claude-in-education. Deduped against the seen index and skipped log._

## Official / Tier 1

1. **Claude Code 2.1.353 (Dec 18)** — Agent SDK Python v0.2.200 bundles it. The parts that touch Ali's setup:
   - **Skills from MCP servers are now generally available.** They were a beta in 2.1.332 (surfaced 11-25). An MCP server can now hand Claude Code its own skills, alongside its tools.
   - **MCP reliability fixes:**
     - A tool call could run twice after an HTTP server rejected another request's credentials. That is fixed.
     - Calls no longer fail with "transport dropped mid-call" when only the notification stream dropped.
     - Claude Code now reconnects to HTTP servers that answer "Invalid session ID" after a restart.
     - Tool-list changes are no longer missed while a call is running.
   - **Plugin and sandbox fixes:**
     - A plugin's settings, secrets and data are no longer deleted before a managed `pluginRedirects` can move it. This is the setting surfaced yesterday.
     - A managed `sandbox: false` no longer turns the sandbox on and blocks every site on macOS (regression in 2.1.352).
     - `claude plugin validate --strict` now catches `commands`, `outputStyles` or `workflows` files that would never load.
   - **Safety:**
     - `find` commands that use both `-prune` and `-delete` are now refused, because they deleted files in the pruned folder.
     - `SubagentStop` hooks can now block a subagent that reports through `SubagentHandback`.
   - **Headless and SDK:** `claude -p` no longer returns an empty result when a reply switched to a fallback model. `structured_output` no longer goes missing when background work starts another turn. `earlier_results` is added to the JSON output.
   - **Model retirement:** Claude Opus 4.1 retires on Bedrock on January 8, 2027. It is already retired on Vertex.

   **Why it matters:**
   - Skills over MCP going GA is the delivery path for the SaaS-packaging goal. A Plumbline or Gammon MCP server (on the NAS or hosted) can carry its own workflow skills, such as the weekly payments report and the cohort financial summary. Each user would not have to install them one by one.
   - The duplicate-call fix matters for any MCP tool that writes, such as QuickBooks postings or Populi updates. A retried write could have landed twice.
   - The `pluginRedirects` fix closes a data-loss hole in the mechanism surfaced yesterday for shipping a vetted plugin to Turner or Gammon staff.

   **Trust:** Anthropic-verified (github.com/anthropics/claude-code CHANGELOG.md; anthropics/claude-agent-sdk-python v0.2.200, "bump bundled CLI version to 2.1.353").

## Governance / audit (Aegis)

2. **aniketatgithub/skill-detonation-census** — A security audit of 3,204 public Claude Code and agent skills from skills.sh and GitHub.
   - **Method:** static analysis of each SKILL.md and its scripts, then 5,737 bundled scripts run in a bubblewrap sandbox. The sandbox had no network, no real home folder and only fake (canary) secrets.
   - **Result (Dec 18):** no confirmed malicious skill; 8.6% show risky patterns. The skills.sh leaderboard group had 3.0% risky patterns and the GitHub long tail had 8.9%. Every classifier flag was reviewed by hand before anything was named.
   - **Also ships:** a pre-install checklist skill and the full dataset.

   **Why it matters:** Ali's workspace carries hundreds of installed skills and plugins, and curation is a standing lane. The pre-install checklist is a ready gate for new installs. The method (sandbox run with canary secrets, manual review before naming) is a good pattern for Aegis vetting evidence.

   **Trust:** unknown / install-with-caution (MIT, ★0, created Dec 18, CI badge present).
3. **longevitywxz/OmniAgent** — Checks an AI-written report against the original data before it goes out. It finds wrong numbers and citations that don't match the source. It is local-first and deterministic, and it does not depend on any one model. It ships as a PyPI package (`omniagent-evidence`) with MCP tools, resources and prompts, plus a team web deployment.

   **Why it matters:** This is the last check before figures go to the Controller or the President, for the Weekly Payments Report, the B&F monthly report and the cohort financial summary. Totals would be tied back to the Populi and QBO extracts they came from. That fits the "validated and traceable to source" standard.

   **Trust:** community / install-with-caution (Apache-2.0, ★51, created Dec 13, active Dec 19, tests badge). It was first seen in this window.

## Product development (gates → SaaS packaging)

4. **phuryn/product-engineering** — 38 agent skills drawn from shipping four live products. They cover deciding what to build, building it with Claude Code or Codex, having a second model review it, and releasing it. `/product:start-here` reads where the work stands and says what comes next. It is written for founders and product managers who ship with coding agents without reading every line. It is the companion to phuryn/pm-skills.

   **Why it matters:** It covers the "taking ideas through gates" lane end to end. It fits how Ali works: he makes the decisions and checks the product rather than the code. Plumbline, Hypomone or the Gammon product could run through its decide → build → review → release path. The second-model review step pairs with the independent-review habit already in place.

   **Trust:** known author / community (MIT, ★1,261, created Oct 29, pushed Dec 19, tests badge; The Product Compass).
5. **mickichow/santa** — Two skills for turning a rough request into a GitHub issue that a coding agent can act on:
   - `/wish` drafts a precise issue directly.
   - `/santa` runs a guided interview, then compares a returned change against the issue's acceptance criteria, as a read-only evidence review.

   It publishes blind-comparison and activation evals.

   **Why it matters:** It mirrors Ali's Understand → Question → Analyze process at the point where work enters the asam repo, for example Aegis or Hypomone issues. Its "prove done" acceptance-criteria check is the same idea as the completion gates in his scheduled-task fleet.

   **Trust:** unknown / install-with-caution (MIT, ★0, created Dec 17, pushed Dec 19).

## Lanes searched, nothing new in window
- **K-12 / Recess:** No new Claude-in-education move. Searches return only the July and August Claude for Teachers launches and the Nov 13 extension to July 30, 2028, all seen. New GitHub repos in the lane were video and Instagram skills, not teacher-facing.
- **Fintech / lending (Hypomone, Meridia):** No new lending, CDFI or credit-union MCP server. SqlMigrationGuard (Postgres migration hazards) is in the skipped log as a .NET-centric stack mismatch.
- **Populi / SIS / FERPA, QuickBooks, grants, KSW:** Nothing new.
- **anthropics/skills, financial-services-plugins, claude-cookbooks, claude-plugins-community, MCP reference servers:** No commits in window. Other official increments are in the skipped log: claude-for-manufacturing 1.0.2/1.0.3, the security-guidance pin bump, registry v1.8.37–v1.8.39 and spec-doc matrices.
- **awesome-claude-code:** No submissions after #4142.
