# Skills Scout — 2026-12-02

_Last-24-48h scan. Sources: Tier 1 (Claude Code changelog, Claude Help Center release notes), SerpAPI last-24h (3 calls: GitHub skills/plugins/MCP, Claude/Anthropic launch news, Google News across lending/education/governance), web search across focus lanes. Deduped against seen-index._

## Official / Tier 1

### 1. Claude Code 2.1.333 (Nov 30) and 2.1.334 (Dec 1): REVIEW.md rules for `/code-review`, plugin checks, more mod hooks
- **What it is:** Two new releases. `/code-review` now reads a **REVIEW.md** file, and 2.1.334 lets you put one in any folder (folder-level review rules). Also: you can tell Claude to stop one running agent of a workflow without ending the rest; `claude plugin validate` has more checks; new mod hooks and actions (`session.load`, `ui.key`, `tool.run`); SDK sessions end their background commands when the host is gone; the MCP servers dialog offers **Reconnect** before **Authenticate**; managed `PostToolUse` hooks changed.
- **Why it matters:** A REVIEW.md is a written review standard the agent applies on every review. Plumbline (FERPA scope: no student data in logs, Populi API2 paging rules) and Aegis (approval-gate rules in the FastAPI backend) could each carry one in their folder. It also pairs with the Claude Security GitHub Action surfaced yesterday. The plugin-validate checks help skill-forge output, and the Reconnect change matters for the Cowork connectors that keep dropping sign-in.
- **Trust:** Tier 1, Anthropic-verified ([code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog)). `optionalDependencies` in plugin manifests was already surfaced with 2.1.331 (11-27).

### 2. New Projects now in beta for Team and Enterprise plans (Nov 30)
- **What it is:** The redesigned Projects (hand Claude a stream of related work in one conversation) is now a beta on Team and Enterprise plans. An organization owner has to switch it on in Organization settings.
- **Why it matters:** This confirms yesterday's unverified watch item. If Turner or any venture workspace is on a Team/Enterprise plan, an owner can now give recurring lanes (Talbot Hall month-end, Plumbline build) a standing project. It's off until someone turns it on.
- **Trust:** Tier 1, Anthropic-verified ([Claude Help Center release notes](https://support.claude.com/en/articles/12138966-release-notes)).

## Lanes searched, nothing new
- **Recess / K-12:** Only older or undated items: education SIS MCP listings (OpenEMIS MCP Pro, Espen D6) with no launch date in the window. Logged to skipped as watch items.
- **Meridia / Hypomone (lending/fintech MCP):** Only repeats (Holvi, Subaio, Mollie, LoanPro, Personal Finance in Claude).
- **Aegis (agent governance / audit trail):** No new launch in the window; results were older gateway and toolkit pages (Microsoft Agent Governance Toolkit, MintMCP, Lumos).
- **Populi / Postgres / NAS:** Nothing new.
- **Skills/plugin GitHub churn (last 24h):** Off-focus or repeats (see skipped log).

## Your pick
Want a starter REVIEW.md written for one repo (Plumbline or Aegis) so `/code-review` enforces its rules?
