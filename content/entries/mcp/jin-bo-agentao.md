---
slug: jin-bo-agentao
name: agentao
tagline: "Local-first, governed AI agent runtime for Python — embed it in your
  app, or run it as a CLI or ACP server. Permissions, MCP, memory and audit
  replay "
summary: "The full handbook lives in developer-guide/ (VitePress, bilingual).
  Production site: agentao.cn."
categories:
  - agent-frameworks
tags:
  - acp
  - agent-framework
  - ai-agent
  - cli
status: active
quality_percentile: 19
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: jin-bo/agentao
  official_vendor: false
  license: MIT
signals:
  stars: 317
  last_commit: 2026-12-07T07:42:24Z
  stars_delta_7d: 1
  stars_growth_pct: 0.3
  trending_score: 1
  rank_current: 115
  rank_delta: -11
  velocity_source: snapshot_delta
  sparkline_4w:
    - 313
    - 314
    - 316
    - 317
language: en
needs_keys: false
prerequisites:
  - Python >= 3.10
  - uv
readme_source:
  repo: jin-bo/agentao
  path: README.md
  branch: main
  fetched_at: 2026-12-07T11:14:55.005Z
  truncated: false
type: mcp_server
launch:
  transport: stdio
  command: uvx
  args:
    - agentao
  env_vars: []
  confidence: manifest
---

# Agentao (Agent + Tao)
```
   ___                      _
  / _ \ ___ _ ___  ___  ___| |_  ___  ___
 /  _  // _` / -_)| _ \/ _ \  _|/ _` / _ \
/_/ |_| \__, \___||_// \___/\__|\__,_\___/
        |___/        (The Way of Agents)
```

> **"Order in Chaos, Path in Intelligence."**
>
> **Agentao** is a **Governed Agent Runtime** — a local-first, private-first, embeddable agent harness for Python hosts. Permissions, protocols, memory, plugins, and multi-session control are all first-class.

