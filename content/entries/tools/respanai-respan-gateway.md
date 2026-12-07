---
slug: respanai-respan-gateway
name: respan-gateway
tagline: Open-source LLM gateway in Rust. One endpoint for OpenAI, Anthropic,
  Gemini and every other vendor. Any SDK, any model, any tool.
summary: "Respan Gateway: one universal adapter for AI."
categories:
  - agent-frameworks
tags:
  - ai-agents
  - ai-gateway
  - ai-proxy
  - anthropic
status: active
quality_percentile: 68
selection_reason: quality_percentile
first_seen: 2026-11-16
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: respanai/respan-gateway
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 1290
  last_commit: 2026-12-07T04:42:40Z
  stars_delta_7d: 139
  stars_growth_pct: 12.1
  trending_score: 155.79
  rank_current: 37
  rank_delta: 0
  velocity_source: snapshot_delta
  sparkline_4w:
    - 864
    - 1007
    - 1151
    - 1290
language: en
needs_keys: false
prerequisites:
  - rust
readme_source:
  repo: respanai/respan-gateway
  path: README.md
  branch: main
  fetched_at: 2026-12-07T11:13:43.153Z
  truncated: false
type: agent_tool
tool:
  subcategory: sdk_harness
  install_command: cargo install --git https://github.com/respanai/respan-gateway.git
  runtime: rust
  execution_mode: hybrid
  has_mcp_support: false
---

<div align="center">
  <a href="https://www.respan.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/assets/respan-wordmark-dark.svg">
      <img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/respan-wordmark.svg" alt="Respan" width="260">
    </picture>
  </a>

  <h3>Respan Gateway: one universal adapter for AI.</h3>

  <p>
    <a href="https://www.ycombinator.com/companies/respan"><img src="https://img.shields.io/badge/Y%20Combinator-W24-F26625?style=flat&logo=ycombinator&logoColor=white" alt="Y Combinator W24"></a>
    <a href="https://pypi.org/project/respan-gateway/"><img src="https://img.shields.io/pypi/v/respan-gateway?style=flat&logo=python&logoColor=white&label=PyPI&color=6D28D9" alt="PyPI"></a>
    <a href="https://crates.io/crates/respan-gateway"><img src="https://img.shields.io/crates/v/respan-gateway?style=flat&logo=rust&label=crates.io&color=6D28D9" alt="crates.io"></a>
    <a href="#license"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-brightgreen?style=flat" alt="License: MIT or Apache-2.0"></a>
    <a href="https://discord.com/invite/KEanfAafQQ"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat&logo=discord&logoColor=white" alt="Discord"></a>
  </p>

  <p>
    <a href="#quickstart"><b>Quickstart</b></a> ·
    <a href="https://www.respan.ai/docs/oss-gateway/introduction"><b>Docs</b></a> ·
    <a href="https://www.respan.ai/models"><b>Hosted models</b></a> ·
    <a href="https://gateway.respan.ai"><b>Endpoints</b></a> ·
    <a href="https://www.youtube.com/watch?v=pVv2ibXiTXM"><b>▶ Demo</b></a>
  </p>
</div>

**Respan Gateway** is an open-source AI gateway: a single Rust binary between
your code and every AI API. Not just LLMs: chat, realtime voice, images,
video, speech, embeddings and tools, from every major provider. Point the SDK
you already use at it, and call any of them, with fallback, tools and a live
log of every call built in.

<p align="center">
  <img alt="A terminal running pip install respan-gateway, then respan-gateway listening on 127.0.0.1:8080 with OpenAI, Anthropic and Gemini as providers" src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/hero.jpg" width="900">
</p>

## Features

<table>
<tr>
<td width="55%" valign="middle">

### Keep your SDK, call any model

OpenAI, Anthropic and Gemini clients can all call any chat model. Streaming, tools, images and reasoning are translated both ways.

