# Skills Scout — 2026-12-31

_Window: Dec 29 → Dec 31 2026 (last ~48h). Sources: built-in web search, GitHub search via Composio, Releasebot mirror of the Claude Desktop changelog, SerpAPI (3 calls: two `qdr:d` site:github.com queries + one Google News query; Google News ignored the date filter, so that call returned mostly old items). Deduped against seen-index.md by name and URL._

**Top pick:** the Claude Desktop v20.10192.0 release (Dec 29). It adds managed projects, live artifacts in Code sessions, Claude offering to turn repeated steps into skills, and auto sign-in for managed MCP connectors. Several of these touch the Cowork hub, the scheduled tasks and skill-forge directly.

## Official / Tier 1

1. **Claude Desktop v20.10192.0 + v20.10192.1 (Dec 29–30; bundles Claude Code 2.1.358).** The biggest Desktop release since the Plugins page. What it adds:
   - **Claude offers to turn steps you repeat into a skill** (`skillCreationEnabled`). When Claude suggests a plugin, it waits up to 10 minutes for Add or Not now, then uses the plugin's skills in that same reply.
   - **Live artifacts in Code sessions on your computer** (`liveArtifactsEnabled`).
   - **`managedProjects`**: ready-made projects with instructions; each user gets a copy, and admin edits only reach copies the user hasn't changed.
   - **Auto-continue at the usage limit**: a stopped Code session picks up by itself when the limit resets (within 24h).
   - **Managed MCP connectors can sign in without a Connect press** (`oauth.autoConnect` from the Windows sign-in, `oauth.enterpriseManaged` from an identity provider such as Okta).
   - **Interactive content cards** (`mcpAppWidgetsEnabled`); **skill scanning now also covers uploaded plugins**; **`.mcpb`/`.dxt` tools packed in plugins now reach Claude**; **scheduled tasks no longer lose a time saved just as they run**.

   **Why it matters:** Cowork hub / scheduled tasks (the scheduling fix and auto-continue affect this very job); skill-forge and SKILL.md curation (the skill offer and the plugin scan); Plumbline and Aegis (managed projects as the delivery model for packaged institutional workflows; enterprise-managed MCP sign-in for a Turner tenant).
   **Trust:** Tier 1, Anthropic's own changelog (claude.com/docs/cowork/changelog), read through the Releasebot mirror. Enterprise keys apply to Team/Enterprise admin setups. → https://claude.com/docs/cowork/changelog#v20-10192-1 · https://releasebot.io/updates/anthropic

_Rest of Tier 1 is quiet:_ no Claude Code entry after 2.1.358 (Dec 24), and no commits since Dec 29 12:00 UTC to anthropics/skills, claude-plugins-official, knowledge-work-plugins or k12-teacher-skills.

## Meridia / Hypomone — fintech & lending data

2. **MonitorBankRates MCP connector** (remote, no auth, Streamable HTTP, `https://mcp.monitorbankrates.com/mcp`). 8 tools:
   - live best rates and national/state daily averages with history (CD, savings, money market, mortgage, HELOC, auto, personal), collected from published rate sheets of more than 8,000 banks and credit unions;
   - institution lookup with a health letter grade, star rating and Texas ratio;
   - top mortgage lenders from federal HMDA data;
   - loan payment calculators and housing-affordability and insurance-burden indexes.

   Each result carries an as-of date, a source and a link back.
   **Why it matters:** Hypomone pricing benchmarks (what misbanked members are offered elsewhere) and the integra-core FRED/FDIC/HMDA platform. The HMDA lender ranking and institution health grade are the useful parts. Related hosted rate MCPs from the same scan: **RateZip** (savings/CD/mortgage/HELOC, compares against the FDIC national average) and **BrinkerAdvisor Rates** (CD/money-market/Treasury records with source links; also ships as a Claude plugin).
   **Trust:** Tier 2/4. Listed on mcp.so (marked verified there) and on the vendor's own connector page. The health-grade and Texas-ratio methods aren't documented, so check numbers against FDIC call reports before relying on them. Launch date not stated. → https://www.monitorbankrates.com/connector · https://mcp.so/servers/monitorbankrates

## Claude Code / MCP building

3. **ivaldesb/mcp-check**: zero-dependency Go CLI that acts as a CI gate for MCP servers over stdio and Streamable HTTP. It checks:
   - contract and schema validity;
   - stdout pollution and clean exit;
   - token budget per tool;
   - missing parameter descriptions;
   - safe fuzzing, limited to `readOnlyHint` tools.

   Output is SARIF/JSON with exit codes 0/1/2.
   **Why it matters:** the IRS-corpus MCP and taxdesk builds, and any Plumbline/Populi MCP before it is published to the registry. It complements xiaoyuCR7/mcp-skill-gate (already seen), which lints skills rather than servers.
   **Trust:** Tier 4. MIT, ★2, created Dec 30; installer verifies SHA256. Build from source rather than piping `install.sh` into sh. → https://github.com/ivaldesb/mcp-check

## Aegis — governance / approval / audit patterns

4. **Mentioum/decision-mcp**: an MCP server in front of a local decision model (e.g. Clef 2 on llama.cpp) on your private network. Agents ask it typed questions (yes/no, choice, score) and get calibrated probabilities back. Rules are saved as **versioned JSON rubrics**, so every agent applies the same criteria.
   **Why it matters:** Aegis governance-alert approvals (cheap, consistent policy checks before an agent acts, run on your own hardware) and the NAS/Docker stack (Tailscale-hosted). It is also a concrete shape for "governance not guardrails": the policy lives as versioned data, not as a prompt.
   **Trust:** Tier 4. MIT, ★5, created Dec 29. Probabilities are only as good as the local model; test it on your own cases first. → https://github.com/Mentioum/decision-mcp

5. **usesyna/syna**: self-hosted workspace (pages, databases, chat, whiteboards, forms, public sites) with a built-in MCP server. Every item has a confidentiality level, and the **same permission check applies to people, search, its Q&A and agents**. Connectors sync GitHub, Jira, Gmail and more. Runs on Docker Compose.
   **Why it matters:** NAS/Docker (Synology) and AIA corpus. It is a reference for per-item confidentiality enforced at the MCP layer, the pattern Plumbline needs for FERPA-scoped data and Aegis needs for approvals.
   **Trust:** Tier 4. AGPL-3.0 (a copyleft licence: changes you make to it can't stay closed if you offer it as a service, so read it as a reference, not a base for a packaged SaaS), ★36, created Dec 29. → https://github.com/usesyna/syna

## Lanes searched with nothing new

- **Recess / K-12:** no new items. Only repeats (Claude for Teachers, Learning Commons, k12-lesson-toolkit) and non-US campus portals.
- **Populi / SIS, Postgres, QuickBooks, grants:** only repeats or thin learning repos. "grantlia-dev/skills" turned out to be client-access onboarding, not grants.
- **KSW:** nothing new.

---
**Ask:** pick which to adopt or trial. Suggested order: (1) review the Desktop release settings for the hub and scheduled tasks; (2) add MonitorBankRates as a Hypomone research connector; (3) put mcp-check into the irs-corpus CI.
