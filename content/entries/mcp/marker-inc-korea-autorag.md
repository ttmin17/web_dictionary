---
slug: marker-inc-korea-autorag
name: AutoRAG
tagline: Your Personal Librarian Agent. Ask anything on your computer, organize
  files, remember important info and files.
summary: "Your personal librarian agent: an open-source (Apache-2.0) local-first
  agentic RAG harness that finds, reads, verifies, and cites anything on your
  computer."
categories:
  - databases-memory
tags:
  - agentic-rag
  - ai-agents
  - document-parser
  - embeddings
status: active
quality_percentile: 79
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: Marker-Inc-Korea/AutoRAG
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 6985
  last_commit: 2026-12-13T15:10:36Z
  stars_delta_7d: 262
  stars_growth_pct: 3.9
  trending_score: 272.21
  rank_current: 16
  rank_delta: 23
  velocity_source: snapshot_delta
  sparkline_4w:
    - 6239
    - 6177
    - 6723
    - 6985
language: en
needs_keys: false
prerequisites:
  - Network access (HTTP MCP server)
readme_source:
  repo: Marker-Inc-Korea/AutoRAG
  path: README.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.962Z
  truncated: false
type: mcp_server
launch:
  transport: http
  remote_url: https://relay.dazziapp.com/mcp
  args: []
  env_vars: []
  confidence: manifest
---

<p align="center">
  <img src="https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/assets/autorag-agent-banner.png" alt="AutoRAG Agent: your personal librarian agent. Dazzi is the desktop app." width="100%" />
</p>

# AutoRAG Agent

**Your personal librarian agent: an open-source (Apache-2.0) local-first agentic RAG harness that finds, reads, verifies, and cites anything on your computer.**

<p align="left">
  <a href="https://www.npmjs.com/package/@autorag/librarian"><img src="https://img.shields.io/npm/v/@autorag/librarian.svg?style=flat-square&color=38bdf8" alt="npm version" /></a>
  <a href="https://www.npmjs.com/package/@autorag/librarian"><img src="https://img.shields.io/npm/dm/@autorag/librarian.svg?style=flat-square&color=818cf8" alt="npm downloads" /></a>
  <a href="https://github.com/Marker-Inc-Korea/AutoRAG/stargazers"><img src="https://img.shields.io/github/stars/Marker-Inc-Korea/AutoRAG?style=flat-square&logo=github&color=f59e0b" alt="GitHub stars" /></a>
  <a href="https://github.com/Marker-Inc-Korea/AutoRAG/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Marker-Inc-Korea/AutoRAG/ci.yml?branch=main&label=CI&style=flat-square" alt="CI Status" /></a>
  <a href="https://autorag-docs.nomadamas.org"><img src="https://img.shields.io/badge/docs-autorag--docs.nomadamas.org-0ea5e9.svg?style=flat-square&logo=readthedocs&logoColor=white" alt="Documentation" /></a>
  <a href="https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-green.svg?style=flat-square" alt="License: Apache-2.0" /></a>
  <img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-0f766e.svg?style=flat-square" alt="Platforms: macOS | Linux | Windows" />
  <img src="https://img.shields.io/badge/node-%3E%3D24.0.0-informational.svg?style=flat-square" alt="Node >= 24" />
  <img src="https://img.shields.io/badge/bun-%3E%3D1.2-black.svg?style=flat-square&logo=bun" alt="Bun >= 1.2" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/stargazers/stargazer-affiliations.png">
    <img src="https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/assets/stargazers/stargazer-affiliations.gif" width="900" alt="Selected companies and universities from self-reported AutoRAG stargazer affiliations on GitHub on December 4, 2026. Stars are personal.">
  </picture>
</p>

## Dazzi: the AutoRAG desktop app

