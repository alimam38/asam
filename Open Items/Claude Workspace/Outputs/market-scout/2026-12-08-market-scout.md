# Market scout — 2026-12-08 (Tue)

_Lookback: Sat 2026-12-05 → Mon 2026-12-07 (since the 2026-12-04 Fri digest). Sources: GitHub topic search (Composio), Claude Code CHANGELOG, HN Algolia, Anthropic news, Google News + Google via SerpAPI (5 of 6 calls used), X via SerpAPI. Readwise was not checked this run (the connector isn't available in this cloud session). Already-seen items were dropped._

## Top picks (ranked)

### 1. Claude Code 2.1.337–2.1.339: auto mode's built-in safety check is being retired, headless runs now fail loudly, and scheduled-task fixes
**What:** Three releases over the weekend ([CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) · [releases](https://github.com/anthropics/claude-code/releases) · [r/ClaudeCode summary](https://www.reddit.com/r/ClaudeCode/comments/1yfmzh2/claude_code_21339_fixes_worktree_and/)). The parts that matter:
- **2.1.339** warns that auto mode's **built-in (client-side) safety check is ending**. This applies to sessions that connect to Anthropic directly or through a gateway and don't get the server-side check that replaces it. It also warns that **hooks that edit tool input** will behave differently once the check ends.
- **2.1.337** changes `claude -p` and SDK runs so they **end with `is_error: true` and exit 1 when auto mode could not check an action**. You can opt out with `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`. Auto mode now asks for approval in more cases instead of refusing.
- **2.1.339 fixes:** recurring scheduled tasks **skipped a run after a resume or restart**, or fired extra times on `*/11` and `*/55` schedules. Worktrees were deleted while a workflow was running in them. The first message after a pause was sometimes sent, and billed, twice.
- Also: Haiku 5.5 is now in `/model` on Bedrock/Vertex/Foundry. `/plugin install <git address>` installs straight from a repo. Skills get "Run in background". Hooks now receive a `built_in` flag for the desktop app's own MCP servers.

**Why it matters to Ali:** Your whole Cowork task fleet runs headless and unattended, including this scout. A run that used to carry on quietly can now finish as an **error (exit 1)** when auto mode couldn't check an action. Under the "governance not guardrails" principle that's the right default, but it changes what a "failed run" means in the fleet ledger. The skipped-run fix may also explain any runs that went missing after resumes. If you rely on a hook that rewrites tool input, it needs a second look before the client-side check goes away.

### 2. Claude Code drafts bug reports to Anthropic on your tokens, and it's on by default
**What:** A weekend HN thread ([591 pts](https://news.ycombinator.com/item?id=50788769)) and follow-up coverage ([Notebookcheck](https://www.notebookcheck.net/Claude-Code-is-spending-your-tokens-writing-bug-reports-about-itself-and-it-s-on-by-default.1470412.0.html) · [dev.to: what the drafts send and how to turn them off](https://dev.to/axrisi/claude-code-tokens-what-feedback-drafts-send-and-how-to-turn-them-off-1lm8)). When something goes wrong in a session, Claude Code offers a Claude-written feedback draft. The draft is generated on the user's token budget. The CHANGELOG confirms the feature exists: 2.1.335 says "Claude-drafted feedback [is] offered less often for mistakes that cost you nothing". One note.com test counted 0 occurrences in its sample, so how often it happens is disputed.

**Why it matters to Ali:** This is a data-governance question as well as a cost question. A feedback draft may carry session context. For anything touching Turner student accounts, Talbot Hall residents or client books, you'd want this off, or at least documented, in your institutional AI-use posture. It's also a clean, concrete example for the Gammon and systems-consulting conversations about vendor defaults to review before go-live. **Not verified here:** the exact setting name. Read the dev.to piece before you change anything.

### 3. OpenAI `mcpfs`: MCP servers mounted as a read-only filesystem
**What:** [openai/mcpfs](https://github.com/openai/mcpfs) ([HN, 139 pts](https://news.ycombinator.com/item?id=50773105)) is a Rust tool with three binaries. It mounts one or more MCP servers through FUSE, or through virtio-fs for a VM guest. Resources and **skill files show up as ordinary files**, and each tool becomes a **shell command** with `--help`. It supports Streamable HTTP and stdio servers and bearer tokens. The README says plainly that it's a **developer demo, not production-ready**, and should only be used with servers you trust.

**Why it matters to Ali:** It's a cross-vendor sign that "MCP as files plus CLI" is becoming a standard pattern, a week after Skills-over-MCP shipped. Two concrete fits for your stack:
- On the **Synology NAS / Docker** build, a FUSE mount would let shell scripts and cron jobs (sosmon-style) call MCP tools without an agent in the loop.
- It points to a packaging idea for the AIA corpus: expose it as an MCP server that also mounts as a folder.

It's not something to adopt yet. It's a pattern to watch.

### 4. Anthropic + MIT randomized trial: Claude Code for 400 social scientists, with a mixed result
**What:** A six-month RCT published Dec 7 ([Anthropic research](https://www.anthropic.com/research/social-science-rct)). Coverage splits on the headline: one outlet says "[14% more projects](https://explainx.ai/blog/anthropic-claude-code-social-science-rct-400-researchers-14-percent-more-projects-december-2026)", another says "[free Claude Code didn't lift output](https://mlq.ai/news/anthropic-trial-free-claude-code-didnt-lift-social-scientists-output/)". The study is the source to read, not the headlines.

**Why it matters to Ali:** It's rare controlled evidence about AI adoption among academic, non-engineer users, which is close to seminary faculty and staff. It's useful for the accreditation and IE dashboard narrative, and for the consulting pitch, because it lets you make adoption claims that hold up under audit instead of vendor ROI numbers. Read the primary study before you cite anything from it.

### 5. "LLM UI smells and how to avoid them"
**What:** A practitioner checklist of UI anti-patterns in LLM products ([gist](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) · [HN, 1,117 pts / 350 comments](https://news.ycombinator.com/item?id=50783703)). It was the weekend's most-discussed AI design piece.

**Why it matters to Ali:** It applies directly to the IE dashboard and cohort financial summary front ends, and to anything you package as retail or SaaS. It's a cheap review pass before anything goes in front of the President or the Controller.

## Also noted (not ranked)
- **AWS + Anthropic on-prem Claude is now confirmed.** Multiple outlets report Claude running in customers' own data centres ([TechAfrica News](https://techafricanews.com/2026/12/07/aws-anthropic-claude-ai-models-on-premises-data-centres/) · [Chosun Biz](https://biz.chosun.com/en/en-it/2026/12/07/AKBEF5G5TRD53D2PRTIT4VAGMY/?outputType=amp)). The Dec 4 digest had this as unverified.
- **Mistral Vibe**, a coding agent for large codebases ([mistral.ai](https://mistral.ai/products/vibe/) · [HN 487](https://news.ycombinator.com/item?id=50774578)). Competitor signal only.
- **Reco** added an Anthropic-verified connector for Claude agent security ([The Paypers](https://thepaypers.com/fraud-and-fincrime/news/reco-extends-claude-security-with-anthropic-verified-connector)).
- **Claude security commentary:** IEEE Spectrum, "Claude still falls for old jailbreak exploits" ([article](https://spectrum.ieee.org/anthropic-ipo-security) · [HN 409](https://news.ycombinator.com/item?id=50764475)). Anthropic also published "Measuring model capabilities for pacing the frontier" ([research](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)), a follow-up to the Dec 1 pause.
- **X via SerpAPI:** Claude Code still doesn't support MCP Events as of 2.1.337 ([dani_avila7](https://x.com/dani_avila7/status/2129769704906793077)). Separately, a skill's short description decides whether Claude reads the rest of an MCP server's instructions ([waldekm](https://x.com/waldekm/status/2128532234177036367)). That second point matters for how you write skill descriptions.
- **GitHub, small but on-focus:** [NVlabs/nanolize](https://github.com/NVlabs/nanolize) (NVIDIA Labs; shrinks a repo while keeping selected behaviors; 317★ in 4 days). [jeremiahvuong/rem](https://github.com/jeremiahvuong/rem) (cross-agent memory on SQLite WAL + FTS5; very early). [Artem-Kornilov-pro/firebreak](https://github.com/Artem-Kornilov-pro/firebreak) (prompt-injection firewall for tool outputs, including MCP; very early).
- **Farming / skip:** [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) (683★ in about a day from a random-name account; same Blender-MCP pattern as the Nov 20 farm). The star-audit tools gh-star-audit and gh-trending-calc look suspicious themselves. RimEgretPeace/google-gemini-ultra is brand-squatting. Not picked.

## Worth a session this week
**Check the scheduled-task fleet against Claude Code 2.1.337–339.** Three questions:
1. Which tasks run `-p`/SDK-style and could now end as `is_error` / exit 1 when auto mode can't check an action?
2. Do any hooks rewrite tool input, which would be affected when the client-side check retires?
3. Should Claude-drafted feedback be turned off for sessions that touch Turner, client or student data?

Write the answers into MASTER.md's task-fleet section as a standing "platform change review" step. That makes it a repeatable workflow you can reuse in the Gammon governance kit.

---
_Ask: pick the items you want to discuss or adopt (for example "1 + 3")._
