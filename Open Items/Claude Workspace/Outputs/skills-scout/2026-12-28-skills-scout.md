# Skills Scout — 2026-12-28 (Mon)

_Scope: last 24–48h. Search: built-in web search + SerpAPI (3 calls: GitHub skills/MCP last 24h, Google News "Anthropic Claude" last 24h, GitHub MCP × education/lending/FERPA/audit/QuickBooks/grants last week). Deduped against seen-index.md and skipped-log.md._
_Still quiet from official sources: claude.com/changelog's newest entry is Dec 22, and Claude Code is still at 2.1.358 (logged Dec 24). The main news is a Claude Desktop privacy story from Dec 27–28._

**Your call (the ask):** nothing to install today. Ranked: (1) **Claude Desktop device check**: just be aware of it. It's already turned off, so there's nothing to do unless you want a data-access request on record. It's also a useful disclosure lesson for Aegis and the Turner data posture. (2) **skills-vs-claude-md**: a 5-minute read if you're deciding where skill-forge procedures should live (CLAUDE.md, a skill, or a subagent).

---

## Official / Tier 1
- Nothing new since Dec 22. claude.com/changelog's newest entry is Dec 22 ("Projects can now message each other"). The Claude Code CHANGELOG is at 2.1.358, already in the seen index. There's no Anthropic news post for the device-check story below. Anthropic's only response so far is a staff post on X.

## Trust / privacy / governance (Aegis lane + daily Claude Desktop use)
- **Claude Desktop "Umber Finch" device check: Anthropic confirms it was a test and has turned it off** ([The Defiant, Dec 28](https://thedefiant.io/frontier/ai/anthropic-says-it-turned-off-claude-desktop-device-check) · [Search Engine Journal](https://www.searchenginejournal.com/anthropic-confirms-claude-desktop-spying-was-a-test/603119/) · [CyberInsider](https://cyberinsider.com/anthropic-claude-desktop-device-fingerprinting/) · [staff statement on X](https://x.com/addyosmani/status/2137276318526148657))
  - **What it is:** a developer found a server-driven device check, code-named "Umber Finch", in Claude Desktop for Windows. In one test the server asked for 26 checks, and an offline run produced a local report with 136 fields, including time zone, country code and system languages. That shows what the check *could* read, not what Anthropic actually received. Anthropic staff (Addy Osmani) said on Dec 27 that it was a test aimed at account farms and resellers, that "it didn't read your chats," and that the test has been turned off. No version numbers were given. Anthropic hasn't said what data it received or how long it kept it. The consumer privacy policy and the enterprise Desktop configuration guide don't mention it, and there's no admin switch for it.
  - **Why it matters:** you run Claude Desktop and Cowork every day, and Turner work (FERPA-adjacent student and housing data) goes through it. No action is needed because the check is off. If you want a record, an individual data-access request under the privacy policy is open to you. For **Aegis**, this is a live example of why a governed system should disclose every collection point and offer an admin switch for each.
  - **Trust:** Tier 2 press, with an Anthropic staff confirmation on X. No official Anthropic post or changelog entry yet. Watch for a fuller explanation, which Anthropic said would come if the check becomes part of its abuse-prevention program.

## Skill authoring / Claude Code setup (skill-forge lane)
- **turman17/skills-vs-claude-md** ([GitHub](https://github.com/turman17/skills-vs-claude-md) · [RESULTS.md](https://raw.githubusercontent.com/turman17/skills-vs-claude-md/main/RESULTS.md))
  - **What it is:** a small experiment that gives Claude Code the same project knowledge in 6 ways: none, CLAUDE.md, a skill, a subagent, pasted into the prompt, or a hybrid (CLAUDE.md holds the convention and points to a skill that holds the procedure). It ran 72 trials on Sonnet and Haiku for $3.14 in total. With no knowledge given, the agent skipped procedure steps in every run (0/6 on Sonnet). Every guided form got 6/6. A skill added only about 37 tokens of always-on context, against about 500 for CLAUDE.md. A subagent cost the most per run.
  - **Why it matters:** it backs your skill-forge pattern of keeping CLAUDE.md lean and putting procedures in skills, using measured numbers. That also helps keep Cowork-hub sessions cheap.
  - **Trust:** Tier 4. It has 0★, no licence, a single commit, and very small samples (1 to 3 runs per cell). Treat it as suggestive only.

## Lanes searched, nothing new
- **K-12 / Recess:** only items already seen (Claude for Teachers, Learning Commons, k12-lesson-toolkit, Google Classroom MCP, infinitecampus-mcp). OpenRaiser/EduGraph is a Chinese-curriculum knowledge graph and went to the skipped log.
- **Fintech / lending (Meridia / Hypomone):** only items already seen (Nymbus, Narmi, the Wolters Kluwer lending-MCP piece).
- **Populi / SIS, grants / KSW, NAS / Postgres:** nothing new. cyanheads/oecd-mcp-server and us-code-mcp-server went to the skipped log.
- **Official plugin / skills repos:** nothing new found. The Plugins API GA and SEP-2640 are already seen.
- **Claude Code skills churn:** design, media and hardware skill packs only. Details are in the skipped log.
