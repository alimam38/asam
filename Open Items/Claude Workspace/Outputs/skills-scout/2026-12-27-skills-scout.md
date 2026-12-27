# Skills Scout — 2026-12-27 (Sun)

_Scope: last 24–48h. Search: built-in web search + SerpAPI (3 calls: GitHub skills/MCP last 24h, Google News "Anthropic Claude" last 24h, GitHub MCP × education/lending/Populi/FERPA/audit last week). Deduped against seen-index.md and skipped-log.md._
_Quiet holiday weekend: nothing new from Anthropic since the Dec 22 changelog entry; Claude Code still at 2.1.358 (already logged Dec 24)._

**Your call (the ask):** pick any to adopt or trial. Ranked suggestions: (1) **DashClaw**: look at it if you want a phone approval inbox for unattended runs and the Aegis approval pattern; (2) **Gravitino MCP Gateway**: a reference design for Aegis. It's beta, so read it, don't install it; (3) **Playable pages**: just keep an eye on it. Nothing to install yet.

---

## Official / Tier 1
- Nothing new since Dec 22. claude.com/changelog's newest entry is Dec 22. The Claude Code CHANGELOG is at 2.1.358, which is already in the seen index. The news results from the last 24h only repeat items already logged: the 5.6 launch, constitution v2, crypto-notes and Conjectures.

## Claude apps / live artifacts / Claude Design (Recess + Plumbline UI lanes)
- **"Playable pages" for Claude: in development, not released** ([TestingCatalog, Dec 26](https://www.testingcatalog.com/anthropic-is-developing-playable-pages-for-claude/))
  - **What it is:** an interactive page that moves through steps. Claude makes it in the chat and it opens in a side pane (full screen on mobile). It keeps track of which step you're on, runs in a sandbox and stays pinned after a reload. It can also talk to the chat both ways: it can ask questions, and replies come back into the thread marked as from the page. The example given is a 4-step Kepler's-laws explorer.
  - **Why it matters:** for **Recess**, this is close to teacher-facing guided practice and to sending students through prerequisites step by step. For **live artifacts / Claude Design**, it's a new way to show interactive explainers. Hold off on building anything like it until it ships.
  - **Trust:** Tier 4. It's a leak or teardown report with no Anthropic announcement and no date.

## Governance / approvals / audit (Aegis lane)
- **apache/gravitino-mcp-gateway** ([GitHub](https://github.com/apache/gravitino-mcp-gateway))
  - **What it is:** a sign-in gateway in front of MCP servers. People sign in through Okta, Keycloak or Entra. The gateway keeps each server's credentials (encrypted), and a user gets access to a server only after an admin approves the request. Calls let through, calls refused and admin changes all go to an audit log. It also offers Prometheus metrics, per-server tool filters, a REST admin API and a CLI. The backend is FastAPI.
  - **Why it matters:** the request → approve → audit flow and the FastAPI backend line up with Aegis's governance-alert approvals and FastAPI design. It's a good design to read for a governed MCP layer over the NAS Postgres and integra-core data.
  - **Trust:** Tier 3. It sits in the Apache Gravitino project org, is labelled beta, has about 2★, and was active in the last week.
- **ucsandman/DashClaw** [backfilled] ([GitHub](https://github.com/ucsandman/DashClaw))
  - **What it is:** a governance layer for agents running with nobody watching. It uses PreToolUse hooks to hold risky tool calls in Claude Code, and it fails closed (if the check breaks, the call is blocked). Held calls go to an approval inbox you can answer from the web, the CLI, a phone app, Telegram or Discord. It also runs policy checks and keeps a decision ledger with signed Ed25519 receipts. It has an MCP server and self-hosts with `npx dashclaw up`.
  - **Why it matters:** Aegis approvals and audit trail, plus a practical way to approve your own scheduled and cloud runs from your phone.
  - **Trust:** Tier 4. MIT licence, about 320★, updated Dec 23. It calls itself young (first commit Feb 2026), and it only enforces at the hook points it supports.

## NAS / Docker / Postgres ops (Meridia lane)
- **cyanheads/end-of-support-mcp-server** ([GitHub](https://github.com/cyanheads/end-of-support-mcp-server))
  - **What it is:** an MCP server that checks end-of-life and end-of-support dates for a single device or a whole inventory, a container stack or an SBOM (a software bill of materials). It runs over stdio or Streamable HTTP.
  - **Why it matters:** a low-effort check of whether the Synology/Docker/PostgreSQL images on the NAS stack are still supported.
  - **Trust:** Tier 4. It's by a prolific MCP author (same author as nsf-awards-mcp-server, seen Dec 23) and was updated about Dec 23.

## Lanes searched, nothing new
- **K-12 / Recess:** only items already seen (Magma Teachers, k12-lesson-toolkit, McGraw Hill, infinitecampus-mcp). A student-side Google Classroom MCP went to the skipped log.
- **Fintech / lending (Meridia / Hypomone):** only items already seen (Plaid Dashboard MCP, fintegrationfs roundups, Nymbus).
- **Populi / SIS:** kisasa/populi-mcp is already seen (Dec 08). Nothing new.
- **Grants / KSW:** only items already seen (Granted, Kindora, Instrumentl, Candid, Claude for Nonprofits). institutionos-mcp couldn't be checked and is logged for a recheck.
- **Claude Code skills/plugins churn:** nothing new worth surfacing. Details are in the skipped log.
