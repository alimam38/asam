# Skills Scout — 2026-12-06

_Window: Dec 5–6, 2026. SerpAPI used (3/3 calls: site:github.com qdr:d, Google News qdr:d, lane query qdr:w). Deduped against seen-index.md + skipped-log.md._

## Official / Tier 1
- **No new Tier 1 items in window.** Latest Claude Code is still 2.1.337 (Dec 4, surfaced 12-05); latest platform item is Inference-hook file checks (Dec 4, surfaced 12-05). Releasebot shows nothing dated Dec 5–6. — Trust: Anthropic-verified (changelog + release notes checked).

## Meridia / Hypomone — fintech & lending data
- **RateAPI MCP server** (`mcp.rateapi.dev/mcp`, + REST) — daily-updated published rates from 3,700+ US credit unions (auto, mortgage/refi, HELOC, personal, CDs, savings, money market), with membership-eligibility evidence per product; free API key. **Why it matters:** Hypomone's lending step needs a market benchmark for member loan pricing and "who can join" comparisons for misbanked operators — this is a ready, source-backed credit-union rate feed you could pull into the Postgres ledger spine or a Charter-intake comparison. **Trust:** Tier 4 — operator not named on the page, pricing limits not shown; verify the About/Transparency pages and data provenance before relying on it. Source: https://rateapi.dev/compare/credit-union-vs-bank-auto-loan-rates

## Tax practice / fractional CFO (PBC Management — TAX-OS lane)
- **Open Accountants MCP** (`openaccountants-mcp` on PyPI; github.com/openaccountants) — tax and accounting knowledge written and maintained by practicing accountants, served over MCP (also a Gemini CLI extension); org updated in last 24h. **Why it matters:** a citable reference layer for TaxAct-season Q&A and fractional-CFO memos, rather than model memory. Not listed in current-focus.md — surfaced generously because the tax lane is active in the hub; tell me to log future items here instead if it's out of scope. **Trust:** Tier 2/3 — listed on glama.ai, mcp.so, Smithery, claudemarketplaces.com; check jurisdiction coverage (it's global; US federal depth unverified). Source: https://github.com/openaccountants ; https://pypi.org/project/openaccountants-mcp

## Lanes searched, nothing new
- K-12 / Recess: only Claude for Teachers coverage (Sept skills; already known). Student-facing tutor skills logged to skipped.
- Populi / FERPA / SIS: none.
- Aegis governance/audit: only thin increments (logged to skipped).
- Grants / KSW: none.
- NAS / Postgres: only the awslabs postgres-mcp-server Kiro power (repo already surfaced).

## Ask
Pick any to adopt: **RateAPI MCP** (Hypomone pricing benchmark — I'd start by testing it read-only), **Open Accountants MCP** (TAX-OS reference). Reply "adopt <name>" or "skip".