[中文版本 README.zh.md](https://github.com/jin-bo/agentao/blob/main/README.zh.md)

---

## 📚 Documentation — read this first

The full handbook lives in `developer-guide/` (VitePress, bilingual). Production site: **[agentao.cn](https://agentao.cn)**.

| Audience | Read | Site |
|---|---|---|
| **Coding agents** — Claude Code / Codex / … embedding Agentao into another project | [`docs/guides/embed-for-agents.md`](https://github.com/jin-bo/agentao/blob/main/docs/guides/embed-for-agents.md) (distilled, copy-paste playbook) | — |
| **CLI users** — driving `agentao` in the terminal | [`developer-guide/en/cli/`](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/) (13 chapters: slash commands · plan mode · memory · replay · …) | [agentao.cn/en/cli/](https://agentao.cn/en/cli/) |
| **Embedding developers** — building Agentao into your app | [`developer-guide/en/`](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/) (Parts 1–7 + Appendix) | [agentao.cn](https://agentao.cn) |
| **中文** | [`developer-guide/zh/cli/`](https://github.com/jin-bo/agentao/blob/main/developer-guide/zh/cli/) · [`developer-guide/zh/`](https://github.com/jin-bo/agentao/blob/main/developer-guide/zh/) | [agentao.cn/zh/cli/](https://agentao.cn/zh/cli/) · [agentao.cn/zh/](https://agentao.cn/zh/) |

Browse locally:

```bash
cd developer-guide && npx vitepress dev
```

For schema-level reference (every config file, every env var, every public API), the canonical doc is [`docs/reference/configuration.md`](https://github.com/jin-bo/agentao/blob/main/docs/reference/configuration.md). Everything else is in the Developer Guide.

---

## Embed in 30 lines

```bash
pip install agentao
```

```python
from pathlib import Path
from agentao import Agentao
from agentao.llm import LLMClient
from agentao.transport import NullTransport

with Agentao(
    working_directory=Path("/tmp/agent-run-1"),
    llm_client=LLMClient(
        api_key="sk-...",
        base_url="https://api.openai.com/v1",
        model="gpt-5.4",
    ),
    transport=NullTransport(),
) as agent:
    reply = agent.chat("Summarize today's logs.")
    print(reply)
```

This constructs an agent with **no env-discovery, no implicit network, no global state** — the host owns every input. For env-driven discovery (the path the CLI uses), call `agentao.embedding.build_from_environment(working_directory=...)` instead.

Embedding details: [Developer Guide · Part 2 (Lifecycle)](https://agentao.cn/en/part-2/) and [Part 4 (Host Contract)](https://agentao.cn/en/part-4/7-host-contract).

> **Coding agent** (Claude Code, Codex, …) tasked with embedding Agentao into another project? Read [`docs/guides/embed-for-agents.md`](https://github.com/jin-bo/agentao/blob/main/docs/guides/embed-for-agents.md) — a distilled, copy-paste integration playbook with construction skeletons, import rules, and a checklist.

---

## CLI Quickstart

```bash
pip install 'agentao[cli]'

# .env in your project (all three are required):
printf "OPENAI_API_KEY=sk-your-key\nOPENAI_BASE_URL=https://api.openai.com/v1\nOPENAI_MODEL=gpt-5.4\n" > .env

# Smoke test — non-interactive
agentao -p "Reply with the single word: OK"

# Interactive REPL
agentao
```

> **Upgrading from 0.4.x?** 0.5.0 removes what 0.4.x deprecated — `agentao.harness` (use `agentao.host`), `agentao.session` (use `agentao.embedding.sessions`) and the eight callback kwargs on `Agentao(...)` (use `transport=`, or `build_compat_transport`) — and two things that never warned: `project_root` is required on the session functions, and `Agentao(...)` takes only its first five parameters positionally. See [docs/migration/0.4.x-to-0.5.0.md](https://github.com/jin-bo/agentao/blob/main/docs/migration/0.4.x-to-0.5.0.md).
>
> **Upgrading from 0.3.x?** From 0.4.0 the CLI deps moved into the `[cli]` extra. Use `pip install 'agentao[full]'` for zero behaviour change. See [docs/migration/0.3.x-to-0.4.0.md](https://github.com/jin-bo/agentao/blob/main/docs/migration/0.3.x-to-0.4.0.md).

First commands once the REPL is up:

```text
/help       Every slash command + tools the agent has
/status     Model, mode, tokens, active skills
/model      Switch model on the current provider
/mode       Switch permission mode (read-only · workspace-write · full-access)
/plan       Enter plan mode (read-only thinking with .agentao/plan.md)
/memory     Inspect persistent memory
/mcp list   MCP server status
/exit       Leave cleanly (don't Ctrl+C)
```

CLI handbook: **[agentao.cn/en/cli/](https://agentao.cn/en/cli/)** — 13 chapters covering every slash command and the mental model behind them.

---

## Why Agentao?

The name encodes the design: *Agent* (capability) + *Tao* (governance). Three pillars of a governed runtime:

| Pillar | What it means | How Agentao implements it |
|---|---|---|
| **Constraint** (约束) | Agents must not act without consent | Tool confirmation · permission modes (`read-only` / `workspace-write` / `full-access` / `plan`) · macOS `sandbox-exec` |
| **Connectivity** (连接) | Agents must reach the world beyond training | MCP (stdio / Streamable HTTP / SSE) · ACP (full-agent JSON-RPC) · plugins · hooks |
| **Observability** (可观测性) | Agents must show their work | Live thinking display · streaming tool output · full LLM logging · JSONL replay |

How this compares with the Claude Agent SDK, the OpenAI Agents SDK and Strands — and when one of those is the better fit: **[Compared with Vendor SDKs](https://agentao.cn/en/part-1/6-compared-to-vendor-sdks)**.

---

## Feature Overview

| Area | What you get | Deep dive |
|---|---|---|
| **Governance** | Tool confirmation, four permission modes, plan mode, macOS sandbox | [CLI ch. 3](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/3-permissions-modes.md) · [ch. 4](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/4-plan-mode.md) |
| **Context** | Token tracking, LLM-summarized compaction, overflow recovery, file re-injection | [CLI ch. 7](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/7-context-status.md) |
| **Memory** | SQLite-backed persistent memory with two scopes (user / project), automatic recall, Chinese word segmentation (rjieba) | [CLI ch. 6](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/6-memory.md) |
| **Skills** | Auto-discovered from `skills/`, GitHub-installable (`agentao skill install owner/repo[:path][@ref]`), plus `/crystallize` workflow | [CLI ch. 5](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/5-skills-crystallize.md) |
| **Protocols** | MCP (stdio / Streamable HTTP / SSE) for tools · ACP (stdio JSON-RPC) for full agents · plugin lifecycle | [CLI ch. 8](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/8-mcp-acp-plugins.md) |
| **Sessions** | Saved after every turn · `/sessions` resume, rename and clone · `agentao --resume` | [CLI ch. 11](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/11-sessions-agents.md) |
| **Sub-agents** | Built-in `codebase-investigator` / `generalist` · custom `.agentao/agents/<name>.md` · foreground/background dashboard | [CLI ch. 11](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/11-sessions-agents.md) |
| **Replay & Output** | JSONL session recordings under `.agentao/replays/` · markdown-toggle · `/copy` last reply · `/export` a conversation to Markdown | [CLI ch. 9](https://github.com/jin-bo/agentao/blob/main/developer-guide/en/cli/9-replay-output.md) |
| **Embedding** | `Agentao(...)` constructor · `events()` stream · `active_permissions()` · capability injection · ACP Pydantic schemas | [DG Part 2](https://agentao.cn/en/part-2/) · [Part 4](https://agentao.cn/en/part-4/) |

---

## Installation

```bash
# Embedding host (Python `from agentao import Agentao`) — smallest closure
pip install agentao

# CLI user (`agentao` console script) — adds rich/prompt-toolkit/readchar/pygments
pip install 'agentao[cli]'

# Zero-behaviour-change upgrade from 0.3.x — full closure
pip install 'agentao[full]'
```

**Required Python:** 3.10+. **Required env:** `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` — all three, or startup raises `ValueError`.

For Anthropic / Gemini / DeepSeek / any OpenAI-compatible provider, set `<NAME>_API_KEY` + `<NAME>_BASE_URL` + `<NAME>_MODEL` and pick it via `LLM_PROVIDER` or `/provider` at runtime. To talk to Anthropic's own API natively (Messages API — working prompt caching, signed thinking), add `<NAME>_API_FORMAT=anthropic-messages`; for OpenAI's Responses API (a reasoning model's reasoning kept across requests), `<NAME>_API_FORMAT=openai-responses`. It is never inferred from a URL or a name. Full list: [`docs/reference/configuration.md`](https://github.com/jin-bo/agentao/blob/main/docs/reference/configuration.md).

---

## For contributors

```bash
git clone https://github.com/jin-bo/agentao
cd agentao
uv sync
cp .env.example .env

# Run the CLI from source
uv run agentao
# or
./run.sh

# Tests
uv run python -m pytest tests/
```

Contributor entry points:

| What | Where |
|---|---|
| Project layout, code conventions | [`CLAUDE.md`](https://github.com/jin-bo/agentao/blob/main/CLAUDE.md) |
| Adding a tool / agent / skill | [Developer Guide · Part 5](https://agentao.cn/en/part-5/) |
| Plugin author guide | [Developer Guide · §5.7](https://agentao.cn/en/part-5/7-plugin-hooks) |
| Embedding contract & ACP schemas | [Developer Guide · Part 4](https://agentao.cn/en/part-4/) |
| Examples (skills · personas · integration blueprints) | [`examples/`](https://github.com/jin-bo/agentao/blob/main/examples/) |

---

## Design Principles

1. **Minimalism (极简)** — `pip install agentao` and you're running. No databases, no cloud dependencies.
2. **Transparency (透明)** — Reasoning chain on screen in real time. Every LLM call and tool call logged to `agentao.log`.
3. **Integrity (完整)** — Context never silently dropped: LLM-summarized compaction, automatic memory recall, conversation continuity across restarts.

---

## Etymology

**Agentao** = *Agent* + *Tao* (道) — the natural order that underlies all things. Three intertwined meanings:

- **Laws (法则)** — rules that constrain and shape behavior
- **Methods (方法)** — paths and techniques for accomplishing goals
- **Paths (路径)** — routes through which things flow and connect

An agent without Tao is powerful but unpredictable. *Agentao* is the structure that makes that power trustworthy.

---

## License

Open source. Use and modify as needed.

## Acknowledgments

- LLM clients: [OpenAI Python SDK](https://github.com/openai/openai-python) · [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python)
- CLI: [Rich](https://github.com/Textualize/rich) · [prompt_toolkit](https://github.com/prompt-toolkit/python-prompt-toolkit) · [readchar](https://github.com/magmax/python-readchar)
- Optional local JS rendering for `web_fetch`: [Playwright](https://github.com/microsoft/playwright-python)
- MCP: [Model Context Protocol SDK](https://github.com/modelcontextprotocol/python-sdk) — architecture inspired by [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- Inspired by [Claude Code](https://github.com/anthropics/claude-code)