**Dazzi is the official desktop app powered by AutoRAG Agent.** Download it for Mac and Windows at [**dazziapp.com**](https://dazziapp.com) — a real Finder with the open-source AutoRAG engine in this repository behind it.

*Using the open-source engine directly? Jump to [CLI, MCP & TypeScript SDK](#use-the-open-source-engine-cli-mcp-sdk) or [Install it with your agent](#install-it-with-your-agent).*

<p align="center">
  <a href="https://dazziapp.com"><img src="https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/assets/app/hero.webp" alt="Dazzi: a folder on the left, an AI Agent conversation with cited answers on the right" width="100%" /></a>
</p>

- **Fast file search.** Hybrid keyword + meaning search with a reranker finds files by what is inside them, and every answer links the passage it came from.
- **Messengers, mail, and more.** Slack, KakaoTalk, Discord, Telegram, WhatsApp, every inbox you sign in to, GitHub, Obsidian, and your past coding-agent sessions (Claude Code, Codex, and 18 more) are searched alongside your files.
- **Preview anything.** Press Space for Quick Look: Markdown, code, PDF, video, audio, Office, and HWP/HWPX, without opening another app.
- **File-based automations.** Watch a folder, pick a trigger, and let the agent triage or organize new files for you.
- **Duplicate detection.** `final`, `final-v3`, and `(1)` copies collapse into one row tagged Latest, Similar, or Identical.
- **Remote access.** Open your running Dazzi from a phone or another computer over your Wi-Fi or an internet tunnel, paired with a 6-digit code or QR.
- **A real Finder.** Tabs, split panes, light and dark mode, and Korean, English, Japanese, and Simplified Chinese.

> [!IMPORTANT]
> **Looking for the original AutoRAG (RAG AutoML / pipeline optimization tool)?**
> This repository now hosts **AutoRAG 2.0**, a complete reimagining of AutoRAG as a personal librarian agent and agentic RAG harness. The original Python-based AutoRAG — the RAG AutoML tool for automatically finding an optimal RAG pipeline for your data — now lives in the [`legacy/`](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/legacy/) directory of this repository.
>
> **The legacy AutoRAG is NOT abandoned.** It continues to be maintained (bug fixes, dependency updates, and PyPI releases via `pip install AutoRAG`) in maintenance mode. Existing users can keep using it exactly as before — see the [legacy README](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/legacy/README.md) for its documentation, and file issues in this repository as usual. New feature development is focused on AutoRAG Agent (2.0).

---

### What you can do in the app

<table>
<tr>
<td width="50%" valign="top">

### 🔎 Just ask

Ask the way you'd ask a teammate. The librarian reads the files and writes back,
every claim linked to the passage behind it. Drag files, folders, or links into
a question to ask about just those.

</td>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/assets/app/ask.webp" alt="Dazzi AI Agent answering about the Seoul office lease with numbered citations and the Evidence inspector" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/assets/app/versions.webp" alt="A folder in list view with document versions stacked under one row beside the Version History timeline and diff summary" />

</td>
<td width="50%" valign="top">

### 🗂️ Spot the twins

`proposal-final`, `proposal-v3`, `proposal (1)`: stacked into one row, newest
on top, tagged **Latest**, **Similar**, or **Exact**, with a Version History
timeline and predecessor diff summaries in the inspector. Powered by
[dupey](https://github.com/NomaDamas/dupey), the same scan as
`autorag duplicates`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⌨️ Space to see anything

Markdown, code, PDF, video, audio, Office, and HWP/HWPX previewed instantly in
Quick Look. HWP pages are drawn locally by
[rhwp](https://github.com/edwardkim/rhwp); Hancom Office is not required.

</td>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/assets/app/quick-look.webp" alt="Quick Look showing a multi-page PDF with a page rail" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/assets/app/panes.webp" alt="Two folder panes side by side, each with its own tabs" />

</td>
<td width="50%" valign="top">

### 🪟 A real file manager

Tabs and split panes: drag a tab to an edge to split, and every pane keeps its
own tabs, so a folder and a conversation sit side by side. Folders update live
as other apps change them.

</td>
</tr>
</table>

**And more:** hybrid keyword + meaning search with a reranker · scheduled
re-indexing that runs even while the app is closed · an *Ask* entry in the
Finder and Explorer right-click menu · light and dark mode · Korean, English,
Japanese, and Simplified Chinese. [**Download Dazzi →**](https://dazziapp.com/download/)

### Every place, one search

<p align="center">
  <img src="https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/assets/autorag-agent-datasources.png" alt="Supported sources: KakaoTalk, Slack, Discord, Telegram, WhatsApp, Mail, Notion, GitHub, Obsidian, browser history, RSS, Google Drive, iCloud Drive, Dropbox" width="100%" />
</p>

Cloud drives (Google Drive, iCloud Drive, OneDrive, Dropbox, and others) are searched through their synced folders. Plus local documents, GitHub Gists, coding-agent sessions (via [wombat](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/datasources/wombat.md): `cargo install wombat-sessions`, then add a `wombat` datasource), and photos. Data stays in each tool's own store. [Full list and setup](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/datasources/overview.md).

### Private by design

- **Embedded on your machine.** Semantic indexing runs locally via [im-not-llm](https://github.com/NomaDamas/im-not-llm) (`EmbeddingGemma 2`, 768 dimensions), which MinSync provisions and runs; AutoRAG owns no embedding model. File contents are never sent to a remote embedder unless you explicitly configure a remote `minSync.embedder`.
- **Keys stay encrypted.** Sign-in tokens and API keys live in the system's encrypted store, never in a config file.
- **Bring your own model.** Use the [hosted Dazzi Models plan](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/guide/models.md), or connect your own provider key and pay the provider directly.

---

## Use the open-source engine (CLI · MCP · SDK)

Everything behind Dazzi's search and curation is **Apache-2.0** in `@autorag/librarian` — runnable standalone on **macOS, Linux, and Windows** (`>= 8 GB RAM`) with zero desktop app required:

- **Hybrid local retrieval + instant file-name search:** Incremental CDC chunking, SPLADE sparse search, and local `EmbeddingGemma 2` vectors via [MinSync](https://github.com/Marker-Inc-Korea/minsync), paired with cross-platform [lightfind](https://github.com/NomaDamas/lightfind).
- **Two-phase verified answers & evidence ledger:** Streams a fast first answer, then verifies claims in place (`revise_answer`) against retrieved chunks in `EvidenceLedger`.
- **Retrieval memory & Learning-to-Rank (LTR):** Logs candidate pools, channel ranks, and exposure positions (`ranking.db`) to export and serve LightGBM / XGBoost rankers.
- **Model-free Lite & MCP server:** Drive hybrid search, parsed-mirror grep/read, duplicate detection (`dupey`), and offline conversion (`filee-cli`) from Claude Code, Codex, Cursor, Hermes, or your own TypeScript app.

```bash
# Install globally
bun install -g @autorag/librarian   # or: npm install -g @autorag/librarian

# Model-free indexing and retrieval (Lite)
autorag lite init --search-paths "$HOME/Documents" --workspace "$HOME/.autorag/workspace"
autorag refresh --json
autorag lite retrieve "refund approval policy" --top-k 5 --json

# Or launch the interactive TUI / MCP server
autorag tui
autorag-mcp
```

## Install it with your agent

Skip the manual steps: paste a prompt into your coding agent (Claude Code, Codex, Cursor, Pi, ...). The agent reads the matching [skill](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/skills/) and does the setup, asking before it touches anything.

**Set up the AutoRAG librarian** ([`autorag-setup`](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/skills/autorag-setup/SKILL.md)):

```text
Install and configure AutoRAG Agent on this computer by following
https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/skills/autorag-setup/SKILL.md
Ask me which folders to index and how to sign in to a model before you change anything.
When it is set up, run a health check and a test search, and show me the result.
Never move, rename, edit, or delete my documents while setting up.
```

**Give your coding agent model-free search over your files** ([`autorag-lite-setup`](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/skills/autorag-lite-setup/SKILL.md)):

```text
Install and register the AutoRAG Lite MCP server for this agent by following
https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/skills/autorag-lite-setup/SKILL.md
Ask me which folders to index, build the index, then verify with a real search.
Never move, rename, edit, or delete my documents.
```

**Something broken?** ([`autorag-doctor`](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/skills/autorag-doctor/SKILL.md)):

```text
Check AutoRAG by following https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/skills/autorag-doctor/SKILL.md
and finish with the per-datasource status table.
```

Prefer to do it yourself? See [Installation](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/guide/installation.md) and [Agent setup](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/overview.md).

### Finder tags on macOS

Ask AutoRAG Agent to list existing Finder tags, find files or folders by tag,
or add tags to selected paths. For requests such as “Tag documents related to
the office move,” the agent looks for candidates with several searches, reviews
them against your goal, and reports what it tagged and what is still undecided.
It checks existing tags first and asks for confirmation when it proposes a new
name. A new name you explicitly request needs no additional confirmation.

The macOS-only `finder_tags_list` and `finder_tags_search` tools are read-only.
The `finder_tags_assign` tool is blocked in `readonly` mode and across an
entire Discord, Telegram, or WhatsApp bridge session, even from its local
terminal. A defined SDK `piExtensionPaths` setting also blocks assignment,
including when set to an empty array. Other remote paths remain unverified.

Spotlight indexing delays and unindexed paths can hide matches, even when a
search returns zero results. Reported colors (`colorSource: "file-suffix"`)
come from the file's tag suffix and can differ from the color shown in Finder.
The optional `color` argument (0–7) applies only to newly added tags. Existing tags and their suffixes are preserved.
The assignment tool preserves file permissions and flags, and rejects a
symbolic link at the final path component. Concurrent changes by Finder or
another process can overwrite tag updates. In `full` mode, the tool's checks
apply only to calls through the Finder tag tool. Bash can bypass those checks.

## One engine, every surface

The app is one way in. The same librarian runs on **macOS, Linux, and Windows** across every surface. **Minimum system memory is 8 GB RAM** — machines with less than 8 GB of RAM are not officially supported.

| Surface | Use it for | Start here |
|---|---|---|
| **Desktop app (Dazzi)** | Browsing and asking in one window | [**dazziapp.com**](https://dazziapp.com) (official Mac & Windows app) |
| **Terminal UI** | Interactive, steerable search sessions | [`autorag tui`](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/guide/installation.md) |
| **Messenger** | Asking the librarian from a chat app | [Telegram, Discord](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/messengers.md) |
| **CLI** | Scripts, indexing, health checks, LTR export | [CLI Command Reference](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/reference/cli.md) |
| **MCP server** | Feeding retrieval to Claude Code, Codex, Cursor, and Hermes | [AutoRAG Lite MCP Server](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/mcp-server.md) |
| **TypeScript API** | Embedding the librarian or custom `RetrievalMethod`s in your own app | [Programmatic usage](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/reference/typescript-api.md) |
| **Agent skills** | Letting a coding agent install and drive AutoRAG | [For AI Agents](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/overview.md) |

### MCP directory & inspector

[![Marker-Inc-Korea/AutoRAG MCP server](https://glama.ai/mcp/servers/Marker-Inc-Korea/AutoRAG/badges/score.svg)](https://glama.ai/mcp/servers/Marker-Inc-Korea/AutoRAG)

Visit the [AutoRAG MCP server listing on Glama](https://glama.ai/mcp/servers/Marker-Inc-Korea/AutoRAG) to browse the server's tools, check its quality score, and test it online using [MCP Inspector](https://glama.ai/mcp/inspector) before installing.

## More

- **Architecture:** [how it works](https://raw.githubusercontent.com/Marker-Inc-Korea/AutoRAG/main/docs/contributing/architecture.md) · [indexing options](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/indexing/overview.md) · [retrieval methods](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/overview.md) · [Jev decisions](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/jev.md) · [retrieval memory](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/memory.md) · [learning to rank](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/retrieval/learning-to-rank.md) · [permissions](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/permissions.md) · [sending messages](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/messaging.md)
- **Reference:** [CLI commands](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/reference/cli.md) · [configuration](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/reference/configuration.md) · [TypeScript API](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/reference/typescript-api.md) · [MCP and Lite](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/mcp-server.md) · [datasources](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/datasources/overview.md) · [hosted Dazzi Models](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/guide/models.md) · [troubleshooting](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/guide/troubleshooting.md)
- **Connect:** [Telegram](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/telegram.md) · [WhatsApp](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/whatsapp.md) · [Discord](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/discord.md) · [all messengers](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/agents/messengers.md)
- **Why in-place federation:** [competitive landscape](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/contributing/design-notes.md) · **Supply chain:** [SBOM and audits](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/contributing/supply-chain.md) · **Legacy AutoML:** [legacy/](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/legacy/README.md)

## Community

- [CONTRIBUTING.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/CONTRIBUTING.md) · [MAINTAINERS](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/MAINTAINERS) · [AI_POLICY.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/AI_POLICY.md)
- Questions and ideas: [GitHub Discussions](https://github.com/Marker-Inc-Korea/AutoRAG/discussions). Bugs: issues.
- Security: [SECURITY.md](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/SECURITY.md). Enterprise: [jeffrey@markr.ai](mailto:jeffrey@markr.ai).

Built on [Pi](https://github.com/earendil-works/pi-mono), [MinSync](https://github.com/Marker-Inc-Korea/minsync), [im-not-llm](https://github.com/NomaDamas/im-not-llm), [lightfind](https://github.com/NomaDamas/lightfind), [dupey](https://github.com/NomaDamas/dupey), [kordoc](https://github.com/chrisryugj/kordoc), and more; see [licenses and acknowledgements](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/contributing/supply-chain.md#licenses-and-notices).

## License

AutoRAG Agent is [Apache-2.0](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/LICENSE); legacy `legacy/` is [Apache-2.0](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/legacy/LICENSE). Third-party notices: [`NOTICE`](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/NOTICE), [details](https://github.com/Marker-Inc-Korea/AutoRAG/blob/main/docs/contributing/supply-chain.md#licenses-and-notices).
