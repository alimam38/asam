# Skills Scout — 2026-11-29

_Scan window: last 24–48h (Nov 27–29). Sources: Tier 1 (Claude Code CHANGELOG, anthropics/skills, anthropics/claude-plugins-official, Anthropic news), SerpAPI 3/3 calls (Google News qdr:d hit; two site-scoped Google qdr:d queries returned no results), built-in web search, GitHub repo search (created ≥ Nov 25–27). Deduped against seen-index._

**Quiet weekend on the official side; the headline is a security warning.** A malware campaign is posing as "improved" Claude skills on GitHub. Read item 1 before installing any skill from a community repo, including the Tier 4 items below.

## Official / Tier 1
- Nothing new. Claude Code is still on **2.1.332** (already surfaced 11-25). No commits to `anthropics/skills` or `anthropics/claude-plugins-official` since Nov 27. Anthropic news in the window repeats items already logged (Skills over MCP, the Rust API migration, Artifacts as desktop apps, Claude Ship).

## Security / supply chain (cross-lane — read first)
1. **"TrojanPony": fake "improved" Claude Code skills and plugins spreading a Windows stealer.** AIR Security's research lab (report dated Nov 26, covered Nov 29) found **487 GitHub repos (413 of them forks)** publishing trojanized copies of popular coding-agent skills and plugins since July 2026. The payload is a renamed Notepad++ updater that installs the **MopsStealer** trojan. Per the report, many of these copies were still passing security scanners in late November. AIR's advice for anyone who ran one: reimage the machine and rotate credentials.
   - **Why it matters:** this hits every lane. Ali installs skills from GitHub on a Windows PC, and this scout surfaces Tier 4 repos daily.
   - **Practical guard:** install only from Tier 1/2 sources, or from repos you have read in full. Never run a bundled `.exe` or updater that comes with a skill. Consider a `PreSkillShellCommand` hook (added in Claude Code 2.1.332) to refuse inline shell commands when a skill loads.
   - **Trust:** Tier 2/4. This is a secondary report of AIR's research; the primary report was not read. Treat the numbers as reported, not verified. [mlq.ai](https://mlq.ai/news/fake-claude-code-skills-spread-a-windows-stealer-to-487-github-repos/)

## Claude Code / agentic context setup
2. **tornikeo/declaude** (MIT, ★43, created Nov 28). An agent skill plus a read-only forensic scanner. It finds silent overrides, planted rules, hidden permission denials and leaked secrets in agent config (CLAUDE.md, rules, settings).
   - **Why it matters:** it is a direct companion to item 1. You could point it at the asam repo's `.claude/` folder and at any community skill before installing it. Its read-only design also fits the Aegis audit pattern.
   - **Trust:** Tier 4. New and unvetted. Read the scanner's source before running it. [github](https://github.com/tornikeo/declaude)
3. **shifulegend/claude-ready** (MIT, ★66, created Nov 28). A one-command `/claude-ready` skill that audits a repo and scaffolds a lean CLAUDE.md, scoped rules, permissions and hooks.
   - **Why it matters:** it sets up agentic context for the asam, Plumbline and Hypomone repos (the Hypomone build commit has not landed yet) instead of relying on one-shot prompts.
   - **Trust:** Tier 4, created a day ago. It writes to repo config, so run it on a branch and diff the result. [github](https://github.com/shifulegend/claude-ready)

## Aegis — governance / audit trail
4. **Jokudneh/mcp-sentinel** (MIT, ★14, created Nov 27). A zero-dependency stdio firewall and JSONL "flight recorder" for MCP servers: every tool call is filtered and logged to a file.
   - **Why it matters:** this is a concrete pattern for Aegis audit trails and governance-alert approvals. It could also give Plumbline's FERPA-scoped MCP calls an append-only log.
   - **Trust:** Tier 4. Study it as a design pattern, not a dependency. [github](https://github.com/Jokudneh/mcp-sentinel)

## Lanes searched, nothing new
- **Recess / K-12:** only repeats (Claude for Teachers, AFT/UFT protections, Learning Commons).
- **Meridia / Hypomone (lending / fintech MCP):** only already-logged vendors (Blend, Nymbus, Bud, Carrington, LoanPro, Wolters Kluwer).
- **Populi / SIS, Postgres / NAS, grants, KSW:** nothing in the window.

## Ask
Pick what to adopt. Suggested: act on item 1's guard (vetting rule plus hook) now. Trial item 2 (declaude) as a read-only scan of the asam repo.
