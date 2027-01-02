# Skills Scout — 2027-01-02

_Scan window: Jan 1–2, 2027 (holiday-thin day). Sources: Tier 1 changelogs (Claude Code, Claude Desktop/Cowork), Claude status, SerpAPI last-24h (GitHub skills, GitHub MCP, Google News), built-in + Parallel web search. SerpAPI: 3/3 calls used. Deduped against seen-index (1,023 lines)._

## Official / Tier 1

1. **Claude Desktop v20.12914.0 (Dec 31)** — still bundles Claude Code 2.1.358. Windows low-memory crash fixes; fix for sites that crashed every load in the built-in browser; on some Windows 10 PCs with repeated PAGE_FAULT_IN_NONPAGED_AREA blue screens, Claude switches to a fallback start mode for 90 days (**Code-tab terminal and `!` commands stop working while it's on**). Admin side: `startDirectory` for `sshConfigs`, and Code-over-SSH for AWS IAM Identity Center / Google sign-in users. **Why it matters (Cowork lane):** if the Windows Code terminal suddenly stops working, this fallback mode is the likely reason, not a broken setup. **Trust:** Anthropic changelog, claude.com/docs/cowork/changelog.
2. **Dec 27 cloud-session file-loss incident: Anthropic's check window** — Anthropic says Cowork and Claude Code on the web sessions used **10:40–11:30 UTC on Dec 27** may have missing or damaged files (cloud-provider fault). The window was widened in the final update, so anyone who read only the 12:13 update checked too narrow a span. What to do: check files from sessions used in that window, continue in a new session if something is wrong, and don't delete or archive the old session. **Why it matters (scheduled tasks / Cowork hub):** any cloud-run task that wrote files in that window is suspect until checked. This scout runs at ~11:34 UTC and commits to GitHub, so its output is safe. **Trust:** Anthropic status page (status.claude.com/incidents/vvbkfxvwkx5m), relayed by Tech Times and CASRAI (Tier 2 press).
3. **Claude Code**: no release since 2.1.358 (Dec 24). Nothing new.

## Meridia / Hypomone — fintech & lending data

4. **Credit Union Ledger MCP, creditunions.online** — a free, read-only Streamable HTTP MCP (`https://creditunions.online/mcp`, no key, no sign-up) plus a static JSON API, covering all **4,299 credit unions** in NCUA's Q2 2026 call report. It has 9 tools: search, get (every ratio with peer percentiles, five quarters, branch offices), compare 2–6, rank by metric/state/peer group, peer_report, state_summary, find_offices (ZIP/county, hours, ATM), best_credit_unions and list_metrics. The compilation is CC BY 4.0 with attribution. **Why it matters:** this is probably the "unnamed FDIC+NCUA call-report MCP (4,299 CUs)" logged as revisit-if-named in yesterday's skipped log. It is a no-cost peer-benchmark source for Hypomone's market reads on misbanked operators (the credit unions near them) and for Meridia's Trust Index peer percentiles. It's a cheaper complement to Omni-53 (Pro/Elite only) and Origen Capital. **Trust:** Tier 4. Independent site, not affiliated with NCUA, data terms marked "draft." Check its ratios against NCUA before citing them.
5. **LendingWise LOS MCP (backfill, Dec 15)** — a loan-origination-system vendor's MCP. Claude and other MCP clients can query pipeline and conditions and create or update loans from uploaded documents, all within the user's own LOS permissions; borrowers are excluded. **Why it matters:** a reference for Hypomone Gate 3+ (the lending stack, parked behind counsel review per spec §10). It shows how a commercial LOS scopes agent write access by user role. Nothing to adopt now. **Trust:** Tier 2 vendor release notes (lendingwise.releasenotes.io).

## Aegis — governance, audit & approval patterns

6. **molarmuaz/SkillForum** — a self-hosted, zero-LLM "procedural memory" registry for agents: SQLite WAL+FTS5, **Bayesian trust ranking**, **typed failure isolation** (only `skill_wrong` lowers trust; auth, rate-limit and missing-tool failures don't), **deterministic server-side write-gates** that reject secrets, PII, hardcoded IDs and prompt injection (422), immutable behavioral versioning, RBAC, and an MCP wrapper with a SKILL.md. It ships Docker and docker-compose. MIT, created Dec 29, 216 tests. **Why it matters:** the typed-outcome trust model and write-gates are a concrete "governance, not guardrails" pattern for Aegis and for AIA corpus skill curation, and it runs on the NAS/Docker stack. **Trust:** Tier 4. New, single author. Read it as a pattern first.
7. **vmware-skills family (VMware-Pilot + shared policy library)** — 15 skills and 14 MCP servers. VMware-Pilot runs multi-skill workflows with planning, checkpoints, **write-step confirmation, audit logging and best-effort rollback**; VMware-Harden separates scan evidence from remediation execution. **Why it matters:** the VMware domain doesn't fit you, but the plan → checkpoint → confirm-write → audit → rollback loop is a clean reference design for Aegis governance-alert approvals (PR #8 lineage). **Trust:** Tier 4. Community org, not VMware/Broadcom official.

## MCP tooling & security

8. **GHSA-c258-5chc-p923: MCP Inspector ≥2.2.0, ≤2.21.0 (fixed in 2.22.0), Moderate 4.3, published Jan 2** — a malicious server can return deeply nested `structuredContent` that makes the Inspector UI's pretty-printer blow up (~4,000× memory amplification) or crash with a RangeError. It is availability-only: no data exposure. **Why it matters (MCP-building lane):** if you use Inspector to test the IRS-corpus MCP or other server builds, upgrade to 2.22.0 before connecting to third-party servers. **Trust:** Tier 1/2. Official modelcontextprotocol/inspector advisory.

## Lanes searched, nothing new
- **Recess / K-12:** only a Vietnamese-curriculum K-12 MCP (skipped log). Nothing US K-12, COPPA or teacher-facing.
- **Populi / SIS, Postgres/NAS:** nothing new in the window.
- **KSW (grants/music):** nothing.

## Ask for Ali
Pick what to adopt: (a) connect **creditunions.online MCP** as a free Hypomone/Meridia peer-data source (read-only, no key); (b) have Claude Code pull **SkillForum's** trust and write-gate design into an Aegis pattern note; (c) upgrade **MCP Inspector to 2.22.0** if you have it installed.
