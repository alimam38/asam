# Skills Scout — 2026-12-23

_Run: scheduled, Wed 2026-12-23 11:34 UTC. Window: Dec 21–23 (two older items included because they were never surfaced). SerpAPI used 3 of 3 calls: Google past-24h `site:github.com`, Google past-24h MCP in venture domains, and Google News. Also searched GitHub for repos created since Dec 21, and checked Anthropic's repos through Composio: `anthropics/skills` has one commit (#2448, logged as an increment); `claude-plugins-official` and `knowledge-work-plugins` have no commits since Dec 21. Claude Code is at 2.1.356 ("bug fixes and reliability improvements"). Every item was checked against the seen index by name and URL._

**Top of the stack:** Anthropic rewrote Claude's constitution on Dec 21. It now has explicit rules for multi-agent work, guidance on when to ask for human approval during long autonomous runs, and a CC0 licence. That is the vendor's own governance text, free to quote, and it lines up with Aegis's "governance not guardrails" thesis. Separately, a RELAI benchmark found that several popular skill packs installed here made coding agents *worse* in 18 of 24 tests. That is worth a skills audit before the new year.

## Official / Tier 1

1. **Claude's constitution, v2** (Dec 21; CC0 1.0). Changes:
   - A new section on autonomous work alongside other AI agents, other Claudes included. Claude cooperates with them as a professional would with colleagues, refuses illicit behaviour, and reports it to a human.
   - Guidance on when to ask for human approval during long-running tasks, and a rule against working around obstacles by illegitimate means.
   - If its principal hierarchy is compromised, Claude goes "safely passive".
   - The senior-employee heuristic is replaced by an "exemplary professional test", and unauthorized whistleblowing is ruled out.

   *Why it matters:* Aegis gets a primary source to cite for agent-to-agent norms and approval points. Under CC0 the text can be quoted or adapted in the AIA corpus and in Meridia/EIG patent and governance material without asking permission. It also governs how the hub's agent fleet behaves. — *Trust: Anthropic-verified.* https://www.anthropic.com/news/updating-claudes-constitution
2. **Two alignment technical reports, plus "Piloting a speed limit on AI self-improvement"** (Dec 21). One report covers alignment training methods and the other covers alignment evaluations. The speed-limit post reports what happened when Anthropic kept a frontier model out of capabilities research for 14 days.
   *Why it matters:* the evaluation report is reference material for Aegis's approval and audit design, and for the governance thesis behind the planned patents. Read it, don't adopt it; there's no tooling here. — *Trust: Anthropic-verified.* https://www.anthropic.com/research/aligning-claude · https://www.anthropic.com/news/piloting-a-speed-limit
3. **Projects can message each other** (beta, Dec 22; Pro, Max and Ultra, Claude apps only). A project can ask another of your projects a question and get the answer back. The first time, you choose **Allow once** or **Always allow**, and you can turn messaging off per project. The post doesn't say what data crosses between projects or whether there are limits.
   *Why it matters:* the Cowork-Master, Talbot Hall, Hypomone and Recess projects could query each other instead of going through the master handoff file. That fits the standing preference that lanes shouldn't be silos. Keep **Allow once** on anything Turner/FERPA until it's clear what data crosses. — *Trust: Anthropic-verified.* https://claude.com/changelog/projects-can-message-each-other
4. **Claude Developer Platform update** (Dec 22):
   - **Resumable Messages (beta, header `resumption-2026-10-08`):** a response cut off by `max_tokens`, a server timeout or `pause_turn` returns a token, and the client sends it back to continue where the response stopped.
   - **Enterprise usage and cost reports:** `model`, `product` and `context_window` can now be `null` for data from Nov 1. Some costs now appear during the month, so re-pull November and December.
   - **Claude Tag Bundle credentials and domains (beta):** Enterprise only.

   *Why it matters:* Resumable Messages helps long API jobs such as the cohort financial summary, the budget memo and corpus builds recover without starting over. The other two are Enterprise-only, so they apply only if a Turner Enterprise seat appears. — *Trust: Anthropic-verified.* https://docs.claude.com/en/release-notes/overview.md
5. **Claude Code's experimental advisor turns off by default on Jan 5, 2027** (CLI, Desktop and VS Code on Anthropic's own API and apps; Enterprise via AWS Marketplace is excepted). An environment variable re-enables it for now. Advisor calls count against usage or are billed. Claude Code 2.1.356 also shipped, with bug fixes only.
   *Why it matters:* any hub routine that relies on the advisor's second opinion loses it silently in two weeks. Check the variable name in the docs before then. — *Trust: Anthropic-verified.* https://claude.com/changelog/claude-code-advisor-turns-off-by-default · https://code.claude.com/docs/en/advisor

## Skill curation (skill-forge / hub)