[Docs →](https://github.com/respanai/respan-gateway/blob/main/docs/vendors.md)

</td>
<td width="45%"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/features/any-sdk.png" alt="The Anthropic SDK calling gpt-6-luna; the gateway translates Messages to Chat Completions and back" width="100%"></td>
</tr>
<tr>
<td width="55%" valign="middle">

### Multimodal

Realtime voice (OpenAI Realtime ⇄ Gemini Live), images, video, speech, transcription and embeddings, through the same gateway and the SDKs you already use.

[Docs →](https://github.com/respanai/respan-gateway/blob/main/docs/vendors.md)

</td>
<td width="45%"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/features/multimodal.png" alt="A realtime voice waveform, a generated image, video frames and an embedding vector" width="100%"></td>
</tr>
<tr>
<td width="55%" valign="middle">

### Server-side tools

Put MCP servers or built-in tools (web search, browsers, code sandboxes, memory) behind the gateway. It runs the tool loop server side, so any model can use them from a plain chat call.

[Docs →](https://github.com/respanai/respan-gateway/blob/main/docs/mcp.md)

</td>
<td width="45%"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/features/tools.png" alt="A chat that calls web search, a browser fetch and memory through MCP before answering" width="100%"></td>
</tr>
<tr>
<td width="55%" valign="middle">

### Built-in fallback and retries

A failed call falls back to the next provider, with retries and backoff. Hedged requests race a slow provider against the next one. Pick the first, cheapest or fastest.

[Docs →](https://github.com/respanai/respan-gateway/blob/main/docs/configuration.md)

</td>
<td width="45%"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/features/never-down.png" alt="Claude returns 529 and the call falls back to GPT; a hedged request where Gemini wins after 800ms" width="100%"></td>
</tr>
<tr>
<td width="55%" valign="middle">

### Your own plugin in minutes

One trait, four hooks: a plugin is a few lines of Rust, on the same API every built-in feature uses. Start from a recipe: guardrails, PII masking, billing or an LLM judge.

[Docs →](https://github.com/respanai/respan-gateway/blob/main/docs/plugins.md)

</td>
<td width="45%"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/features/plugins.png" alt="A plugin from examples/recipes/pii.rs that replaces emails with placeholders before the provider sees them" width="100%"></td>
</tr>
<tr>
<td width="55%" valign="middle">

### Built-in observability

Telemetry is built in: the web UI logs every call's cost, latency and tokens, and with a Respan key every request is traced in [Respan](https://respan.ai).

[Docs →](https://github.com/respanai/respan-gateway/blob/main/docs/configuration.md)

</td>
<td width="45%"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/features/observe.png" alt="A request log with status, model, latency and cost, and a trace with four spans" width="100%"></td>
</tr>
</table>

## Quickstart

**1. Install**

```bash
pip install respan-gateway
```

<details>
<summary>Other ways to install</summary>

| | |
|---|---|
| Shell script | `curl -fsSL https://raw.githubusercontent.com/respanai/respan-gateway/main/install.sh \| sh` |
| Cargo | `cargo install respan-gateway` |
| Docker | `docker run -p 8080:8080 -e OPENAI_API_KEY -e RESPAN_CLIENT_KEYS=<your key> ghcr.io/respanai/respan-gateway` |
| Binaries | [GitHub releases](https://github.com/respanai/respan-gateway/releases) for macOS, Linux and Windows |
| Inside Python | [Run it in-process](https://github.com/respanai/respan-gateway/blob/main/python/README.md), with no server |
| Inside Rust | [Mount it in your own service](https://github.com/respanai/respan-gateway/blob/main/docs/plugins.md#in-a-gateway-of-your-own) |

</details>

**2. Run it with a provider key**

```bash
export OPENAI_API_KEY=sk-...
respan-gateway
```

No config file needed: every provider whose key is set is ready. No provider
keys? One [Respan key](https://www.respan.ai/models) (`RESPAN_API_KEY`) reaches
every hosted model. The web UI is at [localhost:8080/ui/](http://localhost:8080/ui/).

**3. Call any model from the SDK you already use**

```python
from anthropic import Anthropic

client = Anthropic(base_url="http://localhost:8080", api_key="unused")
reply = client.messages.create(
    model="gpt-6-luna",
    max_tokens=256,
    messages=[{"role": "user", "content": "Hello!"}],
)
print(reply.content[0].text)
```

The real provider keys stay in the gateway, so `api_key` can be anything.

## Configuration

No config file is needed to start. When you want more, one `gateway.toml` sets
up keys, providers, routing, tools and tracing (`respan-gateway init` writes a
starter one):

```toml
# ── Client keys ───────────────────────────────────────────────────
client_keys = [{ name = "app", key = "env:APP_KEY" }]   # who may call the gateway

# ── Providers ─────────────────────────────────────────────────────
[providers.anthropic]                 # a built-in vendor: just add its key
vendor = "anthropic"
key    = "env:ANTHROPIC_API_KEY"

[providers.openai]
vendor = "openai"
key    = "env:OPENAI_API_KEY"

# ── Routes ────────────────────────────────────────────────────────
[routes.smart]                        # fallback: Claude, then GPT, each tried twice
to    = ["anthropic/claude-haiku-5-5", "openai/gpt-6-luna"]
tries = 2

# ── Tools ─────────────────────────────────────────────────────────
[tools.web]                           # search and browse as MCP tools, for any model
vendor = "tinyfish"
key    = "env:TINYFISH_API_KEY"

# ── Observability ─────────────────────────────────────────────────
[plugins.respan]                      # a trace per request in Respan
key = "env:RESPAN_API_KEY"
```

<details>
<summary>Hedge a slow provider</summary>

```toml
[routes.fast]                         # start GPT if Claude is 200ms late
to    = ["anthropic/claude-haiku-5-5", "openai/gpt-6-luna"]
hedge = "200ms"
```

</details>
<details>
<summary>Pick the cheapest model</summary>

```toml
[routes.cheap]                        # the cheapest candidate that can call tools
to    = ["openai/gpt-6-luna", "anthropic/claude-haiku-5-5"]
pick  = "cheapest"                    # or first, fastest, weighted, random
needs = ["tools"]
```

</details>
<details>
<summary>Any OpenAI-compatible endpoint</summary>

```toml
[providers.local]                     # vLLM, LM Studio, your own server...
formats  = ["openai-chat"]
base_url = "http://localhost:8000/v1"
```

</details>
<details>
<summary>An MCP server, with the tool loop</summary>

```toml
[tools.github]                        # any MCP server over HTTP
url  = "https://api.githubcopilot.com/mcp/"
auth = { bearer = "env:GITHUB_TOKEN" }

[plugins.tool_loop]                   # the gateway runs the tool calls for any model
allow     = ["github__search_*"]
max_steps = 8
```

</details>

Every option: [configuration docs](https://www.respan.ai/docs/oss-gateway/introduction) and the commented [`gateway.example.toml`](https://github.com/respanai/respan-gateway/blob/main/gateway.example.toml).

## Works with your SDK

Every SDK, agent framework and coding agent that lets you set a base URL works
with the gateway: point it at the gateway and keep your code. How to set it in
each one is in one place, so you don't have to dig through each tool's docs.

| Client | Base URL |
|---|---|
| OpenAI SDK (Chat Completions, Responses) | `http://localhost:8080/v1` |
| Anthropic SDK | `http://localhost:8080` |
| Google GenAI | `http://localhost:8080` |

**LLM SDKs:** [OpenAI SDK](https://www.respan.ai/docs/integrations/gateway/open-ai-sdk) · [Anthropic SDK](https://www.respan.ai/docs/integrations/gateway/anthropic-sdk) · [Google GenAI](https://www.respan.ai/docs/integrations/gateway/google-gen-ai) · [LiteLLM](https://www.respan.ai/docs/integrations/gateway/lite-llm)<br>
**Agent frameworks:** [Vercel AI SDK](https://www.respan.ai/docs/integrations/gateway/vercel-ai-sdk) · [LangChain](https://www.respan.ai/docs/integrations/gateway/lang-chain) · [OpenAI Agents](https://www.respan.ai/docs/integrations/gateway/open-ai-agents) · [Claude Agent SDK](https://www.respan.ai/docs/integrations/gateway/claude-agent-sdk) · [Pydantic AI](https://www.respan.ai/docs/integrations/gateway/pydantic-ai)<br>
**Coding agents:** [Claude Code](https://www.respan.ai/docs/integrations/gateway/claude-code) · [Codex CLI](https://www.respan.ai/docs/integrations/gateway/codex-cli) · [Cursor](https://www.respan.ai/docs/integrations/gateway/cursor) · [Gemini CLI](https://www.respan.ai/docs/integrations/gateway/gemini-cli) · [OpenCode](https://www.respan.ai/docs/integrations/gateway/open-code)

[All other setup guides →](https://www.respan.ai/docs/integrations/gateway/overview)

**Guides:** [Use GPT, Gemini and any other model in Claude Desktop](https://github.com/respanai/respan-gateway/blob/main/examples/guides/claude-desktop/README.md)

## Providers and tools

**Model providers**: 31 built in, plus any OpenAI-compatible endpoint. [What each supports →](https://github.com/respanai/respan-gateway/blob/main/docs/vendors.md)

<table>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/respan-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/respan.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Respan</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/openai-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/openai.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;OpenAI</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/anthropic-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/anthropic.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Anthropic</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/gemini.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Gemini</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/openrouter-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/openrouter.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;OpenRouter</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/azure.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Azure</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/bedrock.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Amazon&nbsp;Bedrock</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/xai-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/xai.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;xAI</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/mistral.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Mistral</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/qwen.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Qwen</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/deepseek.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;DeepSeek</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/deepinfra-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/deepinfra.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;DeepInfra</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/together.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Together</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/fireworks.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Fireworks</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/baseten-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/baseten.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Baseten</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/perplexity.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Perplexity</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/minimax.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;MiniMax</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/zai-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/zai.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Z.ai</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/cloudflare.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Cloudflare</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/ollama-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/ollama.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Ollama</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/vllm.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;vLLM</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/empiriolabs.png" width="20" height="20" align="absmiddle" alt="">&nbsp;EmpirioLabs&nbsp;AI</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/stepfun.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;StepFun</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/primeintellect-dark.png"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/primeintellect.png" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Prime&nbsp;Intellect</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/morph-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/morph.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Morph</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/deeprelay.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;DeepRelay</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/typesafe.png" width="20" height="20" align="absmiddle" alt="">&nbsp;TypeSafe</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/phonic-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/phonic.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Phonic</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/groq-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/groq.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Groq</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/cerebras-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/cerebras.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Cerebras</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/concentrate-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/concentrate.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Concentrate</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/bfl-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/bfl.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Black&nbsp;Forest&nbsp;Labs</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/elevenlabs-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/elevenlabs.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;ElevenLabs</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/vidu-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/vidu.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Vidu</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/runway-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/runway.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Runway</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vendors/ideogram-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/vendors/ideogram.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Ideogram</td><td>Subquadratic</td></tr>
</table>

**Tools**: any MCP server, plus 14 built-in tool vendors any model can use. [All tools →](https://github.com/respanai/respan-gateway/blob/main/docs/tool-vendors.md)

<table>
<tr><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/tavily.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Tavily</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/exa.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Exa</td><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/tool-vendors/linkup-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/linkup.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Linkup</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/firecrawl.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Firecrawl</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/browserbase.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Browserbase</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/tinyfish.png" width="20" height="20" align="absmiddle" alt="">&nbsp;TinyFish</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/apify.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Apify</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/e2b.png" width="20" height="20" align="absmiddle" alt="">&nbsp;E2B</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/tool-vendors/daytona-dark.png"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/daytona.png" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;Daytona</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/context7.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Context7</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/reducto.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Reducto</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/zep.png" width="20" height="20" align="absmiddle" alt="">&nbsp;Zep</td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/tool-vendors/elevenlabs-dark.svg"><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/elevenlabs.svg" width="20" height="20" align="absmiddle" alt=""></picture>&nbsp;ElevenLabs</td><td><img src="https://raw.githubusercontent.com/respanai/respan-gateway/main/docs/assets/tool-vendors/cloudinary.svg" width="20" height="20" align="absmiddle" alt="">&nbsp;Cloudinary</td></tr>
</table>

**Your own**: anything missing is a plugin away, on the same Rust API every built-in feature uses. Start from the [plugin guide](https://github.com/respanai/respan-gateway/blob/main/docs/plugins.md) or a recipe: [guardrails](https://github.com/respanai/respan-gateway/blob/main/examples/recipes/guardrail.rs) · [PII masking](https://github.com/respanai/respan-gateway/blob/main/examples/recipes/pii.rs) · [billing](https://github.com/respanai/respan-gateway/blob/main/examples/recipes/billing.rs) · [LLM judge](https://github.com/respanai/respan-gateway/blob/main/examples/recipes/judge.rs) · [fallback](https://github.com/respanai/respan-gateway/blob/main/examples/recipes/fallback.rs) · [MCP proxy](https://github.com/respanai/respan-gateway/blob/main/examples/recipes/mcp_proxy.rs) · [all examples →](https://github.com/respanai/respan-gateway/blob/main/examples/README.md)

## Performance

| | Respan Gateway | Bifrost | Portkey | LiteLLM (1 worker) |
|---|---:|---:|---:|---:|
| Added latency (p50) | **0.07 ms** | 0.16 ms | 0.17 ms | 4.34 ms |
| Throughput | **56,734/s** | 18,182/s | 4,187/s | 268/s |
| Memory | **31 MB** | 488 MB | 350 MB | 418 MB |
| 1k streams, success | **100%** | 92–100% | — | 79% |
| p99 with 5% slow calls | **105 ms** | 2,002 ms | 2,003 ms | 2,024 ms |

## Community

- Questions and ideas: [Discord](https://discord.com/invite/KEanfAafQQ) or [Discussions](https://github.com/respanai/respan-gateway/discussions)
- Missing a provider or feature? [Open an issue](https://github.com/respanai/respan-gateway/issues/new/choose)
- Want to contribute? Read [CONTRIBUTING.md](https://github.com/respanai/respan-gateway/blob/main/CONTRIBUTING.md) and pick a [good first issue](https://github.com/respanai/respan-gateway/labels/good%20first%20issue). A new provider is usually one file.
- Security issues: see [SECURITY.md](https://github.com/respanai/respan-gateway/blob/main/SECURITY.md)

Thank you to everyone who has contributed to Respan Gateway:

<a href="https://github.com/respanai/respan-gateway/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=respanai/respan-gateway" alt="Contributors">
</a>

## Respan managed gateway

Respan runs the same gateway for you at [gateway.respan.ai](https://gateway.respan.ai).

- One key for every [hosted model](https://www.respan.ai/models)
- Up to 55% off tokens, 0% fee
- [Get an API key →](https://respan.ai/ai-gateway)

## License

[MIT](https://github.com/respanai/respan-gateway/blob/main/LICENSE-MIT) or [Apache-2.0](https://github.com/respanai/respan-gateway/blob/main/LICENSE-APACHE), at your option.
