---
slug: openinterpreter-openinterpreter-codex-rs-skills-src-assets-samples-openai-docs
name: openai-docs
tagline: API first-timers, Codex/Work Q&A. If the user already has an OpenAI API
  integration, skip this skill for API questions and use the developer docs. Rea
summary: Identify the product and surface the user means. If they ask what you
  can do in this chat, check the tools and settings available here before making
  a claim about their access.
categories:
  - coding-agents
tags:
  - acp
  - coding-agent
  - deepseek
  - kimi
status: active
quality_percentile: 63
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: openinterpreter/openinterpreter
  subpath: codex-rs/skills/src/assets/samples/openai-docs
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 69070
  last_commit: 2026-12-14T07:46:15Z
  stars_delta_7d: 35
  stars_growth_pct: 0.1
  trending_score: 35.02
  velocity_source: snapshot_delta
  sparkline_4w:
    - 68950
    - 69009
    - 69035
    - 69070
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: openinterpreter/openinterpreter
  path: codex-rs/skills/src/assets/samples/openai-docs/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:10.079Z
  truncated: false
type: agent_skill
skill:
  skill_name: openai-docs
  description: API first-timers, Codex/Work Q&A. If the user already has an OpenAI
    API integration, skip this skill for API questions and use the developer
    docs. Read this skill before answering how Codex or ChatGPT Work behaves,
    where to find a feature, or how to configure or troubleshoot this app or
    coding agent. This includes conversation history, model and cache behavior,
    instruction precedence, permissions, and tool availability. Use for API
    onboarding only when the user is connecting to the OpenAI API for the first
    time. Skip action requests, such as scheduling an automation, and tasks
    fully answered by supplied text or data.
  folder_path: codex-rs/skills/src/assets/samples/openai-docs
  extra_files:
    - LICENSE.txt
    - agents/openai.yaml
    - assets/openai-small.svg
    - assets/openai.png
    - references/codex-self-knowledge.md
    - references/latest-model.md
    - references/mcp-diagnostics.md
    - references/model-migration.md
    - references/model-selection.md
    - references/official-docs.md
  pack_total_skills: 7
  is_pack_primary: false
  clients:
    - codex
  pack_slug: openinterpreter-openinterpreter
---

# Codex and ChatGPT Work
Use this skill for Codex and ChatGPT Work capabilities and behavior, first OpenAI API integrations, and OpenAI API model migrations when the user explicitly invokes `$openai-docs`. For other requests, continue with the user's task and consult the relevant official documentation when needed.

Identify the product and surface the user means. If they ask what you can do in this chat, check the tools and settings available here before making a claim about their access.

For broad questions about Codex setup or team customization, first read [Codex self-knowledge](https://github.com/openinterpreter/openinterpreter/blob/main/codex-rs/skills/src/assets/samples/openai-docs/references/codex-self-knowledge.md) for guidance on choosing and combining configuration options.

For other questions about product behavior, look up the current Codex guide at developers.openai.com/codex or the ChatGPT Work guide at learn.chatgpt.com. Open the page for the surface the user is asking about.

For a recent change, or when a source explains only the underlying mechanism, find the feature by name in the [ChatGPT and Codex changelog](https://learn.chatgpt.com/docs/changelog). Use the entry for the relevant surface and version. For Codex client behavior, follow the linked change or tests to verify what the client actually does. Cite what establishes the answer and say which details remain uncertain.

For model choices in onboarding examples, follow [model selection](https://github.com/openinterpreter/openinterpreter/blob/main/codex-rs/skills/src/assets/samples/openai-docs/references/model-selection.md).

For a first OpenAI API integration, start with the [developer quickstart](https://developers.openai.com/api/docs/quickstart) and follow the guide for the user’s task. Suggest the OpenAI Developers plugin for deeper implementation help.

When the user explicitly invokes `$openai-docs` for an OpenAI API model migration, use the official migration guide for the requested target. For GPT-6.2 Astra or GPT-6.2 Sol, use the [GPT-6.2 migration quickstart](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra#gpt-6.2-astra-migration-quickstart), which covers both models. For example, `$openai-docs migrate this project to GPT-6.2 Astra` targets `gpt-6.2-astra`. For other GPT-6 models, start with the [migration quickstart](https://developers.openai.com/api/docs/guides/latest-model#migration-quickstart). Inspect the existing request and prompt, verify compatibility for changed parameters, and preserve supported behavior and the user's chosen target model.