6. **RELAI benchmark: popular skill packs made Claude Code, Codex and Antigravity worse in 18 of 24 tests** (study Dec 17; coverage Dec 19). RELAI ran 15 real merged bug fixes in five languages, three runs each, 1,260 runs in total, with and without each skill pack. Packs tested: **superpowers, mattpocock/skills, andrej-karpathy-skills**, ponytail, agent-skills and pstack. With the skill, agents produced fewer merge-ready fixes in 18 of 24 combinations. No pack significantly increased the number of tasks solved, and token costs often went up.
   *Why it matters:* this workspace auto-loads superpowers, beads-superpowers, mattpocock-skills and karpathy-coder at session start, among other process skills. Every session pays their token cost, and they may lower quality. A skill-forge audit could keep a pack on only where it measurably helps. Caveats: RELAI sells evaluation tools, each combination had only 45 runs, the tasks were coding only, and nobody has replicated it. — *Trust: Tier 4 (vendor study + blog); treat as a hypothesis to test.* https://relai.ai/blog/1-2m-github-stars-6-skills-most-made-claude-code-codex-and-antigravity-worse · https://pasqualepillitteri.it/en/news/44460/popular-skills-worse-claude-code-codex-relai-test

## Governance / audit for agents (Aegis)

7. **auditscan-sh/mcpproof**: a local policy gate that sits between an MCP client and its servers. It works like this:
   - It pins each server's identity and tool definitions in `mcp.lock` and catches drift.
   - It checks every `tools/call` against a deterministic policy (no model involved) for drift, secret egress, untrusted privileged calls and an egress allowlist.
   - It writes Ed25519/DSSE-signed receipts to a Merkle-checkpointed ledger that can be replayed offline.

   *Why it matters:* signed, replayable receipts for agent tool calls are the audit-trail primitive Aegis needs. Pinning tool definitions also defends the hub against a connector quietly changing its tools. Pre-alpha, with enforcement over stdio only. — *Trust: Tier 4 (Apache-2.0, ★3, created Dec 23).* https://github.com/auditscan-sh/mcpproof
8. **JorgeFi18/quote-desk-mcp**: a small reference MCP server built on Postgres and Docker. It can read a salesperson's quotes and *submit* them for approval, but it can never *approve* them. Permissions and approval rules are enforced by the server, not by the prompt, and every attempt, allowed or denied, goes to an `audit_log` table. The data is fictional.
   *Why it matters:* this is a clean template for "agent prepares, human approves" flows: Turner Bill Payment and LOC draw authorizations, Hypomone loan steps, and Aegis governance-alert approvals. It's a demo, not a product. — *Trust: Tier 4 (MIT, ★4, created Dec 22).* https://github.com/JorgeFi18/quote-desk-mcp

## Fintech / lending (Hypomone · Meridia)

9. **Nubank's MCP server for ChatGPT and Claude** (launched Dec 14; analysis Dec 22). Customers opt in inside the app, choose which data to share (balances, transactions, statements, card purchases, credit limits) and can revoke access at any time. The only write is *preparing* a Pix payment at participating merchants. Each one needs the customer's password in the app, with daily and per-payment caps. It can't send person-to-person transfers or request loans. BTG Pactual shipped a lookup-only version the same day.
   *Why it matters:* it's a working consumer-bank consent model for a member-facing Hypomone agent: scoped read, writes capped and approved in the institution's own app, revocable. The "access key is stored in the AI tool" detail is a data-custody question to settle up front. — *Trust: Tier 4 (ibl.ai blog about a real bank launch; confirm against Nubank's FAQ before citing).* https://ibl.ai/blog/nubank-for-ais-mcp-server-chatgpt-claude-what-banks-share

## Grants (KSW · Turner grant system · Recess)

10. **cyanheads/nsf-awards-mcp-server**: searches US National Science Foundation awards back to the 1950s by topic, investigator, institution, state, program or date. It reads full records with outcome reports and totals funding by year, program or institution, with read-only SQL over the staged results. It runs over STDIO or HTTP, and a public hosted endpoint is available.
    *Why it matters:* prior-award research for grant work, such as who NSF funds in Atlanta-area K-12 STEM or math education (Recess) and in music and education (KSW). It complements the Candid and Granted connectors, which cover foundations rather than federal awards. NSF is a narrow funder for a seminary, so it matters most for Recess and KSW. — *Trust: Tier 4 (Apache-2.0, ★1, created Dec 22; uses NSF's public API, not endorsed by NSF).* https://github.com/cyanheads/nsf-awards-mcp-server

## Legal / compliance (credit consulting · entities)

11. **ThomasMoreAI/legal-skills-open**: an open library of SKILL.md legal skills: 18,000+ skills across 54 jurisdictions and 410+ practice plugins, including fee calculators, case analysis, DPA review and securities disclosure. It runs in Claude Code and Cowork.
    *Why it matters:* there may be FCRA/FDCPA and entity-compliance skills worth mining for the credit-consulting and PBC/Meridia entity work. The volume suggests mostly generated content, and item 6 is a reason not to bulk-install, so pull individual skills and review them. Not legal advice. — *Trust: Tier 3/4 (Apache-2.0, ★162, created May 2026, active Dec 21).* https://github.com/ThomasMoreAI/legal-skills-open

## Lanes searched, nothing new
- **Recess / K-12:** no new Claude for Teachers or education-connector releases. The Dec 20–21 "AI can erode thinking" coverage (Politico, AA) builds on the "not intended for children" item already surfaced on 12-21, so it went to the skipped log.
- **Populi / SIS / Postgres / NAS:** nothing new and relevant. A Chinese university campus MCP and a local file-search MCP went to the skipped log.
- **Official plugin directory:** no commits to `claude-plugins-official` or `knowledge-work-plugins` since Dec 21.
