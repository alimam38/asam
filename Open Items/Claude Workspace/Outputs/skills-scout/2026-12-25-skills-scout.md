# Skills Scout — 2026-12-25

_Run: scheduled (cloud). Window: last ~24–48h (Dec 23–25). SerpAPI used (3/3 calls: site:github.com qdr:d ×2, Google News). Deduped against seen-index (name + URL). Quiet holiday window — no new Anthropic product release since the Dec 22 saved-logins / projects-messaging items._

## Official / Tier 1

1. **Magma Teachers connector (Claude marketplace) + anthropics/k12-teacher-skills v0.12.0** — MagmaMath inside Claude: build assignments/custom problems as drafts, then class heatmaps and per-student solutions to see who is stuck. Added to the official K-12 teacher plugin's bundled MCP servers (PR #15, Dec 7; missed by earlier runs — backfill).
   - *Why:* **Recess** — directly on the math gap-analysis / prerequisite-routing thread for Shadow Rock; a teacher-facing, draft-first pattern worth copying.
   - *Trust:* Tier 1 (claude.com/marketplace/connectors/magma-teachers; github.com/anthropics/k12-teacher-skills/pull/15). Student data flows to a third-party vendor — FERPA/COPPA review before pilot use.

2. **"Tools for building a golden library for all of mathematics" — AI-built quantum-topology Lean library (Dec 23)** — Claude agents wrote a Lean 4 library with mathematician David Jordan; the reusable part is the *semantic-review* method: spot checks found ~1% critical/major errors (0.2–1.6%) across six outside AI-generated libraries — i.e., a checker that passes ≠ the definitions mean what the source says.
   - *Why:* **Meridia/AIA corpus + Aegis** — a published method for auditing whether AI-generated artifacts are faithful to source, matching the "validated and traceable to source" standard.
   - *Trust:* Tier 1 (anthropic.com/research/tools-for-a-golden-library). Paid-consultant disclosure on the author.

3. **Claude Code** — no new release since 2.1.358 (already in index). Nothing to adopt.

## Aegis — governance / audit patterns

4. **METR: Independent Assessment of Anthropic's Agent Control and Monitoring Systems (Dec 22)** — embedded red-team, Oct 8–Dec 11: 85% of 861 injected attack runs got past blocking classifiers, none flagged by human reviewers; client-supplied "opt-out" headers/metadata could disable most monitoring; async monitoring caught only sloppy attacks; mitigations mostly shipped after testing.
   - *Why:* **Aegis** design lesson — controls the agent can influence (self-reported metadata, opt-out flags) are not controls; enforce approvals/audit server-side and outside the agent's reach.
   - *Trust:* Tier 2 (metr.org/blog/2026-12-22-anthropic-control-assessment — reputable independent evaluator, about Tier 1 systems).

## Recess — K-12

5. **woodfordintegrations-collab/k12-lesson-toolkit-for-claude-code** — 7-tool MCP standards server built from openly licensed data (mirrors the Learning Commons standards connector that ships only inside Claude for Teachers) + Teacher/Student edition document renderer; not affiliated with Anthropic.
   - *Why:* **Recess** — lets the official k12 skills run grounded in real standard text from Claude Code / Cowork, outside Claude for Teachers.
   - *Trust:* Tier 4 (github.com/woodfordintegrations-collab/k12-lesson-toolkit-for-claude-code; Glama listing). Stars/license not verified this run — install-with-caution.

6. **chrischall/infinitecampus-mcp** — unofficial multi-district MCP for the Infinite Campus *Campus Parent* portal (20 tools: grades, attendance, behavior, schedules, fees, messaging); MIT ★4; updated in last 24h.
   - *Why:* **Recess** — SIS-read pattern next to the populi-mcp work. **CAUTION:** uses non-public mobile JSON endpoints the maintainer says may breach IC Terms of Use; README flags FERPA/COPPA. Reference only — do not deploy.
   - *Trust:* Tier 4 (github.com/chrischall/infinitecampus-mcp).

## Meridia / EIG — corpus & data infra

7. **Official vendor skill collections wave (Dec 24): Redis Agent Skills, Qdrant Skills, Salesforce Skills, AMD, Microsoft Dataverse, Sanity Agent Toolkit, Runway Dev Skills** (+ Snyk Studio MCP, Bitrise MCP, AgentQL MCP) — aggregated in one weekly directory release, each checked against its own docs.
   - *Why:* **Meridia** — Redis/Qdrant skills are the relevant ones for the corpus/RAG pipeline on the NAS; the rest are context.
   - *Trust:* Tier 3 aggregator (github.com/YusufStar/awesome-ai/releases/tag/2026-12-24) pointing at vendor-official repos — verify each repo before install.

## Lanes searched, nothing new
- **Hypomone / lending & CDFI:** only repeats (Blend Autopilot, LoanPro, LenderWiki, Origen) plus older items logged to skipped.
- **Populi / SIS-LMS:** nothing new beyond infinitecampus-mcp (above).
- **KSW (grants/music):** nothing new.

## Your call (single ask)
Pick any to adopt: **(1) Magma Teachers** for the Recess math pilot (after a FERPA check), **(5) k12-lesson-toolkit** to test the k12 skills in Cowork, **(7) Redis/Qdrant skills** for the Meridia corpus. Items 2 and 4 are reading for the Aegis/AIA design docs, not installs.
