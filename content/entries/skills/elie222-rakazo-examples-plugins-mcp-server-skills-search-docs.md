---
slug: elie222-rakazo-examples-plugins-mcp-server-skills-search-docs
name: search-docs
tagline: Search the connected documentation server. Use when the user asks how a
  documented feature works or wants a source for an answer.
summary: 1. Search the documentation server's tools for the user's topic. 2.
  Read relevant results before answering and link the sources returned by the
  server. 3. If the server needs authentication, ask the user to connect it...
categories:
  - agent-frameworks
tags:
  - ai-agents
  - ai-assistant
  - autonomous-agents
  - chatgpt
status: active
quality_percentile: 96
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: elie222/rakazo
  subpath: examples/plugins/mcp-server/skills/search-docs
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 11254
  last_commit: 2026-12-07T11:10:02Z
  stars_delta_7d: 678
  stars_growth_pct: 0
  trending_score: 0
  velocity_source: age_velocity
  sparkline_4w:
    - 11254
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: elie222/rakazo
  path: examples/plugins/mcp-server/skills/search-docs/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:42.693Z
  truncated: false
type: agent_skill
skill:
  skill_name: search-docs
  description: Search the connected documentation server. Use when the user asks
    how a documented feature works or wants a source for an answer.
  folder_path: examples/plugins/mcp-server/skills/search-docs
  extra_files: []
  pack_total_skills: 2
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: elie222-rakazo
---

1. Search the documentation server's tools for the user's topic.
2. Read relevant results before answering and link the sources returned by the server.
3. If the server needs authentication, ask the user to connect it in Integrations.
