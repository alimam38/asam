# Skills Scout — 2026-12-18

_Window: Dec 17 ~11:35 UTC → Dec 18 11:35 UTC. Sources: Claude Code CHANGELOG (2.1.352), anthropics/* and modelcontextprotocol/* commits since Dec 17 11:00, MCP servers security advisories, hesreallyhim/awesome-claude-code submissions #4125–#4142, SerpAPI last-24h (3/3 calls: GitHub skills/MCP, Google News, lane query), GitHub repo search for the lending / K-12 / SIS lanes, web search for Box, Wise and Claude-in-education. Deduped against the seen index and skipped log._

## Official / Tier 1

1. **Claude Code 2.1.352 (Dec 17)** — Agent SDK Python v0.2.199 bundles it. The parts that touch Ali's setup:
   - **Rules on one MCP tool parameter:** settings files can now set deny and ask rules on a single parameter of an MCP tool, for example `mcp__github__create_pull_request(repo:acme*)`.
   - **`pluginRedirects` managed setting:** an organization can move people from a plugin to a vetted copy in a marketplace it runs. The enabled state and non-secret options carry over.
   - **`OTEL_LOG_TOOL_NAMES`:** OpenTelemetry events now log MCP, skill and plugin names, without tool inputs.
   - **Fixes for headless, SDK and cloud sessions:**
     - Sessions no longer lose their earlier conversation on resume.
     - `claude -p` no longer returns only the last part of the answer.
     - Skills synced from claude.ai no longer fail with "Unknown skill" after another session renewed the login.
     - claude.ai connectors no longer show as needing authentication after you re-sign-in on claude.ai.
     - Wake-ups that Claude schedules for itself no longer run as a `/loop` nobody started.
     - Workflow agents now continue where they stopped after a usage-limit reset.

   **Why it matters:**
   - The parameter rules are the "governance not guardrails" pattern applied at the right level. Examples: allow a QBO or GitHub tool, but ask before it touches a given company, repo or path. This is a first-party Aegis control.
   - `pluginRedirects` is the mechanism for shipping a vetted plugin to Turner or Gammon staff, which fits the SaaS-packaging goal.
   - The cloud-session fixes address failure modes of the scheduled-task fleet, this scout included.

   **Trust:** Anthropic-verified (github.com/anthropics/claude-code CHANGELOG.md; anthropics/claude-agent-sdk-python v0.2.199).
2. **MCP reference servers v2.9.0, two security advisories (Dec 18)** — Both are rated low.
   - **GHSA-3vc8-qc33-7g2j:** in `mcp-server-git` 2026.11.4 up to 2026.12.18, `git_remote` returns credentials in plain text when a remote uses an `ext::` shell command. The tool is marked read-only, so clients usually run it without asking.
   - **GHSA-rppc-7pwm-qf4p:** in `@modelcontextprotocol/server-filesystem` before 2.5.0, `read_text_file` with `head` or `tail` takes time quadratic in the file size. One call on a large file with no line breaks can hold the CPU for tens of seconds or longer.

   Fixed in mcp-server-git 2026.12.18 and server-filesystem 2.5.0. **Why it matters:** Update any NAS or Claude Desktop config that pins the Git or Filesystem reference servers (the Git server was surfaced 06-21). The git advisory also shows that a "read-only" hint does not mean the output is safe, a point worth recording for Aegis. **Trust:** Anthropic-verified / MCP steering (github.com/modelcontextprotocol/servers/security/advisories).
3. **knowledge-work-plugins `small-business` 1.35.4 (Dec 17, #1502)** — `allowed-tools` was removed from the plugin's skill headers. Until now, each skill pre-approved its own tools. **Why it matters:** The small-business plugin is installed in Ali's environment. After this update, its skills' tool calls go through the normal permission settings, so expect more approval prompts in interactive runs, or decide what to allow in settings. **Trust:** Anthropic-verified (github.com/anthropics/knowledge-work-plugins).

## Governance / audit (Aegis)

1. **paxtechnologyservices/agent-blast-radius** (awesome-claude-code #4139) — Starter files and small read-only Python tools for limiting and checking what Claude Code can reach:
   - a project settings template with deny and ask rules, the sandbox on, and bypass-permissions mode disabled;
   - a settings scanner that flags risky keys and secret-like values without printing them;
   - an MCP tool-list pin that fails when a server's tools change.

   **Why it matters:** It pairs with Tier 1 item 1. The template is a quick way to apply per-parameter rules across the asam repo, and pinning tool lists answers "did this MCP server change under us?" for the NAS servers. Not the same repo as PrashnaLabs/agent-blast-radius (surfaced 11-12). **Trust:** unknown / install-with-caution (MIT, ★0, created Dec 3, pushed Dec 18).
2. **dhruvil-codes/airgap** (#4126) — A Rust MCP server and CLI that runs untrusted installs, builds, tests and PR checks in throwaway cloud microVMs or local Docker containers. It adds prompt-injection scanning, dependency supply-chain audits, canary honeytokens, and best-effort secret redaction. **Why it matters:** It keeps installs and community submissions like the ones in this digest off the NAS and the Turner machines until they're vetted. It's a practical gate before adopting anything Tier 4. **Trust:** unknown / install-with-caution (Apache-2.0, ★34, created Nov 17, pushed Dec 18).

## Fintech / lending (Hypomone & Meridia)

1. **Wise for AI, Wise's official MCP server (ChatGPT and Claude)** — The first version is read-only: balances, transfers, incoming payments, rates and fees. The assistant can draft a transfer or conversion, but a person approves it inside Wise before anything moves. Access is set per profile (new profiles aren't added automatically), existing Wise team roles still apply, no password or API token is shared, and access can be revoked from the AI client. **Why it matters:** It's a working pattern for a Hypomone member data connection: consent per profile, read-only by default, drafts that are approved in the institution's own app, and revocation by the member. Use it as a reference for The Charter intake and member-data design, not as an integration to adopt. **Trust:** vendor-official page (wise.com/feature/wise-for-ai-mcp; launch reported Dec 17 by The Paypers). No launch date or country coverage is stated.

## Claude Code / workflow tooling (scheduled-task fleet, NAS)

1. **swk-tools/threebot** (#4135) — A self-hosted personal-agents app built on T3 Code:
   - persistent Claude Code sessions with plain-Markdown memory;
   - scheduled fresh-session routines, gated by zero-token scripts that decide whether a run is needed;
   - an encrypted local credential vault, MCP connectors, and a mobile web app with push notifications.

   **Why it matters:** It's the closest community match to Ali's scheduled-task fleet design (state file, objective gate, single ask) that could run on his own hardware. The zero-token gate is the "objective gate" idea done cheaply, and the vault is an alternative to a shared `.env`. Weigh it against the NAS Docker stack before adding another layer. **Trust:** unknown / install-with-caution (MIT, ★145, created Nov 2, pushed Dec 18; actively maintained).

## Thinking tools (Understand → Question → Analyze)

1. **JardiniTsai/spider-web** (#4133) — An agent skill that spreads an idea across materially different possibilities ("speed, altitude, depth, range") before a direction is chosen, then hands off to a structured grilling step. **Why it matters:** It fits the Understand/Question steps of Ali's standing process, for example Gammon offer shapes or Hypomone product scoping. It's a lighter companion to reasoning-toolkit (12-17). **Trust:** unknown / install-with-caution (MIT, ★4, created Nov 24, pushed Dec 17).

## Next move (PBD-OS)

1. **EmileBrunelle/vitae-agent-skill** (#4136) — Builds a résumé or CV in Typst, from scratch or by redesigning an existing PDF or Word résumé. It checks the rendered PDF instead of estimating: exact page count, measured page fill, no section split across a page break, and ATS text extraction. Delivery requires a recorded adversarial review, and it handles regional conventions. **Why it matters:** This is the credentials-and-positioning lane: a verified one- or two-page résumé for consulting or job applications under "Aliman Neal", checked against what ATS software actually extracts. **Trust:** unknown / install-with-caution (MIT, ★0, created Aug 15, pushed Dec 17).

## Lanes searched, nothing new in window
- **K-12 / Recess:** No new Claude-in-education move. Searches returned only the July/August Claude for Teachers launches (seen). New GitHub repos in the lane were adult self-study tutors, not teacher-facing (skipped log).
- **Populi / SIS / FERPA, QuickBooks, Postgres/NAS servers, grants, KSW:** Nothing new beyond Tier 1 item 2 (Git/Filesystem server patches). The GitHub search for lending, credit-union and SIS MCP servers created since Dec 14 returned only off-lane repos.
- **anthropics/skills, claude-plugins-official, claude-plugins-community, financial-services-plugins, claude-cookbooks:** No commits in window. Registry v1.8.35/v1.8.36 and its package-integrity preview are in the skipped log.
