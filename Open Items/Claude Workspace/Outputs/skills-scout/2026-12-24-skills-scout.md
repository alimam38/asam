# Skills Scout — 2026-12-24

_Run: 2026-12-24 11:34 UTC (scheduled). Window: last 1–2 days. SerpAPI used: 3 of 3 calls (2× site:github.com qdr:d, 1× Google News qdr:d), plus built-in web search and GitHub API (anthropics/* commits since Dec 22, repo search created ≥ Dec 22). Deduped against seen-index (name + URL). 7 surfaced, 12 logged as skipped._

## Official / Tier 1

1. **Anthropic R&D Automation Index update — "How AI is changing AI research" (Dec 21).** About 51% of Anthropic's internal AI R&D work was at Automation Level 4 ("AI leads, human supervises, course-corrects and approves") by late November. That is up from 26% in August and under 1% in February. Agents wrote 96.4% of merged code changes on Nov 30, and nothing is at full autonomy (AL5). Measured across 542 workstreams on Epoch AI's AL0–AL5 scale.
   *Why it matters:* AIA / Aegis lane. An external, citable maturity scale (AL0–AL5) for "how much does the agent lead and where does the human approve." It maps directly onto governance-not-guardrails language and onto Aegis approval records. Worth borrowing the scale for the Plumbline/Hypomone governance docs instead of inventing one. Follows the 09-21 seen item (26%).
   *Trust:* Tier 1 (Anthropic publication). Numbers are Anthropic's own estimates, roughly ±5 pts. Sources: [unite.ai](https://www.unite.ai/anthropic-says-human-supervised-agents-lead-about-half-of-its-ai-r-and-d/) · [ai-tldr summary](https://ai-tldr.dev/releases/anthropic-how-ai-is-changing-ai-research/)

2. **OSS Scanner: early results and updates (Dec 22).** 594 open-source projects enrolled. 85,077 reports sent and 21,337 patched (25%; 36% for high/critical) as of Dec 15. The scanner now files through private GitHub Security Advisories. Eligibility follows OSS-Fuzz-style criteria (established, security-critical projects).
   *Why it matters:* Aegis / governance lane, as a pattern: batched machine findings, a proposed patch, maintainer triage, and a patch-rate metric. This is the same evidence-then-human-approval loop Aegis records. Ali's own repos are unlikely to qualify, so this is reference only, not something to adopt.
   *Trust:* Tier 1. [anthropic.com/research/oss-scanner-dec-2026](https://anthropic.com/research/oss-scanner-dec-2026)

3. **anthropics/crypto-notes (Dec 22).** Public repo of 222 cryptography research notes, each signed "By Claude." One "Initial release" commit, ~2.7 GB. Notes include post-quantum reviews of a Bitcoin output design and Zcash's Tachyon. The README says the notes are as-is and the repo takes no PRs or issues.
   *Why it matters:* Meridia / AIA corpus lane, as a pattern only: Anthropic publishing a model-authored working-notes corpus with a clear provenance byline and an explicit "rough notes, as-is" status. That is a useful precedent for how AIA corpus artifacts could be labelled. Nothing here is a tool to install.
   *Trust:* Tier 1 repo (github.com/anthropics). No Anthropic blog post accompanies it. [github.com/anthropics/crypto-notes](https://github.com/anthropics/crypto-notes)

4. **Claude Code 2.1.357 → 2.1.358 (Dec 23–24).** 2.1.357 is bug fixes only. 2.1.358: on Windows, auto mode now checks an `rm` in Git Bash whose target isn't written out (e.g. `cd out && rm -rf *`) instead of asking or refusing.
   *Why it matters:* Claude Code lane. A small but real change in what auto mode will do unattended on Windows. It matters for any scheduled or unattended Windows runs.
   *Trust:* Tier 1. [anthropics/claude-code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

## Aegis / governance & approval patterns (also Hypomone)

5. **tunnabri-ops/PL-9 (created Dec 22).** Zero-dependency Node 18 policy gate. Every tool call, payment, shell command or message is checked against a JSON policy before it runs, and gets allow / deny / approval (a human decides). Recorded decisions go into a hash-chained, tamper-evident audit log. CLI includes `pending`/`approve`, `audit verify`, policy lint scored 0–100, and a local web studio.
   *Why it matters:* Aegis + Hypomone. Small enough to read in one sitting as a reference design for the governance-alert approval records (PR #8) and for Hypomone's governance gate. Its "payment.send with amount cap → approval" example is the lending-adjacent case.
   *Trust:* Tier 4. MIT, ★0, single author, brand new. Read, don't depend on it. [github.com/tunnabri-ops/PL-9](https://github.com/tunnabri-ops/PL-9)

6. **averoftlabs/averoft-gate (created Dec 23).** "AI agent identity, authorization & runtime governance": registered agents with delegated authority, separation of duties, spend and rolling caps, human approvals, tamper-evident audit. Works over MCP (HTTP + stdio). The demo pauses a $24.5k PO, denies SoD self-approval and blocks payroll exfiltration.
   *Why it matters:* Aegis + Hypomone. Closest match yet to "governed finance actions," with explicit SoD and spend caps, which is the shape a member-lending approval flow needs. Compare against kya-gate (12-21) and quote-desk-mcp (12-23).
   *Trust:* Tier 4. The README says Apache-2.0 and beta v0.6.1, but GitHub's licence detector reports NOASSERTION, so check the LICENSE file before reusing code. ★0. [github.com/averoftlabs/averoft-gate](https://github.com/averoftlabs/averoft-gate)

## Caution / security

7. **CAUTION: impersonation wave of Windows "MCP" repos (Dec 22, ~22:15–23:35 UTC).** Each repo got ~127–140★ within hours, carries a NOASSERTION licence, and copies a real product's name: Ilhamyildiz62/make-mcp, alekseevgrigory/mcp-inspector, diasartem381/pipedream-mcp, divyajones/zapier-mcp, crngo/mcp-cli, banerjee-xin623/playwright-mcp, nugroho-jose/mcp-hub, Logic4ppRed/smithery-ai, L3iborisov07/goose-ai. The pattern matches the 12-21 star-farmed kit wave and the classic fake-installer lure.
   *Why it matters:* NAS / Windows toolchain lane. Install Zapier, Playwright, Smithery, Pipedream and MCP Inspector only from their official orgs or the official registry, never from look-alike repos. If anything was cloned from these, treat that machine as suspect.
   *Trust:* Tier 4, with likely malicious intent. Contents not executed or inspected. Don't install any of these.

## Lanes searched, nothing new
- **Recess / K-12:** no new teacher/K-12 skills or MCP servers in window. Claude for Teachers and k12-teacher-skills are already seen.
- **Meridia / Hypomone lending data:** only repeats (Nymbus, Narmi/Grasshopper, Bud, Carrington, Wolters Kluwer, Origen Capital = seen 12-10).
- **Populi / QuickBooks / SIS:** nothing new; results were noise.
- **Claude plugin directory / claude-plugins-official / knowledge-work-plugins:** no commits since Dec 22.

## Your pick (ask)
Adopt or read candidates: **#1** (borrow the AL0–AL5 scale for governance docs), **#5 / #6** (reference designs for the Aegis and Hypomone approval gate). Reply with numbers to adopt, park, or drop.
