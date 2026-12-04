# Market scout — 2026-12-04 (Fri)

_Lookback: Tue Dec 1 → Thu Dec 3, 2026, plus early Dec 4 (Fri run). Sources: GitHub search (API, created:>2026-12-01), HN Algolia (6 queries, 433 stories), Anthropic changelog/CHANGELOG.md, Google News + X via SerpAPI (5 of 6 calls used), Readwise Reader (no new saves since Dec 1 — skipped). Seen-index deduped; skills/plugins/MCP-directory items left to the skills scout._

## Top picks (ranked)

### 1. Claude Managed Agents on Amazon Bedrock — beta, Dec 1
Anthropic's managed agent harness now runs on Bedrock, operated and billed by AWS with IAM access control. It handles long-running, resumable sessions (state kept server-side), streaming with mid-run interrupt, built-in caching and compaction, Bash/file/web tools, and MCP servers for outside tools. Tool execution runs **in the customer's own AWS account** on AgentCore Runtime (one container per session) and AgentCore Gateway, and **Amazon EventBridge can schedule runs**. Regions: US East/West, Canada, EU (Frankfurt, Stockholm, Ireland, London), APAC, São Paulo. Caveats: beta header `managed-agents-2026-04-01`, **no ZDR** (session state is retained), **no HIPAA BAA**. The ZDR route is the self-hosted Managed Agents release from Nov 12. A secondary report (single source, not verified) says AWS "AI Factories" now put Claude inside customer data centers.
- **Why it matters to Ali:** this is the first scheduled, governed agent harness inside a cloud account that an institution already contracts for. That makes it a credible deployment lane for packaging the institutional software set as SaaS: IAM, CloudTrail logging and EventBridge cron, all under the customer's own AWS bill. Your current scheduled-task fleet does the same job in Claude's cloud. Before any Turner/FERPA data goes through it, check how retention is handled, since there is no ZDR on the Bedrock path.
- Links: [Unite.AI](https://www.unite.ai/anthropic-launches-claude-managed-agents-beta-on-amazon-bedrock/) · [StreetInsider](https://www.streetinsider.com/Corporate+News/Anthropic+launches+Claude+Managed+Agents+for+Amazon+Bedrock+in+preview/27425420.html) · [AI Factories on-prem (unverified)](https://pasqualepillitteri.it/en/news/38734/claude-on-premises-aws-ai-factories) · [HN: "OpenAI and Claude models on prem via AWS AI Factories"](https://news.ycombinator.com/item?id=50730036)

### 2. Metabase rebuilt its MCP server: tool-design lessons from an analytics vendor (Dec 3)
This is a concrete teardown from an embedded-analytics company. Version 1 wrapped the REST API, and four separate tools could run a query. The rebuild has **24 tools and no delete tool**:
- batch `get_content` across 11 content types, where one bad ID doesn't fail the rest
- `method: create|update` writes that change only the named fields
- `archived` instead of delete
- dashboard edits as a list of operations applied in one transaction, with `validate_only` to preview
- queries stay on the server behind a `query_handle`, and paging uses `next_cursor`
- errors name their fix, and result data is fenced as untrusted
- about 5,000 words of guidance in skills served through a `learn` tool, with a `glossary()` tool
- the tool list is **not** filtered by permission: a call without permission returns a 403 `insufficient_scope` challenge (filtering made models assume they had access to everything listed)
- **Why it matters to Ali:** this is nearly a spec for the IE dashboard's agent surface, and for any Populi/QuickBooks MCP you package. It is also the best public evidence that "governance, not guardrails" works at the tool layer: archive-not-delete, transactional ops, previews and permission challenges.
- Links: [Metabase blog](https://www.metabase.com/blog/mcp-tool-design-lessons) · [HN](https://news.ycombinator.com/item?id=50748452)

### 3. Salt Labs: one-click account takeovers through MCP OAuth (Dec 3)
Three major services (a cloud collaboration platform, a social network and a payments platform, names withheld) had MCP servers that allowed account takeover from one crafted link. Open Dynamic Client Registration let an attacker register a redirect URI they control. Each case then needed a second weakness:
- a redirect check that only looked for a trusted name somewhere inside the URL
- a consent step that could be submitted cross-site (CSRF)
- consent reused across clients, so the victim was never prompted for the attacker's client

Fixes: pre-register clients or treat self-registered ones as untrusted, match redirect URIs exactly with a real URL parser, show consent per client, protect consent with CSRF tokens and SameSite cookies, use short-lived tokens and PKCE. Salt notes that Client ID Metadata Documents don't fix these issues on their own.
- **Why it matters to Ali:** you run a lot of OAuth-connected MCP connectors (Dropbox, Gmail, QuickBooks, Composio and others), and you plan to ship your own. Use this as the security checklist for any MCP server Meridia packages, and as an audit list for the connectors Turner data passes through.
- Links: [Salt Security](https://salt.security/blog/registered-is-not-trusted-one-click-account-takeovers-through-mcp-oauth) · [HN](https://news.ycombinator.com/item?id=50742411)

### 4. Claude Code 2.1.334 → 2.1.336 (Dec 1–4)
Items that touch your stack:
- `claude mcp add --web` adds a remote MCP server as a **claude.ai connector** from the terminal (paid plans).
- `/claude-api harness-audit` finds agent-harness code written for older models (loop limits, sub-agents, injected reminders) and proposes fixes as a diff.
- A new `Interrupt` hook event.
- Cloud sessions now load plugins and mods from a repo's `.claude/skills`.
- `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` for cloud and SDK sessions.
- **Fix:** new cloud scheduled tasks made with `/schedule` no longer move an hour at daylight-saving changes.
- **Fix:** a background session no longer repeats work after a restart.
- **Change:** Enterprise Admin Console orgs stop local MCP servers when "Allow local MCP servers" is off.
- Auto-compact now defaults to about 400K on 1M-context models.
- **Why it matters to Ali:** `--web` cuts out the claude.ai settings detour when you stand up a connector, which is the NAS/Docker MCP path. `harness-audit` is a free review pass for older agent code in the asam repo. The DST fix matters because your scheduled fleet is your hub's heartbeat.
- Links: [CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) · [X via SerpAPI: ClaudeCodeLog 2.1.335](https://x.com/ClaudeCodeLog/status/2128285600864252241)

### 5. Vendor-concentration warning: "Anthropic suspended us in the busiest week of the year" (Dec 1)
A company building an e-commerce support agent says Claude Opus 5.5 access through its inference provider was suspended without notice. Its own automated test suite (scripted conversations graded by a model) was flagged as looking like distillation. It got no reply and no appeal path, and failed over to a GPT model. In the same window, [GoModel](https://gomodel.enterpilot.io/) launched as an open-source AI gateway and LiteLLM alternative (Show HN, 66 points).
- **Why it matters to Ali:** your scheduled fleet and grading/eval-style runs (such as score-and-compare jobs) look like the kind of traffic that got flagged. For anything you sell to institutions, a gateway with a second model family is the governance answer.
- Links: [weli.dev post](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) · [HN, 509 points / 373 comments](https://news.ycombinator.com/item?id=50716345) · [GoModel Show HN](https://news.ycombinator.com/item?id=50715415)

## Worth a session this week
**Run the Metabase MCP lessons (pick 2) as a design review of the IE dashboard's agent surface.** In about an hour, map its planned read/write tools onto Metabase's patterns: tool count, archive-not-delete, `query_handle`, permission challenges, fenced results, a `learn`/glossary skill tool. Fold Salt's OAuth checklist (pick 3) in as the auth section. The output is a one-page "MCP surface spec" that every packaged product can reuse. That fits the institutional-software-as-SaaS goal and stands on proven patterns, not theory.

## Also noted (not ranked)
- **Anthropic, OpenAI, Microsoft, Google, Apple joint statement on moving to post-quantum crypto** (Dec 3). This follows Anthropic's lattice papers. [anthropic.com](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) · [Guardian](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption) · WireGuard v2 / PQ thread ([HN, 989 points](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html))
- **Anthropic research: finding logic bugs without general-purpose bug oracles** (Dec 2): [anthropic.com](https://www.anthropic.com/research/finding-logic-bugs). anthropics/formal-math [invariant-subspace counterexample](https://github.com/anthropics/formal-math/blob/main/isp-hilbert-spaces/paper.pdf).
- **Dwarkesh: "Anthropic and OpenAI should release their secret internal models"** ([HN, 869 points](https://www.dwarkesh.com/p/no-internal-external-gap)). Discussion signal only.
- **X via SerpAPI:** an Anthropic staffer urges MCP server developers to [set up Claude as a trusted issuer](https://x.com/katelyn_lesse/status/2127842969705381986) so enterprises auto-connect, which is relevant to how a Meridia MCP gets distributed. Separately, a study found [57% of agent fixes that passed tests weren't merge-ready](https://x.com/FeiziSoheil/status/2127810205597516171) (6 agents, 20 repos, 900 runs).
- **AWS Greenlight**: automated reasoning to verify agent safety policies ([aboutamazon.com](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents)). The page was rate-limited and not read; details unverified.
- **Zocks MCP server on Salesforce AgentExchange** ([FF News](https://ffnews.com/news/xocks-c3b63114)). A vertical vendor shipping MCP into a marketplace, a template for the go-to-market path.
- **GitHub, adjacent:** [svetlovtech/capsa](https://github.com/svetlovtech/capsa) (encrypted agent memory as OKF markdown bundles in Postgres + pgvector, 45★, new, fits the NAS/Postgres stack); [kasonye/browser-pilot](https://github.com/kasonye/browser-pilot) (CDP browser QA MCP, 160★ / 0 forks, so treat the stars with caution).
- **Skepticism flags (not picked):** [wrong-nebula/forma](https://github.com/wrong-nebula/forma) (Rust headless-Blender MCP) shows 6.5k★ / 531 forks in two days, a velocity that warrants caution and is off-focus anyway. A community-fork cluster (kiri-agent-extended, orca-community, t3code-extended) has identical 210★/155-fork counts, a farming pattern. The "rpocket-*" repo family follows the same pattern.
- **Already seen, resurfacing:** Personal Finance in Claude (published Nov 5; indexed 2026-11-06), [HN 176 points](https://news.ycombinator.com/item?id=50754549) Dec 4.

_Ask: pick which items to discuss or adopt. The recommendation is #2 + #3 as a single design-review session._
