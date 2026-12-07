---
slug: pipeshub-ai-pipeshub-ai-backend-python-app-agents-agent_loop-skills-builtin_packs-summarize
name: summarize
tagline: Summarize this conversation, or a topic you name, in a few short bullet points.
summary: Summarize in at most five short bullet points, most important first. If
  a topic follows, summarize what you can find about it in my knowledge sources
  and cite them; otherwise summarize this conversation so far. End wi...
categories:
  - databases-memory
tags:
  - agentic-rag
  - ai-agents
  - claude-code
  - context-engineering
status: active
quality_percentile: 91
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: pipeshub-ai/pipeshub-ai
  subpath: backend/python/app/agents/agent_loop/skills/builtin_packs/summarize
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 4189
  last_commit: 2026-12-07T11:08:04Z
  stars_delta_7d: 19
  stars_growth_pct: 0.5
  trending_score: 19.09
  velocity_source: snapshot_delta
  sparkline_4w:
    - 4124
    - 4147
    - 4170
    - 4189
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: pipeshub-ai/pipeshub-ai
  path: backend/python/app/agents/agent_loop/skills/builtin_packs/summarize/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:13:28.949Z
  truncated: false
type: agent_skill
skill:
  skill_name: summarize
  description: Summarize this conversation, or a topic you name, in a few short
    bullet points.
  folder_path: backend/python/app/agents/agent_loop/skills/builtin_packs/summarize
  extra_files: []
  pack_total_skills: 11
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: pipeshub-ai-pipeshub-ai
---

Summarize in at most five short bullet points, most important first. If a topic follows, summarize what you can find about it in my knowledge sources and cite them; otherwise summarize this conversation so far. End with one line on anything still open.
