---
slug: shenseanchen-waku-agent
name: waku-agent
tagline: "Waku Agent is an open-source AI agent harness you own: loop, memory,
  evals, and an always-on layer (event inbox, timers, approvals, outbox), in
  code t"
summary: Your own AI assistant. On your laptop. In code you can read in an afternoon.
categories:
  - agent-frameworks
tags:
  - agent-framework
  - agent-harness
  - ai-agent
  - ai-assistant
status: active
quality_percentile: 66
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: ShenSeanChen/waku-agent
  official_vendor: false
  license: MIT
signals:
  stars: 2306
  last_commit: 2026-11-30T02:35:04Z
  stars_delta_7d: 56
  stars_growth_pct: 2.5
  trending_score: 57.39
  rank_current: 76
  rank_delta: -12
  velocity_source: snapshot_delta
  sparkline_4w:
    - 2152
    - 2178
    - 2250
    - 2306
language: en
needs_keys: false
prerequisites:
  - python
readme_source:
  repo: ShenSeanChen/waku-agent
  path: README.md
  branch: main
  fetched_at: 2026-11-30T11:22:27.530Z
  truncated: false
type: agent_tool
tool:
  subcategory: memory_rag
  install_command: pip install waku-agent
  runtime: python
  execution_mode: local
  has_mcp_support: true
  mcp_launch:
    transport: stdio
    command: uvx
    args:
      - waku-agent
    env_vars: []
    confidence: manifest
---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/waku-mark-on-dark.svg">
  <img src="https://raw.githubusercontent.com/ShenSeanChen/waku-agent/main/docs/brand/waku-mark-on-light.svg" alt="Waku" width="76" align="right">
</picture>

# waku-agent

**Your own AI assistant. On your laptop. In code you can read in an afternoon.**

