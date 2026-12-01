# Skills Scout — 2026-12-01

_Last-24-48h scan. Sources: Tier 1 (Claude Code releases, claude.com), SerpAPI last-24h (3 calls: GitHub skills/plugins, MCP launch news, Anthropic news), web search across focus lanes. Deduped against seen-index._

## Official / Tier 1

### 1. Claude Security plugin now runs as a GitHub Action, plus Vulnerability Triage and attack-surface analysis (beta, Nov 30 – Dec 1)
- **What it is:** The Claude Security plugin for Claude Code can now run in GitHub Actions. It reviews each pull request for vulnerabilities and suggests fixes you can commit. If you make its status check required, it can block a merge. Also announced: **Vulnerability Triage**, which takes a SARIF results file from a scanner you already run and ranks the valid findings; attack-surface analysis; and a live terminal view of scans.
- **Why it matters:** This is a PR gate for the repos with live code. Plumbline handles FERPA-scoped Populi/QBO/Gusto data, Aegis has its FastAPI backend (PR #8), and Hypomone keeps its ledger in Postgres. It's an automated security review before anything merges, which fits the Aegis governance/approval pattern too.
- **Caveats:** Beta on paid plans, the Claude API and cloud providers. The Action does **not** accept subscription sign-in, so it needs an API key stored as a repo secret. Scans can use a lot of tokens, so trial it on one repo first.
- **Trust:** Tier 1 origin (ClaudeDevs post, Nov 30). Reported by Tier 2 press ([gbhackers, Dec 1](https://gbhackers.com/claude-code-security-plugin-scans-github-pull-requests/)). Before installing, confirm the setup steps in the official docs: [code.claude.com/docs/en/claude-security](https://code.claude.com/docs/en/claude-security).

## Claude Code / skills craft

### 2. xtieume/proveit: skills that won't mark work done until a check proves it
- **What it is:** Agent skills (Claude Code, Codex, Cursor) that go from spec to tests to shipped code. Each test has to be shown catching the bug it guards before the work counts as done. MIT, ★5, created Aug 17, active in the last 24h.
- **Why it matters:** It enforces "done means verified" on Plumbline and Aegis builds, and it would pair with your ask-card / done-means discipline. It could also be a pattern to borrow into skill-forge rather than install as-is.
- **Trust:** Tier 4, a small unknown author. Install with caution: read the SKILL.md and any scripts before installing, given the TrojanPony fake-skill campaign (seen 11-29). [github.com/xtieume/proveit](https://github.com/xtieume/proveit)

## Lanes searched, nothing new
- **Recess / K-12 (edtech, Claude for Teachers, MCP):** Only repeats (Claude for Teachers extension surfaced 11-27).
- **Meridia / Hypomone (lending/fintech MCP):** Only repeats (Carrington, Nymbus, Bud, LoanPro, Allocore).
- **Aegis (agent governance / MCP gateways):** No new launch in the window; results were older vendor gateway pages.
- **Populi / Postgres / NAS:** Nothing new.
- **Claude Code releases:** Still 2.1.332 (Nov 25, already surfaced). The managed-marketplace auto-update default flagged in 2.1.331 is now due (on or after Nov 30). See the skipped log.

## Your pick
Adopt the Claude Security GitHub Action on one repo (suggest Plumbline or Aegis) as a trial? It needs an API-key secret.
