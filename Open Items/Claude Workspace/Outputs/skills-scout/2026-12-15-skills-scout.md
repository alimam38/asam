# Skills Scout — 2026-12-15

_Window: Dec 14 – Dec 15, 2026 (UTC; a Monday–Tuesday window). Sources: the Claude Code CHANGELOG (2.1.347), the Claude changelog (claude.com/changelog) and Claude Platform release notes; commits since Dec 14 to anthropics/claude-code, claude-plugins-official, anthropics/skills, claude-agent-sdk-python, modelcontextprotocol/servers, /modelcontextprotocol and /registry (via Composio GitHub); new awesome-claude-code submissions (#4029–#4056); SerpAPI (3 calls: Google last-24h site:github.com skills/plugins/MCP, Google News, and a Google last-24h query for the education and lending lanes); built-in web search for each lane; GitHub repo metadata checks. Deduped against seen-index.md and skipped-log.md._

**Ask for Ali:** pick what to adopt. Anthropic shipped a lot on Monday after two quiet days. Top picks: **(1) Claude Design: move or download anything left on the old claude.ai/design site now.** It closed Dec 14; old projects will be deleted, and its chats and comments can no longer be read. This touches open item #5. **(2) Claude Code 2.1.347: check any of your skills or commands that contain a dollar amount** such as `$20`. Arguments used to overwrite them; now `$N` takes one digit only, so a skill that used `$10` or higher must switch to `$ARGUMENTS[10]`. Turner and PBC skills with fees in them are the ones to check. **(3) Plumbline / Turner IE dashboard: look at the Clema MCP** for IPEDS and College Scorecard peer data. **(4) Recess: note that Anthropic signed the AFT school AI standard,** which now binds its school-district contracts.

---

## Official / Tier 1

**1. Claude Code 2.1.347** (Dec 14)
- **What:** A large release. The parts that touch your work:
  - **Skill arguments:** prices such as `$20` in skills and commands are no longer overwritten by arguments, and `$N` now means one digit. Use `$ARGUMENTS[10]` for the eleventh argument onward.
  - **Memory:** fixed Claude overwriting saved memories it hadn't read, and lines another session had added to `MEMORY.md`.
  - **Hooks:** fixed `SessionStart` hooks that append to `CLAUDE_ENV_FILE` adding the same lines at every resume and compaction (this could make every Bash command fail).
  - **Plugins:** fixed plugins listed in your own `enabledPlugins` not loading when they weren't on the computer yet, and claude.ai plugins never loading in short `claude -p` runs (relevant to scheduled tasks).
  - **Safety:** a built-in check now refuses to `rm` your home folder, the whole disk or a top-level system folder, even inside a script. When auto mode blocks an action, a prompt now lets you allow it once (`ctrl+x o`) or always (`ctrl+x y`).
  - **New:** `/eval-builder` (beta, paid plans) replays `/code-review` on your past pull requests so you can see whether a `REVIEW.md` change helps. MCP tasks (long-running tool calls) now work in forks and subagents.
  - Claude Agent SDK for Python **v0.2.194** bundles this CLI, and `set_permission_mode` now returns the mode in effect.
- **Why it matters:** The `$N` change can silently change what a skill says, so it matters for skill-forge and for every skill you've written. The memory and `CLAUDE_ENV_FILE` fixes help the hub's long sessions and the `.env` loading pattern. The `enabledPlugins` and `claude -p` fixes help scheduled runs like this one.
- **Trust:** Tier 1 ([changelog](https://code.claude.com/docs/en/changelog); [SDK v0.2.194](https://github.com/anthropics/claude-agent-sdk-python/commits/main)).

**2. Claude Design is now inside Claude; the standalone site closed Dec 14**
- **What:** You can start a design in any chat, in Claude Code or from the Artifacts page, and it opens on a full canvas. It's on every plan, Free included. claude.ai/design now redirects to Claude. Projects from the old site will be deleted, and the Help Center explains how to move or download them first. Chats and comments from the old site don't move over and can no longer be read.
- **Why it matters:** Open item #5 asks when to use Claude Design for mockups and prototypes. That question is now "use Claude." What's left to do is rescue any old projects (Plumbline, Gammon or Recess mockups) before they're deleted. This finishes the Dec 1 notice already in the index.
- **Trust:** Tier 1 ([changelog](https://claude.com/changelog/claude-design-built-into-claude); [migration help](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)).

**3. Plugins API is generally available** (Dec 14)
- **What:** Claude Enterprise admins can list every plugin in the organization, publish new versions from their own pipelines, choose which version members get, and control who can use each plugin, with no beta header. **Watch out:** responses without the header return `content_scan.reason` values with underscores (`credential_exposure`), while older SDKs that still send the header get hyphens.
- **Why it matters:** This is how a packaged plugin set would be shipped and versioned inside an Enterprise customer. It matters for the "institutional software set" goal and for any future Gammon delivery. It does nothing for you on Pro/Max, and it isn't available to Console or HIPAA-enabled organizations.
- **Trust:** Tier 1 ([changelog](https://claude.com/changelog/plugins-api-is-generally-available); [release notes](https://platform.claude.com/docs/en/release-notes/overview); [docs](https://platform.claude.com/docs/en/manage-claude/plugins-api)).

**4. Smaller Claude app updates** (Dec 13–14)
- **Move chats into projects** (beta on Pro, Max and Ultra; can't be undone). Useful for filing Turner, PBC and venture chats into one place ([changelog](https://claude.com/changelog/move-chats-into-projects)).
- **Ask Claude for a Home Screen widget** on iPhone, iPad and Android (beta on Pro, Max and Ultra) ([changelog](https://claude.com/changelog/home-screen-widgets-from-claude)).
- **Ask about your VS Code terminal:** Claude reads the terminal and open tabs to explain a failed build. This confirms the Releasebot item logged as unverified yesterday ([changelog](https://claude.com/changelog/vs-code-reads-terminal-and-tabs)).
- **"Also shipped Dec 7–11":** undo a cleared Claude Code conversation in the desktop app, even after a restart; press `p` in `/workflows` to resume a stopped multi-agent workflow. Admins can block additions to the commands that run outside the sandbox. On Claude Desktop through Bedrock or Vertex (3P), admins can also turn off "Always allow" for connector writes and turn off live artifacts ([changelog](https://claude.com/changelog/also-shipped-december-7-2026)).
- Enterprise-only items (the Auto model router beta, Home in Organization settings) went to the skipped log.
- **Trust:** Tier 1.

**5. security-guidance 2.0.26** (Dec 14)
- **What:** Fewer false alarms: no `innerHTML` warning for a constant or sanitized value; commit-review findings in scripts and examples are kept; file names and the diff are read literally. Separately, the `mcp-tunnels` plugin dropped its "preview" wording. **The MCP tunnels docs still say research preview, Enterprise only**, so don't read that as GA.
- **Why it matters:** You run security-guidance, so expect quieter reviews.
- **Trust:** Tier 1 ([commits](https://github.com/anthropics/claude-plugins-official/commits/main)).

---

## Plumbline / Turner IE dashboard — higher-ed data

**6. Clema MCP** (official remote MCP server) [backfill; listing date not stated]
- **What:** Clema's remote MCP server at `https://mcp.clema.ai/mcp` (OAuth) answers higher-ed institutional research requests and runs SQL over IPEDS and College Scorecard data, with EADA in progress. It works with Claude and other AI clients and is listed in the official MCP Registry.
- **Why it matters:** The external IE dashboard and Plumbline both need peer benchmarks: enrollment, completions and finance against similar seminaries. This gives Claude cited federal data next to Populi (kisasa/populi-mcp, 12-08) without building an IPEDS loader on the NAS. It may also serve the SACSCOC narratives.
- **Trust:** Tier 2/4. Vendor-official ([registry entry](https://apitracker.io/mcp-marketplace/clema--mcp-b8d6e38aea9088c0837cd4b6); [product](https://clema.ai/higher-ed-co-pilot)). Pricing is unclear (the product sells institutional subscriptions). Spot-check figures against NCES IPEDS before using them in a report.

---

## Recess — K-12

**7. Anthropic signed the AFT/UFT "AI Safety and Privacy Standard for Schools"** (signed Nov 10; reported Dec 14)
- **What:** The standard is legally binding and now applies to Anthropic's existing contracts with school districts. It bars training on student or educator data (with one narrow student-protection exception), selling that data or using it for ads. Schools set how long data is kept and when it's deleted, and independent auditors check compliance. It also bans AI companions, features "designed to foster emotional attachment or dependency," and features that keep students engaged longer than a learning task needs.
- **Why it matters:** This gives Recess an outside reference for its governance correction ledger and FERPA discipline. If DeKalb asks how Claude handles student data, there is now a union-negotiated standard to point to. Its "no engagement-maximizing" rule is also a design rule Recess can adopt openly.
- **Trust:** Tier 2. AFT is the primary source for its own standard ([AFT article](https://www.aft.org/news/your-students-say-they-have-ai-friend-what-do-you-do); [standard PDF](https://www.aft.org/sites/default/files/media/documents/2026/NAfAI-School_AI_Privacy_Standards.pdf)). Anthropic's own announcement wasn't found in this run.

---

## Hub / skill curation

**8. AsItIs** (read-only linter for agent instruction files)
- **What:** A plugin and linter for CLAUDE.md, AGENTS.md, SKILL.md, subagent and rules files. It reports what Claude Code actually loads at launch and later, imports it won't follow (an AGENTS.md shadowed by CLAUDE.md, a broken `@path`), skill frontmatter it rejects, token budgets, and hidden or invisible instructions.
- **Why it matters:** For skill-forge and the hub, it tells you which instructions never reach Claude. It pairs with today's `$N` change, since both are about a skill saying something other than what you wrote.
- **Trust:** Tier 4. MIT, ★4, active Dec 14 ([repo](https://github.com/Katta041/asitis-agent-tools); [#4055](https://github.com/hesreallyhim/awesome-claude-code/issues/4055)). It's read-only, so it's low risk to try.

---

## Aegis — governance / audit

**9. bylines**
- **What:** It replays Claude Code (and Codex, Gemini CLI, Antigravity and Grok) session transcripts to check, line by line, that the code in a repo or pull request was actually produced in that session. It works as a receipt for agent work.
- **Why it matters:** WithHuman (12-14) answers "what caused this action." This answers "can we prove the agent produced this output." That is the provenance half of the governance-not-guardrails story and evidence the Trust Index could cite. Read it as a reference design.
- **Trust:** Tier 4. MIT, ★1, created Nov 30, pushed Dec 11 ([repo](https://github.com/kaamura-ai/bylines); [#4045](https://github.com/hesreallyhim/awesome-claude-code/issues/4045)).

**10. Mario Radar** (dependency breach alerts)
- **What:** A Claude Code plugin that lists the services and packages a project depends on (names only, no code or secrets) and reports breaches and serious flaws that affect them. At session start it shows open alerts, a skill checks each alert against the code and fixes what's needed, and a GitHub Action is included.
- **Why it matters:** Plumbline and the Hypomone ledger will carry vendor dependencies (Populi, QBO, Plaid). This is a light supply-chain watch alongside security-guidance. Optional.
- **Trust:** Tier 4. MIT, ★6, created Dec 1, active Dec 14 ([repo](https://github.com/SimplibotAI/mario-plugin); [#4037](https://github.com/hesreallyhim/awesome-claude-code/issues/4037)). Check what it sends to its alert service before enabling it.

---

## Lanes searched with nothing new in the window

- **Meridia / Hypomone (fintech, lending, CDFI):** no new tooling. LenderWiki and Origen Capital resurfaced (already logged). A cu-2 article on Cowork vs. workflow tools vs. Claude Code for credit unions went to the skipped log as context.
- **Populi / SIS:** nothing new beyond kisasa/populi-mcp (12-08).
- **Grants / KSW, WayPoint, NAS / Docker / Postgres:** nothing in the window.
- **Workload Authorization Grants** came up again in news (Cloud Wars, Dec 14). It's already in the index from 12-09.
