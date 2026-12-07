# Skills Scout — 2026-12-07

_Window: Dec 6–7, 2026. SerpAPI used (3/3 calls: site:github.com qdr:d, Google News qdr:d, venture-lane query qdr:d). GitHub repo search (created ≥ Dec 5) across topic:claude-skills / agent-skills / mcp-server. Deduped against seen-index.md + skipped-log.md._

## Official / Tier 1
- **Claude-drafted feedback is on by default — and is drawing press today (Dec 7).** When a tool keeps failing or Claude can't finish something, Claude Code writes a short bug report, queues it, and shows a card above the prompt. Drafts are saved locally under `~/.claude/feedback/drafts/`; nothing is sent until you press send. It shipped in late August (v2.1.238); v2.1.336 (Dec 3) cut how often it appears for mistakes that cost you nothing. Notebookcheck and Root-Nation say each draft spends model tokens. **Why it matters:** the hub fleet is scheduled and headless, and failure-heavy runs are exactly the ones that draft these reports. That costs tokens nobody reads. **Action:** in `/config`, set feedback drafting to *quiet* or *off* for the machines and runners that do scheduled work. The articles name no environment variable for this. **Trust:** the feature and changelog are Anthropic-verified; the token-cost framing is press (Tier 2/4). Sources: https://www.notebookcheck.net/Claude-Code-is-spending-your-tokens-writing-bug-reports-about-itself-and-it-s-on-by-default.1470412.0.html ; https://code.claude.com/docs/en/changelog
- **No new Claude Code release in window.** The latest is still 2.1.337 (Dec 4, surfaced 12-05). 2.1.335 and 2.1.336 were surfaced 12-03 and 12-04.

## Claude platform — watch (Tier 2)
- **Claude on the web "new look" (opt-in beta, reported Dec 4).** Library now holds artifacts and older chats. Users with scheduled tasks get a **Scheduled** pin. You can make custom sidebar sections (Work, Ideas, …), Projects moves above Library, and Plugins and connectors sit under Explore. You can switch back from the account menu. **Why it matters:** the Cowork hub runs on scheduled tasks and live artifacts, and this changes where you find both. The Scheduled pin gives you one place to check this fleet's runs. **Trust:** TestingCatalog, Tier 2. There is no official post for the web redesign yet; Anthropic's changelog covers only the iOS refresh. Source: https://testingcatalog.com/anthropic-rolling-out-a-new-look-for-claude-on-the-web

## Meridia / Hypomone — fintech & lending data
- **Omni-53 MCP support (beta)** (backfill: announced Oct 16, not surfaced before). This is credit-union intelligence over MCP for Claude, ChatGPT and Copilot. It covers 4,500+ federally insured credit unions, with up to six years of quarterly NCUA 5300 Call Report trends, key ratios, peer percentile rankings, ranking by asset size, state or charter, and annual HMDA mortgage-lending summaries. **Why it matters:** this is the same public NCUA and HMDA ground the Meridia data platform (integra-core) is building on. It's a ready peer-benchmark layer to check your own pipeline against, and it pairs with the RateAPI rate feed (12-06) for Hypomone pricing comparisons. **Catch:** it's limited to Pro and Elite subscribers, and no pricing or endpoint is published. **Trust:** fintech trade press, Tier 2; verify with the vendor. Source: https://ffnews.com/news/omni-53-opens-credit-union-intelligence-to-chatgpt-claude-and-copilot-through-mc-1d5c9035

## NAS / Docker ops · Aegis & Plumbline hygiene
- **kerlos/cve-monitor** (Agent Skill, MIT, ★6, created Dec 6). It checks the exact versions you run against OSV.dev (GitHub Advisory, PyPA, Go, and the Debian/Ubuntu/Alpine trackers), flags actively exploited issues from CISA KEV, and uses NVD for CPE products. It covers code lockfiles, Debian/Ubuntu/Alpine hosts, and container images (through optional osv-scanner). It alerts only on critical or KEV issues, names the fix version, and rescans to confirm the fix. Install with `npx skills add kerlos/cve-monitor` or clone it; it needs Python 3.8+ and the standard library only. **Why it matters:** it gives the Synology Docker/Postgres stack, and the Aegis and Plumbline dependencies, a low-noise watch for exploited vulnerabilities. It could run as a weekly scheduled task. **Trust:** Tier 4, a new single author. It sends package names and versions (not source code) to OSV and NVD, and alert channels need their own secrets. Read the helper script before you run it. Source: https://github.com/kerlos/cve-monitor

## Lanes searched, nothing new
- K-12 / Recess: only Claude for Teachers coverage (already known).
- Populi / FERPA / SIS: none.
- Grants / KSW: none.
- Aegis governance and audit: only vendor marketing pages (Praesidia, Infinized, Gravitee), logged to skipped.
- Lending MCP press: the hits were all previously surfaced (Carrington Labs, Blend, Nymbus, Narmi×Grasshopper, Bud).

## Ask
Pick any to adopt:
- **Feedback drafting → quiet/off** (a config change on the scheduled-run machines; no install).
- **cve-monitor** (a weekly NAS/Docker CVE watch; I'd start by reading the helper and running one dry scan).
- **Omni-53** (only if a Pro/Elite trial makes sense for Meridia benchmarking).

Reply "adopt <name>" or "skip".
