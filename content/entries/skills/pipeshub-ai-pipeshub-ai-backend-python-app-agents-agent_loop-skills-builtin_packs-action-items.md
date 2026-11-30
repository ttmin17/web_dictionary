---
slug: pipeshub-ai-pipeshub-ai-backend-python-app-agents-agent_loop-skills-builtin_packs-action-items
name: action-items
tagline: List the action items in this conversation or in a source you name,
  with owners and due dates.
summary: List the action items as a table with the columns Task, Owner and Due.
  Use "Unassigned" or "No date" where the source does not say. If a source
  follows, read it from my knowledge sources and cite it; otherwise use thi...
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
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: pipeshub-ai/pipeshub-ai
  subpath: backend/python/app/agents/agent_loop/skills/builtin_packs/action-items
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 4170
  last_commit: 2026-11-30T11:15:01Z
  stars_delta_7d: 23
  stars_growth_pct: 0.6
  trending_score: 23.13
  rank_current: 117
  rank_delta: -3
  velocity_source: snapshot_delta
  sparkline_4w:
    - 4057
    - 4124
    - 4147
    - 4170
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: pipeshub-ai/pipeshub-ai
  path: backend/python/app/agents/agent_loop/skills/builtin_packs/action-items/SKILL.md
  branch: main
  fetched_at: 2026-11-30T11:20:30.589Z
  truncated: false
type: agent_skill
skill:
  skill_name: action-items
  description: List the action items in this conversation or in a source you name,
    with owners and due dates.
  folder_path: backend/python/app/agents/agent_loop/skills/builtin_packs/action-items
  extra_files: []
  pack_total_skills: 11
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: pipeshub-ai-pipeshub-ai
---

List the action items as a table with the columns Task, Owner and Due. Use "Unassigned" or "No date" where the source does not say. If a source follows, read it from my knowledge sources and cite it; otherwise use this conversation. Do not invent owners or dates.
