# Skills Scout — 2026-12-21

_Run: scheduled, Mon 2026-12-21 11:34 UTC. Window: Dec 19–21 (weekend — Anthropic repos quiet: no new Claude Code release since 2.1.353, no commits to claude-plugins-official / skills / knowledge-work-plugins / MCP spec since Dec 19). SerpAPI used (3/3 calls: 2× Google qdr:d site/keyword, 1× Google News qdr:d). Deduped against seen-index by name + URL._

**Top of the stack:** the Feb 16, 2027 auto-mode cutover is the one item with a deadline — scheduled tasks, `claude -p` scripts and any NAS runner need current versions or they can fail quietly.

## Official / Tier 1

1. **Auto mode changes on Feb 16, 2027 — action required** (claude.com changelog, Dec 18). Auto mode moves to server-side safety checks; client-side checks stop working. Keep it by running Claude Code ≥ 2.1.345, Claude Desktop ≥ 19.9903.1, Agent SDK Python ≥ 0.2.192 / TS ≥ 0.3.345, GitHub Action `@v1` (≥ 1.0.298); gateways/proxies must pass requests through unchanged; self-hosted runners must also drop `CLAUDE_CODE_AUTO_MODE_SERVER=0`. Otherwise scripts/CI/runners may fail "sometimes without a clear error."
   *Why it matters:* Cowork hub task fleet, any `claude -p` scripts (sosmon etc.), and a future NAS-hosted runner (Meridia/Hypomone Docker stack). Worth a one-line version check in the hub boot block before Feb 16. — *Trust: Anthropic-verified.* https://claude.com/changelog/auto-mode-changes-february-16
2. **Self-hosted Agent Proxy for Claude Code (beta)** (Dec 18). Sessions on self-hosted runners call internal APIs/tools without being handed those services' credentials.
   *Why it matters:* the clean answer to "agents on the NAS reaching Postgres/Populi/QBO without reading the hub `.env`" — Aegis credential-isolation pattern, Meridia/Hypomone NAS ops. — *Trust: Anthropic-verified.* https://claude.com/changelog/proxy-for-self-hosted-claude-code
3. **Claude sees images returned by remote MCP tools (Messages API, beta)** (Dec 18). A remote MCP tool that returns an image now reaches the model as the image, not a text stub.
   *Why it matters:* MCP-server building lane — a Plumbline/Populi MCP can return rendered charts or scanned forms (Talbot packets) for the model to read directly. API-side only for now. — *Trust: Anthropic-verified.* https://claude.com/changelog/mcp-tool-images-on-the-messages-api
4. **Browser-task credential handling: saved logins (beta), secure form for PINs/API keys, Team-plan 2-step code fill with approval** (Dec 18).
   *Why it matters:* cloud-browser tasks against Populi / QBO / bank portals can sign in without pasting secrets into chat; approval-gated 2FA fill is a governance-not-guardrails example for Aegis. Check plan coverage before relying on it. — *Trust: Anthropic-verified.* https://claude.com/changelog/saved-logins-for-browser-tasks · https://claude.com/changelog/secure-form-pins-and-api-keys

## Recess / K-12

5. **Anthropic on record: "Claude is not intended for children, and tools for school students need to be purpose-built with appropriate supervision"** (Anthropic submission to an Australian inquiry, reported Dec 15 via Epoch Times/ZeroHedge, re-reported Dec 21 India Today; cites its junior-engineer study: 50% vs 67% skill retention with vs without AI).
   *Why it matters:* a quotable vendor position for Recess's governance constraints — teacher-facing, supervised, purpose-built; supports keeping student-facing features out of the Shadow Rock pilot. — *Trust: Tier 2 press quoting Anthropic; primary submission not located — verify before citing externally.* https://www.zerohedge.com/ai/australians-are-second-heaviest-claude-users-world-anthropic-warns-ai-could-erode-young-minds
6. **CallmeLudii/learn-dont-copy** — hint-first tutor skill: diagnoses the misconception (e.g., adding denominators in 1/2+1/3), offers a hint or a worked example on *different* numbers, then a no-help transfer problem scored by step. Browser demo included.
   *Why it matters:* same shape as Recess math-gap / prerequisite routing — a teacher could use it to model "productive struggle" prompts. Built for learners; under Anthropic's 18+ terms, use teacher-side only. — *Trust: Tier 4, new repo (Dec 19), ★0, no licence file — read before reuse.* https://github.com/CallmeLudii/learn-dont-copy

## Meridia / Hypomone (fintech, lending)

7. **joehahn/agent-banking-research — "Block, Allow, or Build a Door"**: ~2,900-word sourced paper (48 sources, Dec 2026) on what community banks and credit unions should do about the AI agents customers bring to their accounts; each research note labelled verified vs secondhand. Repo also documents the method (Claude Code research agents + cross-model fact-check). CC BY 4.0.
   *Why it matters:* Hypomone is a membership-lending institution for misbanked operators — members will arrive with agents; this frames the policy choice early and is citable (CC BY) in the Charter/market reads. — *Trust: Tier 4 (independent consultant), not legal advice.* https://github.com/joehahn/agent-banking-research

## Aegis (governance, approvals, audit trail)

8. **connoroday/kya-gate** — small gateway that holds the Stripe key instead of the agent: short-lived grants bound to one authenticated customer, dollar caps, checks the real charge before money moves, holds large refunds for a human, writes an audit trail; demo shows prompt-injected refunds blocked.
   *Why it matters:* "a prompt is not a control" in working code — direct template for Hypomone disbursements/fee reversals and an Aegis reference design. — *Trust: Tier 4, Apache-2.0, pre-1.0 (29 tests), ★0, created Dec 19.* https://github.com/connoroday/kya-gate
9. **Hello-Sri/agentic-erp-platform-public** — ERP-agnostic governance layer: agents read freely, every write held as an approval request, durable audit log, local approve/reject dashboard, MCP gateway; SAP B1 adapter + mock adapter.
   *Why it matters:* mirrors Aegis's governance-alert approvals (PR #8) — useful pattern for a QBO adapter behind Plumbline. — *Trust: Tier 4, "public demo copy", no licence (reference only, don't vendor), created Dec 21.* https://github.com/Hello-Sri/agentic-erp-platform-public

## Skill curation / supply chain

10. **CAUTION — templated "curated Agent Skills kit" wave (Dec 21).** Dozens of new repos from fresh accounts (e.g., quail8286/postgres-rls-kit, falconer1340/vector-search-rag-kit, jordan4391/supabase-edge-kit, yogurtharbour7092/mcp-claude-kit) each hit ~199–200★ within hours; all install via `npx skills add`, and contents don't match titles (the "PostgreSQL RLS" kit ships python-architecture / react-native skills). Star-farm pattern.
    *Why it matters:* these surface on top of searches for Postgres/RAG/MCP skills — exactly Ali's lanes. Do not install; ignore star counts on day-old skill repos. — *Trust: Tier 4 — unknown, do not install.*

## Lanes searched, nothing new
- Populi / SIS: nothing new. QuickBooks: only SEO/affiliate spam repos plus a QuickBooks Desktop plugin (logged). Grants/KSW: nothing. Postgres/NAS: only the spam wave above.

## Ask
Pick any to adopt or act on: (1) add an auto-mode version check to the hub before Feb 16; (2) Agent Proxy for a NAS runner; (7) read the agent-banking paper for Hypomone; (8)/(9) as Aegis reference patterns.
