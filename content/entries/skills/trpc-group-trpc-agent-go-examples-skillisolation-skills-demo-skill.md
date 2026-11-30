---
slug: trpc-group-trpc-agent-go-examples-skillisolation-skills-demo-skill
name: demo-skill
tagline: A tiny skill used by the skill isolation example.
summary: If this body shows up in the coordinator's system prompt, it indicates
  a skill state leak across agents.
categories:
  - agent-frameworks
tags:
  - a2a
  - a2a-protocol
  - ag-ui
  - agent-framework
status: active
quality_percentile: 84
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: trpc-group/trpc-agent-go
  subpath: examples/skillisolation/skills/demo-skill
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 1949
  last_commit: 2026-11-30T10:59:58Z
  stars_delta_7d: 9
  stars_growth_pct: 0.5
  trending_score: 9.04
  velocity_source: snapshot_delta
  sparkline_4w:
    - 1915
    - 1931
    - 1940
    - 1949
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: trpc-group/trpc-agent-go
  path: examples/skillisolation/skills/demo-skill/SKILL.md
  branch: main
  fetched_at: 2026-11-30T11:20:50.239Z
  truncated: false
type: agent_skill
skill:
  skill_name: demo-skill
  description: A tiny skill used by the skill isolation example.
  folder_path: examples/skillisolation/skills/demo-skill
  extra_files: []
  pack_total_skills: 24
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: trpc-group-trpc-agent-go
---

This is a minimal skill.

If this body shows up in the coordinator's system prompt, it indicates a
skill state leak across agents.
