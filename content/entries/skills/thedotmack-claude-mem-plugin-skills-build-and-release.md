---
slug: thedotmack-claude-mem-plugin-skills-build-and-release
name: build-and-release
tagline: Fully automate building and releasing a coding task.
summary: 1. build 2. Merge the ready PR and continue from updated main. 3. release
categories:
  - databases-memory
tags:
  - ai-agents
  - ai-memory
  - anthropic
  - artificial-intelligence
status: active
quality_percentile: 67
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: thedotmack/claude-mem
  subpath: plugin/skills/build-and-release
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 122892
  last_commit: 2026-12-14T16:30:24Z
  stars_delta_7d: 806
  stars_growth_pct: 0.7
  trending_score: 811.32
  velocity_source: snapshot_delta
  sparkline_4w:
    - 119184
    - 120752
    - 122086
    - 122892
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: thedotmack/claude-mem
  path: plugin/skills/build-and-release/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:24.126Z
  truncated: false
type: agent_skill
skill:
  skill_name: build-and-release
  description: Fully automate building and releasing a coding task.
  folder_path: plugin/skills/build-and-release
  extra_files: []
  pack_total_skills: 17
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: thedotmack-claude-mem
---

# Build and Release
Deploy a subagent to fully automate a coding session as if it were typing in it itself.

Use these claude-mem skills in order:

1. `build`
2. Merge the ready PR and continue from updated main.
3. `release`

Task: $ARGUMENTS
