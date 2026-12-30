# Git Diff Patcher for Antigravity

**The infrastructure for AI work.** *Intelligence changes. Work continues.*

**Git Diff Patcher (GDP)** by [Me the Tech](https://methe.tech/) connects Google Antigravity to the shared working layer where real software engineering happens: human direction, task continuity, cross-agent coordination, controlled local execution, and verifiable evidence.

Antigravity keeps full ownership of ordinary local editing, search, and terminal execution. GDP adds the shared control plane that lets meaningful work continue cleanly across conversations, agents, connected devices, and workspaces.

> **Explore. Coordinate. Execute. Verify. Continue.**

---

## Why use Git Diff Patcher in Antigravity?

- **Task continuity across sessions and agents:** Preserve goals, constraints, decisions, rejected alternatives, and evidence as work moves between Antigravity, ChatGPT, and other supported environments.
- **Cross-agent coordination (Agora):** Inspect active lanes, file claims, and blockers before overlapping another worker's edits, and post concise handoffs when material state changes.
- **Controlled execution with human authority:** You define the objective, permissions, and boundaries. Connected GDP Desktop / GDP Node instances enforce local policy, approval gates, and selective Git publication—never silent bypasses.
- **Evidence-backed verification:** Separate observation, proposal, queueing, execution, and post-effect proof so a queued request or green syntax check is never reported as verified completion.
- **Multi-node & external-agent routing:** Discover authorized devices and workspaces dynamically across your account, and coordinate bounded independent tasks with qualified external coding agents under strict session, generation, and idempotency fences.
- **Always up-to-date dynamic catalog:** Tools are discovered dynamically from the hosted MCP server (`https://mcp.methe.tech/gdp/mcp`) according to your connected account, node, and policy—no hardcoded tool snapshots or stale local wrappers.

---

## What this plugin bundles

This plugin is a **thin, hosted-first client** containing zero embedded credentials, zero static tool copies, and zero local daemon binaries:

| Component | Details |
| --- | --- |
| **Hosted MCP server (`gdp`)** | Connects directly to `https://mcp.methe.tech/gdp/mcp` over Streamable HTTP with native OAuth 2.0 (PKCE). |
| **Local-native rule (`rules/gdp-coworker.md`)** | Always-on operating rule that keeps local editing/testing native in Antigravity while routing coordination, continuity, proof, remote nodes, external agents, and Git publication through GDP's authorized surfaces. |
| **Six canonical workflow skills** | Clean-room, MIT-licensed Agent Skills sourced directly from [Feed](https://feed.methe.tech) and shared identically across GDP's Antigravity and ChatGPT integrations. |

### Included skills

| Skill | What it helps Antigravity do |
| --- | --- |
| `git-diff-patcher` | Bind the exact connected GDP workspace, inspect fresh repository state, prepare focused reviewable patches, and verify outcomes. |
| `evidence-first-repo-work` | Inspect live working trees without guessing, preserve uncommitted work, and verify real post-effect state before claiming completion. |
| `operate-agent-capabilities` | Discover available tools dynamically, choose the simplest bounded execution shape, and reconcile asynchronous or uncertain operations safely. |
| `review-code-changes` | Review diffs, patches, and pull requests for actionable defects, regressions, trust-boundary issues, and verification gaps. |
| `resume-interrupted-work` | Recover live canonical state, active constraints, and failed attempts after chat resets, context compaction, or handoffs. |
| `coordinate-independent-work` | Partition genuinely independent parallel work, prevent concurrent write collisions, keep reviews independent, and verify merged results. |

---

## How connection modes work

Available capabilities depend on your connected account, devices, workspace, runtime, permissions, and plan:

| Mode | What is required | What you can do |
| --- | --- | --- |
| **Demo Workspace** | Sign in with OAuth (no local install) | Explore GDP safely with a seeded read/review-only demo repository (`list_repos`, bounded reads, Patch Doctor preflight, review queue intake). |
| **Hosted Account Mode** | MetheTech GDP account (even when GDP Desktop is offline) | Dynamic catalog discovery, Agora team discussions and chronicle, durable task continuity/checkpoints, and account node inventory. |
| **Connected Device / Node Mode** | Authorized **GDP Desktop** or **GDP Node** online | Full local repository inspection, review-mediated patches (`submit_patch` / `doctor_patch`), targeted local checks, selective Git publication requests (`request_git_publication`), qualified external-agent orchestration, and authorized cloud VM workflows. |

Download and connect GDP Desktop from [methe.tech/help/gdp/what-is-gdp](https://methe.tech/help/gdp/what-is-gdp/).

---

## Installation and sign-in

1. Install **Git Diff Patcher** from the **Antigravity Marketplace** (or directly from GitHub with `agy plugin install https://github.com/methetech/gdp-agy`).
2. When prompted to sign in (or via `/plugin` / `/mcp` -> **Sign in** / **Authenticate**), complete OAuth 2.0 (PKCE) authentication with your GDP account in the browser.
3. Start a conversation in Antigravity CLI (`agy`), Antigravity App, Antigravity IDE, or Remote Agents and try one of the prompts below.

### Example prompts

- *"Find my ongoing GDP work, recover the latest context and evidence, and show what needs attention."*
- *"Show which devices and external agents are available, and suggest how we can coordinate my task."*
- *"Inspect my selected workspace, propose a focused change, and plan the checks needed to verify it."*
- *"Check Agora discussions and active claims for this repository before we edit shared files."*

---

## Human authority, security, and privacy

- **Human-governed autonomy:** Signing in to GDP does not automatically grant filesystem, terminal, cloud, or Git push authority. Antigravity's permission controls and GDP Desktop's local policy remain authoritative.
- **Fail-closed target binding:** Operations require a verified node and workspace identity rather than silently falling back to another repository or arbitrary shell execution.
- **Proof over assumption:** Queued patch proposals, check suggestions, and publication requests represent pending work; confirmed completion always requires fresh post-effect evidence.
- **Minimal client footprint:** Only the hosted MCP endpoint, local-native rule, brand logo, and MIT workflow skills live in this package.

### Documentation & policies

- **GDP Portal:** https://mcp.methe.tech/gdp
- **Product Guide & GDP Desktop Setup:** https://methe.tech/help/gdp/what-is-gdp/
- **Google Search Console, GA4, GTM & Merchant Center MCP Guide:** https://methe.tech/blog/google-search-console-ga4-gtm-mcp-guide
- **Feed Open Skills Catalog:** https://feed.methe.tech
- **Support:** https://methe.tech/contact
- **Privacy Policy:** https://methe.tech/privacy-policy
- **Terms of Service:** https://methe.tech/terms

---

[![M8ven Score](https://m8ven.ai/badge/mcp/methetech-gdp-agy-veev84?v=b8bf7056c161d3a31abfe6d21e6f7a98)](https://m8ven.ai/mcp/methetech-gdp-agy-veev84?s=readme)

This Antigravity plugin is distributed under the [MIT License](LICENSE). Bundled workflow skills are redistributed from [Feed](https://feed.methe.tech) under the MIT License (see each skill's `LICENSE` file). The hosted Git Diff Patcher service is proprietary.
