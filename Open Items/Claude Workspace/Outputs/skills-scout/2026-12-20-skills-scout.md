# Skills Scout — 2026-12-20 (Sunday)

Window: Dec 18 evening → Dec 20 morning UTC. A quiet weekend: no Claude Code release after 2.1.353 (seen 12-19), no new claude-plugins-official or anthropics/skills commits, and no new awesome-claude-code submissions after #4142. SerpAPI used: 3 of 3 calls (two last-24h Google queries, one Google News).

**Your pick today:** 1 Tier 1 policy change to read (affects the private-model lane), 1 Tier 1 research release to watch, and 4 small community tools — two of them aimed at your own skill fleet.

## Official / Tier 1

1. **Anthropic: "Expanding our safeguards on AI research"** (Dec 19) — Starting with the *next* Opus model, Claude will by default refuse help with LLM pretraining data, tokenizers, model architectures, optimizers and scaling, at every model size. In Anthropic's apps, blocked requests fall back to an earlier Claude model on their own; API developers can opt in to that fallback. Non-LLM ML (financial models, fraud, recommendations) is said not to be targeted. The post does not address fine-tuning, RAG, or building apps on other models, and it describes no appeal process. **Why it matters:** your private/self-hosted model and fine-tuning exploration (Meridia corpus lane) — work that touches training a small LLM may route to an older model, and fine-tuning is left unclear. Worth noting before you scope that build. Trust: Anthropic-verified. — anthropic.com/news/expanding-safeguards-ai-research
2. **anthropics/rattle — Rattle research preview** (repo published Dec 17; press coverage Dec 18–20) — A Rust-like, dependently-typed language whose function contracts (`requires`/`ensures`) are proved all the way down to the x86 executable. Apache-2.0. It ships **two Agent Skills** you can copy into a skills folder. The README says it is unmaintained, not security-audited, takes no contributions, and should not be used in production. **Why it matters:** this is the "prove the invariant, don't just test it" direction for Aegis governance logic and for Hypomone's event/ledger spine. The 12-18 skip of quodlang said to revisit when ledger logic needs proved invariants; this is the Anthropic-backed version of that. **Watch, don't adopt.** Trust: Anthropic-verified (research preview). — github.com/anthropics/rattle

## Governance & your own skill fleet (Aegis lane)

3. **ARJ99/Twin-Skill** (created Dec 19–20; MIT ★1) — An audit-only skill that finds (a) the same skill name in both user and project scope, where one shadows the other, and (b) "twin skills": two skills with different names built for the same job but with clashing methods. Claude silently picks whichever description matches better. It recommends what to disable and never changes anything itself. **Why it matters:** your installed set has visible twins: several superpowers/brainstorming/plan/handoff/humanizer variants, plus three separate "using-superpowers" bootstraps. This is the governance-not-guardrails check for your own toolchain. Trust: unknown/community → install with caution; it is read-only by design. — github.com/ARJ99/Twin-Skill
4. **ElVisDstaiculescu5/bench** (v0.1; MIT ★1; tested on Windows 11 + Claude Code 2.1.x) — A Node CLI that sorts your skills, plugins and MCP servers into "kits" (for example tax, Turner, fiction) by flipping `skillOverrides` and `enabledPlugins` in `~/.claude/settings.json`. Tools outside the chosen kit drop to name-only or off, so each new chat starts lighter. It backs up settings and has `--dry-run`. **Why it matters:** with 100+ skills, every chat pays for the list in tokens and in wrong-skill picks. This pairs with Twin-Skill (find the conflicts, then load per job), and the per-lane kits map onto your hub's lane registry. Trust: unknown/community, day zero; it writes to your settings file, so dry-run first. — github.com/ElVisDstaiculescu5/bench

## NAS / Docker / PostgreSQL (Hypomone ledger, integra-core)

5. **akm1609/ultimate-dba-skill** (MIT ★3) — An engine-aware DBA skill: it audits a database from a read-only snapshot, reviews migrations, designs schemas, tunes queries, and adds project rules plus a CI check for performance regressions. It uses only the Python standard library and installs for Claude Code (`/dba`) or claude.ai. **Why it matters:** a second-opinion reviewer for the Hypomone event/ledger Postgres schema and the NAS integra-core database before either takes real traffic. Trust: unknown/community → read SKILL.md before installing; prefer the snapshot audit mode. — github.com/akm1609/ultimate-dba-skill

## Education / K-12 (Recess; Turner admissions)

6. **barlasardic/rec-letter** (Claude Code plugin; MIT ★1) — It interviews the recommender, builds a confirmed-facts sheet (only confirmed facts go in), drafts in the teacher's voice with `[CONFIRM: …]` gaps, runs four independent reviews, and revises once. It covers teacher, counselor, mentor and scholarship letters. **Why it matters:** a teacher-facing tool you could pilot at Shadow Rock, and a pattern for Turner letters. Its facts-first design matches your "refine, never fabricate" rule. FERPA caution: student details go to Claude, so use initials or de-identified facts. Trust: unknown/community → install with caution. — github.com/barlasardic/rec-letter

## Lanes searched, nothing new
- Claude Code / Agent SDK: still 2.1.353 (Dec 18).
- claude-plugins-official: only claude-for-manufacturing 1.0.2/1.0.3 (seen and skipped 12-19). anthropics/skills: no commits since Dec 15.
- MCP spec/servers: no new releases. Registry v1.8.40/v1.8.41 are preview-mode increments (in the skipped log).
- Fintech/lending data (FRED/FDIC/HMDA, Plaid, CRA/CDFI), Populi/SIS-LMS, QuickBooks, grants/nonprofit: nothing new in the window.
- awesome-claude-code: no submissions after #4142 (Dec 18).
