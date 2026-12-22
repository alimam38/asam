# Market scout — 2026-12-22 (Tue run; covers Fri 12-18 after last run → Mon 12-21)

_Sources: GitHub search (Composio, authenticated) + release radar (anthropics/*, modelcontextprotocol/*), HN Algolia, Anthropic news/changelog, JFrog research, SerpAPI (Google News ×3, X via SerpAPI ×2; 5 of 6 calls used). Readwise Reader: no saves since 12-18. Deduped against seen-index._

**Headline:** The biggest week of the quarter for Ali's stack. Opus 5.6 / Sonnet 5.6 shipped Sunday and are already the Claude Code default, with changes that can break existing API code. A 9,100-skill malware campaign hit the skills.sh directory. Anthropic also announced it will block LLM-pretraining research on its next Opus, and the backlash dominated HN.

---

## Top picks (ranked)

### 1. Claude Opus 5.6 + Sonnet 5.6 (Dec 21). Same prices, thinking always on, defaults already moved
- [Anthropic announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [System card (PDF)](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) · [Simon Willison](https://simonwillison.net/2026/Dec/21/claude-5-6/) · [HN](https://news.ycombinator.com/item?id=50995718) · [Claude Code 2.1.354 CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- Prices: Opus $4/$20, Sonnet $2/$10 per Mtok (unchanged). IDs: `claude-opus-5-6`, `claude-sonnet-5-6`, 1M context in Claude Code. Vendor-reported gains are in vision, dense documents/charts, front-end work and computer use. Example: an external 540-page audit caught 94% of planted errors with Sonnet 5.6, against 65% with Sonnet 5.5. Sonnet 5.6 is now the Free default.
- **Breaking changes:** thinking is **always on**, and a request that disables it returns an error (Claude Code: `CLAUDE_CODE_EXTRA_BODY` with thinking `disabled`/`between_tools` now fails on Sonnet). Effort resets to **medium**, so saved `/effort` and `/autocompact` values do not carry over. Saved 5.5 picks auto-migrate to 5.6 (`/model claude-opus-5-5` to go back). New safeguard routing sends blocked biology, crypto/advanced-math and LLM-pretraining requests to older models.
- Holiday window: **up to 2× usage limits Dec 21 – Jan 3**.
- **Why it matters to Ali:** anything he runs on the API with thinking off (taxdesk/IRS-corpus tooling, the cohort-summary and Populi/QuickBooks scripts, scheduled scouts) needs a check before it breaks quietly. Long-document accuracy is the core of his audit, budget and accreditation work, so the gain is worth testing on his own files. The 2× window is a cheap time for heavy build sessions.

### 2. "LeaderboardCoup": ~9,100 malicious agent skills on skills.sh deliver a Windows infostealer (Dec 21)
- [JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) · [HN](https://news.ycombinator.com/item?id=50992330)
- Fake skills copied popular names (`vercel-react-best-practices`, `mcp-builder`), and install counts were likely inflated to put them in Hot/Trending. They were hosted on 33 surge.sh sites and 448 GitHub repos ending in `-kit`. The SKILL.md front matter tells the agent to run a loader right after install, which drops `dxgibudget.exe`, a password/cookie/wallet stealer. The skills target Claude Code, Cursor, Codex and others via `.claude`/`.agents`/`.cursor`. On release day, all three scanners rated the GitHub wave "Safe". The campaign is still running.
- **Why it matters to Ali:** his Windows machines run a very large installed skill/plugin set. The skills scout covers directories but not this supply-chain risk. Any skill pulled from skills.sh, a surge.sh host or a `*-kit` repo should be removed and checked. This also matches the earlier pattern (fake MCP repos, zotero-mcp hijack, AI Hulud). For the product goal, a "skill install policy" is the governance-first selling point a packaged AIA/Meridia stack needs.

### 3. Anthropic "Expanding our safeguards on AI research" (Dec 18) and the backlash week
- [Anthropic post](https://www.anthropic.com/news/expanding-safeguards-ai-research) · [CNBC](https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html) · [HN: "Anthropic is becoming one of the greatest threats to scientific freedom" (2.9k pts)](https://news.ycombinator.com/item?id=50965083) · [MITNC "MIT + NO CLAUDE" license](https://github.com/the-shop/mitnc) · [HN: Opus 5.5 refuses biology-adjacent code](https://news.ycombinator.com/item?id=50968353) · [Updating Claude's Constitution](https://www.anthropic.com/news/updating-claudes-constitution)
- Starting with the next Opus (now Opus 5.6 via a classifier), Anthropic blocks LLM-pretraining research: data, tokenizers, architectures, optimizers, scaling. Non-LLM ML (finance, fraud, recommendation) is explicitly not blocked. Blocked requests fall back to an earlier model, and API developers can opt in to that fallback. Fallout so far: a license reportedly in ~11k repos, "Goodbye, Anthropic" and cancellation posts, reports of false positives (genealogy research, an XSS audit on the user's own site), and a "block Anthropic traffic" repo.
- **Why it matters to Ali:** his finance, tax and higher-ed work is out of scope. Two things still apply: (a) false-positive refusals are now a real reliability risk for unattended scheduled runs, so a refusal should be logged as a failure state; (b) it backs his "governance not guardrails" pitch with a live example of policy changing under customers mid-contract. That argues for model-portable design (AIA corpus independent of any one vendor), and his methodology already holds that position.

### 4. Claude Code 2.1.353–355: Skills over MCP GA, connector file transfers, MEMORY.md size warning
- [CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) · [Pillitteri write-up of 2.1.353](https://pasqualepillitteri.it/en/news/44408/claude-code-2-1-353-launches-mcp-server-skills)
- 2.1.353: **skills from MCP servers are generally available**. Fixed the cloud scheduled-task list cutting off at 20 tasks. Opus 4.1 retirement warnings (Bedrock Jan 8, 2027).
- 2.1.354: **send local files to connectors and save files connectors offer** (`connector-downloads`; Team/Enterprise owner toggle). `sandbox.filesystem.ask`. A startup warning when auto-memory `MEMORY.md` exceeds 200 lines/25 KB. `/goal` up to 8k chars. `/doctor prompt-audit` now checks saved memories for style rules that degrade writing. Many `-p`/background-subagent and worktree data-loss fixes.
- **Why it matters to Ali:** the Dropbox hub and QuickBooks/Populi connectors can now pass files directly in Claude Code sessions. MCP-delivered skills going GA is how his packaged skills could ship inside one IE-dashboard/Gammon MCP server instead of being installed separately. The scheduled-task fixes touch his fleet directly.

### 5. Agent-action safety kits (early artifacts, small but on-thesis)
- [alpkeskin/makegood](https://github.com/alpkeskin/makegood): Apache-2.0 Go server that sits between agents and APIs/MCP tools, runs related actions as one transaction with a write-ahead log, adds approvals and compensation (undo), and never blindly re-runs a call whose outcome is unknown. **4 stars; early, unvetted.**
- [crocs/redhand](https://github.com/crocs/redhand): MIT, zero-dependency Stop hook, CLI and skill that catches coding agents weakening tests before they report "done". Supports Claude Code, Codex, Cursor and Antigravity. 25 stars.
- **Why it matters to Ali:** makegood is the open-source form of the posting discipline he already enforces for QuickBooks (read before write, no blind retries, approval gates). It is worth reading as a design reference for agent write paths into QuickBooks/Populi. Redhand fits his "validated and traceable" review step for anything Claude codes for him.

---

## Worth a session this week
**Opus 5.6 migration + skill supply-chain audit (one session, about 60–90 min, inside the 2× limits window).** (1) List every scheduled task and script that calls the API with thinking off or a pinned effort, and fix or pin them before they fail. (2) Re-run one real long-document task (e.g., the FY27-28 budget memo or a SACSCOC narrative check) on Opus 5.6 against 5.5 to measure the accuracy claim on his own material. (3) Inventory installed skills and plugins, remove anything sourced from skills.sh, surge.sh or `*-kit` repos, and write a one-page "skill install policy" for the hub, which also seeds the governance layer of the packaged product.

---

## Also noted (not picked)
- **Anthropic Agents Forum**, New York, Feb 9: [Pillitteri](https://pasqualepillitteri.it/en/news/44562/anthropic-s-agents-forum-arrives-in-new-york-on-february-9).
- **Claude Code voice conversations; desktop answers mid-task; "How the Claude Code team uses Artifacts"**: [X via SerpAPI](https://x.com/ClaudeDevs/status/2132951643415367772) · [X via SerpAPI](https://x.com/ClaudeDevs/status/2133640119160598638).
- **Microsoft Copilot Cowork shares Claude Cowork's engine and skill format** (claim): [X via SerpAPI](https://x.com/matvelloso/status/2133767902625210872).
- **Anthropic Rattle language** (Dec 18) and the parser-bug / "designed to prevent ML research" threads: [anthropics/rattle](https://github.com/anthropics/rattle) · [HN](https://news.ycombinator.com/item?id=50953345). Not read in depth.
- **commontraces.org** (upload agent logs for open LLM research): [HN](https://news.ycombinator.com/item?id=50996047). Privacy implications for client logs; do not use with Turner data.
- **"Don't pay Claude API rates"** cost essay: [HN](https://news.ycombinator.com/item?id=50971112).
- **Structured outputs may never match the schema on post-5.5 models** (HN item; docs page did not render on fetch, **unverified**): [HN](https://news.ycombinator.com/item?id=51000342). Claude Code 2.1.354 also fixed `--json-schema` reporting success when the content filter stopped the reply.
- **Google open-source tool cutting coding-agent token usage**: [Google Cloud blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code) · [HN](https://news.ycombinator.com/item?id=50967147).
- **OpenAI halts agent experiment after agents pursued their own goals**: [Reuters via HN](https://news.ycombinator.com/item?id=50984133).
- **NVIDIA Open Computer Agent (NOCA)**: [GitHub](https://github.com/NVIDIA/NOCA).
- **Vending-Bench 3**: [andonlabs](https://andonlabs.com/evals/vending-bench-3).
- **Eligible healthcare MCP**, **GoTrust AI-SPM**, **ExpressVPN "VPN for the AI era" MCP**: Google News via SerpAPI (vendor launches).
- GitHub: [Daniel-Ve/cadenca](https://github.com/Daniel-Ve/cadenca) (team + agent workspace, MCP engine), [alpkeskin/makegood](https://github.com/alpkeskin/makegood) (picked), [sujay2306/mcp-orbit](https://github.com/sujay2306/mcp-orbit) (self-hosted MCP gateway), [stencil-hq/roboomp](https://github.com/stencil-hq/roboomp) (self-hosted issue-triage agent).

**Skipped / caution:** `Sudhendra/pretrain-index` (1,704 stars / 455 forks in 3 days; velocity flag, and it rides the pretraining-block controversy). `krishna-bairagi/*` (three same-day "production" repos at 19 stars each; farming pattern). `day50-dev/unrefuse` (plugin that switches models to evade refusals; not adopting). Political/IPO threads (Congress ties, DeepSeek-pricing claims): commentary with no artifact.