Meet **Waku** — a local-first personal assistant that shows the five pillars behind every
serious agent: **Harness · Loop · Memory · Eval/LLM-Ops · Always-on**. No frameworks hiding the good parts.
Built by [seanchen.io](https://seanchen.io).

- **Local-first.** Your memory is one SQLite file. Open it. Read it. It's yours.
- **Memory is the hero.** Semantic + episodic + procedural — with a gate that decides *whether*
  to remember, and a pass that decides *what* to keep.
- **The loop is ~95 lines** of plain Python. Step through it.
- **Watch it think.** A local dashboard lights up every message as it flows through the harness.
- **Eval built in.** Deterministic tests *and* LLM-as-judge, side by side, with a release gate.
- **Always-on.** It sleeps until an event arrives: a message, a timer, your yes. Every event is a
  row on disk first, so a crash loses nothing.

![waku-agent architecture — the whiteboard](https://raw.githubusercontent.com/ShenSeanChen/waku-agent/main/docs/architecture-whiteboard.png)

> The system-design whiteboard from the series.
> Every box maps to a file — see [the architecture](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/architecture.md).

> **Always-on** is what happens *around* a run. Picture the whole chart above as one box called
> "a run": an event inbox and timers wake it, permissions can pause it for your yes, and an outbox
> sends what it decided. The files are in [`waku/alwayson/`](https://github.com/ShenSeanChen/waku-agent/blob/main/waku/alwayson/).

**▶ Watch the series**

- [AI Agent Harness & Loop Engineering in 19 min](https://www.youtube.com/watch?v=GrNbuWWJYiI): the concepts behind the first chart.
- [The 20-min code walkthrough](https://www.youtube.com/watch?v=rvRyBhILrls&list=PLE9hy4A7ZTmpGq7GHf5tgGFWh2277AeDR&index=42): the loop, the memory pillars, the evals, the Telegram gateway and the "Waku Waku" wake word, live.

**[Waku Memory](https://www.waku.one)** — the same memory in Claude Code, Codex, Grok Bot and this agent: [waku.one](https://www.waku.one) · [docs](https://www.waku.one/docs)

[YouTube](https://www.youtube.com/@SeanAIStories) · [X](https://x.com/ShenSeanChen) · [LinkedIn](https://linkedin.com/in/shen-sean-chen) · [Instagram](https://www.instagram.com/sean_ai_stories) · [TikTok](https://www.tiktok.com/@sean_ai_stories) · [Discord](https://discord.gg/ebbdvSCXqu) ·
[哔哩哔哩](https://space.bilibili.com/479332937) · [小红书](https://www.xiaohongshu.com/user/profile/5cf02cfb0000000005014371) · [抖音](https://www.douyin.com/user/MS4wLjABAAAAWCkd62_e8q4n-S34LIL04HsYN3m03l8MFdVYZToojP8)

### [Buy me a coffee](https://buy.stripe.com/5kA176bA895ggog4gh) — it keeps this repo (and the videos) coming

## Quickstart

Just want to run it:

```bash
pip install waku-agent
waku                                    # talk to your Waku in the terminal
waku dashboard                          # …or the browser cockpit → localhost:7777
```

It will tell you which key to set the first time. **No paid key?** With OpenRouter, Waku
uses free models by default: make a key at [openrouter.ai/keys](https://openrouter.ai/keys), then run
`WAKU_PROVIDER=openrouter OPENROUTER_API_KEY=<your-key> waku`. Free models are rate-limited.

Want to **read the code** (the
point of this repo) or contribute — clone it instead:

```bash
git clone https://github.com/ShenSeanChen/waku-agent && cd waku-agent
uv venv && uv pip install -e .          # create the env + install the `waku` command
cp .env.example .env                    # pick a provider, paste ONE key
uv run waku                             # talk to your Waku in the terminal
uv run waku dashboard                   # …or the browser cockpit → localhost:7777
uv run waku serve                       # …or always-on: it wakes for Telegram, Slack, GitHub and timers
```

To run the evals, install the test extras first. `make eval` then runs the offline checks
with no API key:

```bash
uv pip install -e ".[dev,eval,hosted]"
make eval
```

**Now try it.** *"Remember that Alex prefers morning meetings."* Quit. Restart.
*"Book a catch-up with Alex on Friday."* → it remembers, and books 9am. Your memory is one
file: `~/.waku/state.db`, the same from every folder.

**Use the model you already pay for.** Anthropic (default), OpenAI, Gemini, DeepSeek, MiniMax,
Kimi, GLM, OpenRouter (one key, hundreds of hosted models), OpenCode Zen, or OpenCode Go —
set `WAKU_PROVIDER=`, paste the key, done. One dialect in the loop;
a [~60-line adapter](https://github.com/ShenSeanChen/waku-agent/blob/main/waku/loop/models.py) handles the rest.

New to it? **[Getting started](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/getting-started.md)** walks the whole setup, with a check
at the end of every step.

## Connect Waku Memory

Waku's own memory is local. **[Waku Memory](https://www.waku.one)** is the hosted memory you
share across agents: save something in Claude Code, recall it here.

```bash
waku plugin install waku@waku-memory    # or /plugin install waku@waku-memory in the dashboard chat
waku mcp login waku_memory              # sign in, once, in your browser
waku skill export --to claude,codex     # carry Waku's skills to Claude Code and Codex too
```

That installs the Waku plugin, the one Claude Code and Codex use. To connect Claude Code, Codex, Hermes or Grok Bot to the
same memory, see [integrations](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/integrations.md#share-one-memory-with-your-other-agents-waku-memory).
**For a team.** A Waku Memory team space is one memory your whole team's agents write to and
read from: a decision one person's coding agent saves on Monday is there when a teammate, or
Waku in your Slack channel, is asked about it on Friday. Personal memories stay personal; a
person shares one into the team when they choose to.

For live data when it researches, `waku connect treg` (or `/connect treg`) signs in to your own
[treg](https://treg.to) account the same way; see [integrations](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/integrations.md#live-data-for-research-treg).

## What's inside

| Pillar | In one line | Read more |
|---|---|---|
| **Harness** | gateways (terminal, dashboard, voice, Telegram, Discord, WhatsApp) and tools around one loop | [architecture](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/architecture.md) |
| **Loop** | ~95 lines of plain Python: reason, act, repeat, with two ways to stop | [the tour](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/tour.md#the-loop) |
| **Memory** | semantic, episodic and procedural (skills); a gate decides *whether* to remember, consolidation decides *what* to keep | [the tour](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/tour.md#the-retrieval-gate) |
| **Eval / LLM-Ops** | deterministic tests and LLM-as-judge side by side, a release gate, a trace for every turn | [evals](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/evals.md) |
| **Always-on** | an event inbox, timers that repeat, runs that pause for your yes, and an outbox that sends once: `waku serve` | [integrations](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/integrations.md#always-on-waku-serve) |

**How is this different from ChatGPT or Claude Desktop?** Those are products you *use*. This is a
codebase you *own*: the loop, the memory schema, the gate and the eval harness are all yours to
read and change. Versus the big open-source assistants (OpenClaw, Hermes)? Same architecture,
1/100th the code. And where those are one person's agent, Waku is built to be a teammate: the
same always-on blocks, with a memory a whole team shares.

## Hosted, if you'd rather not run it

[agent.waku.one](https://agent.waku.one) runs the same harness for you: sign in, press
**Add to Slack**, and mention `@Waku` in a channel. It answers in the thread, sets reminders and
a daily brief, and reads Notion, Linear, GitHub and Gmail once you connect them. It reads and
drafts; anything that changes the outside world still needs your yes.

- **In a channel** it answers from what the team shares. Your personal notes stay out.
- **In a private chat** it is the same Waku, and there it can use your own memories and mail.
  Today that works for the person who added Waku to the workspace.

It is a preview, invite-only for now. The code is in [`hosted/`](https://github.com/ShenSeanChen/waku-agent/blob/main/hosted/README.md) under the
Elastic License, so you can run the whole platform yourself.

## Docs

| Read | For |
|---|---|
| [Getting started](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/getting-started.md) | installing, the first run, connecting Waku Memory |
| [The tour](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/tour.md) | the dashboard, things to try, the loop, graph workflows, skills |
| [Architecture](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/architecture.md) | every box on the whiteboard, and the file behind it |
| [Integrations](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/integrations.md) | voice, Telegram, always-on `waku serve`, calendars, MCP servers, Waku Memory |
| [Commands](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/commands.md) | every `waku` and `make` command |
| [Evals & tracing](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/evals.md) | the two kinds of eval, the Docker tier, the release gate, traces and spend |
| [Roadmap](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/roadmap.md) | what is live, what is still a skeleton, upgrade paths |
| [Whiteboards](https://github.com/ShenSeanChen/waku-agent/blob/main/docs/README.md#whiteboards) | the editable system-design charts from the videos |
| [lab/](https://github.com/ShenSeanChen/waku-agent/blob/main/lab/README.md) | Waku meets other agents and models: the video experiments |
| [AGENTS.md](https://github.com/ShenSeanChen/waku-agent/blob/main/AGENTS.md) · [CONTRIBUTING.md](https://github.com/ShenSeanChen/waku-agent/blob/main/CONTRIBUTING.md) | the rules, and how to send a PR |

## Community

Star the repo, join the [Discord](https://discord.gg/ebbdvSCXqu), and grab a
[good first issue](https://github.com/ShenSeanChen/waku-agent/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
— that link is the live list, so it's always current. Gateways, memory backends and
community skills are all shaped to be first PRs; the easiest needs no Python at all
(see [contributing a skill](https://github.com/ShenSeanChen/waku-agent/blob/main/CONTRIBUTING.md)).

**Comment on an issue before you start** and it gets assigned to you, so two people
never build the same thing.

## Also from me

- **[launch-mvp-stripe-nextjs-supabase](https://github.com/ShenSeanChen/launch-mvp-stripe-nextjs-supabase)** — NextJS + Supabase + Stripe, everything you need to ship a SaaS.
- **[AutoManus.io](https://automanus.io)** — my AI startup: a sales lead manager for made-to-order products. It embeds where conversations already happen (WhatsApp, email, web chat) to capture inbound, automate follow-ups and kill CRM busywork. Pre-seed backed by Character VC. ([AutoManus Discord](https://discord.gg/SxXATg9rSK))

Code is MIT — see [LICENSE](https://github.com/ShenSeanChen/waku-agent/blob/main/LICENSE) — **except `hosted/`, which is Elastic
License 2.0**: run it yourself, including commercially, but not as a service for
others. See [hosted/LICENSE](https://github.com/ShenSeanChen/waku-agent/blob/main/hosted/LICENSE). `waku/`, the harness itself and
everything PyPI ships, is MIT. The Waku name, mark and design system belong to
AutoManus Technologies, Inc. and are not MIT — see [LICENSE-BRAND](https://github.com/ShenSeanChen/waku-agent/blob/main/LICENSE-BRAND). Built by [@ShenSeanChen](https://github.com/ShenSeanChen)
([YouTube](https://www.youtube.com/@SeanAIStories) · [X](https://x.com/ShenSeanChen)).
