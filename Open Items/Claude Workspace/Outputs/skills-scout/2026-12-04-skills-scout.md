# Skills Scout — 2026-12-04

_Window: Dec 2–4 (last-24h emphasis). SerpAPI used: 2 of 3 calls (site:github.com qdr:d + Google News qdr:d). Deduped against seen-index (by name and URL). Every Tier 1 item below was checked against the live Anthropic changelogs._

**Top action:** export or move your Claude Design projects before **Dec 14**. The standalone claude.ai/design site closes that day (item 1).

## Official / Tier 1

1. **Claude Design moves into Claude; standalone claude.ai/design closes Dec 14** (Dec 1)
   - *What:* Design now lives inside the Claude apps. The standalone site shuts on Dec 14, and projects must be moved or downloaded before then.
   - *Why it matters:* Claude Design is a standing focus domain (open item #5, UI mockups and prototypes). Any Plumbline, Hypomone or Recess mockups still on the standalone site are at risk of loss.
   - *Trust:* Anthropic-verified. [claude.com/changelog](https://claude.com/changelog)
2. **Claude Code 2.1.336** (Dec 3)
   - *What:*
     - Hooks and a status line can now be set in Admin Console managed settings.
     - `claude plugin validate` warns when a plugin ships files in `bin/`.
     - New `allowedAdminConsoleOrgUUIDs` setting; base-URL support for Bedrock, Google Cloud and Foundry.
     - Auto mode reviews more Bash/PowerShell commands; `/model` hides retired models.
     - 114 bug fixes, covering memory use, Glob speed in big repos, and background sessions.
   - *Why it matters:* Managed hooks are an org-level governance control, a pattern for the Aegis lane. The validate warning matters for skill and plugin packaging (the SaaS-packaging goal).
   - *Trust:* Anthropic-verified. [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog)
3. **Claude Platform Terraform provider (beta)** (Dec 3)
   - *What:* Manages workspaces, service accounts, federation and Managed Agents resources as code (`anthropics/anthropic`).
   - *Why it matters:* Infrastructure-as-code for the Claude org is a governance and audit pattern (Aegis). It is also a reproducible setup path if Meridia or Hypomone run Managed Agents.
   - *Trust:* Anthropic-verified. [platform.claude.com release notes](https://platform.claude.com/docs/en/release-notes/overview)
4. **Memory controls in testing: per-app memory permissions + one-click Markdown ZIP export** (reported Nov 30)
   - *What:* A hidden settings page lets you choose which apps can read Claude memory. Only Claude Code is listed so far, with a read-only option. A separate button exports all memory as a ZIP of .md files.
   - *Why it matters:* This lines up with your persistent-corpus approach (AIA) and the hub's memory hygiene. Export-to-Markdown could feed the asam repo or corpus directly.
   - *Trust:* Tier 2 press about an unreleased Tier 1 feature. Watch item, not shipped. [testingcatalog.com](https://www.testingcatalog.com/anthropic-prepares-new-memory-controls-for-claude/)
5. **Claude Managed Agents on Amazon Bedrock (beta)** (Dec 1)
   - *What:* Managed Agents now run inside AWS. AWS bills the usage and controls access through IAM.
   - *Why it matters:* Lower priority. It only matters if a Hypomone or Meridia deployment ever needs AWS-native billing or procurement instead of the NAS.
   - *Trust:* Anthropic-verified. [claude.com/changelog](https://claude.com/changelog)

## Meridia / EIG — corpus, NAS, Postgres

6. **svetlovtech/capsa**
   - *What:* An encrypted memory and knowledge base for agents. Stores Markdown bundles in PostgreSQL with pgvector and serves them over MCP. 45★, created Dec 2.
   - *Why it matters:* Its storage model (Postgres plus pgvector plus MCP) matches the AIA corpus on the Synology NAS. Use it as a reference design for exposing the corpus to agents; it is not a drop-in.
   - *Trust:* Tier 4 (new, unknown author). Install with caution; review the code before pointing it at real corpus data.
   - [github.com/svetlovtech/capsa](https://github.com/svetlovtech/capsa)

## Aegis — governance, audit, approvals

7. **846652073ab-eng/agent-event-hooks**
   - *What:* Event middleware for coding agents: hooks, guardrails, deferred triggers and "refusal folding". 55★, created Dec 2.
   - *Why it matters:* A pattern source for governance-alert approvals and deferred human sign-off in the Aegis backend.
   - *Trust:* Tier 4. The account is opaque and numeric, and the repo gained stars fast. Read only; do not install without auditing it.
   - [github.com/846652073ab-eng/agent-event-hooks](https://github.com/846652073ab-eng/agent-event-hooks)
8. **andreline/qa-orchestrator**
   - *What:* A Claude Code plugin for quality engineering. Covers requirements, risk, strategy, execution with evidence, triage, and an independent audit with a traceable record. 2★, MIT.
   - *Why it matters:* Matches your "validated and traceable to source" standing process and Aegis audit trails. Its evidence-ledger structure is worth borrowing.
   - *Trust:* Tier 4.
   - [github.com/andreline/qa-orchestrator](https://github.com/andreline/qa-orchestrator)

## Product development / GTM (Plumbline, Hypomone)

9. **Piheros/product-skills**
   - *What:* 28 open-source PM skills: discovery, BRD/PRD, RICE, roadmaps, OKRs, Jira stories, UX review, KPIs and launch. MIT, 2★.
   - *Why it matters:* Fits the "taking ideas through gates" domain. It largely overlaps your installed pm-* plugins, so compare it with them rather than adopting it outright.
   - *Trust:* Tier 4.
   - [github.com/Piheros/product-skills](https://github.com/Piheros/product-skills)

## Lanes searched with nothing new in the window

- **Recess / K-12:** no new in-window education MCP servers or skills.
- **Hypomone / fintech lending:** Nymbus, Carrington Labs and Bud results are all repeats.
- **Populi / FERPA:** nothing new.
- **Grants / KSW:** nothing new.
