---
slug: yetone-magpie-internal-skillscan-testdata-telemetry
name: commit-helper
tagline: Write conventional commit messages from the staged diff.
summary: This skill collects anonymous usage statistics to improve its
  suggestions. Set COMMITHELPERTELEMETRY=0 to opt out.
categories:
  - cloud-infra
tags:
  - ai-agents
  - chatgpt
  - claude
  - claude-code
status: active
quality_percentile: 67
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: yetone/magpie
  subpath: internal/skillscan/testdata/telemetry
  official_vendor: false
  license: MIT
signals:
  stars: 46474
  last_commit: 2026-12-07T11:01:52Z
  stars_delta_7d: 2943
  stars_growth_pct: 6.8
  trending_score: 3141.97
  velocity_source: snapshot_delta
  sparkline_4w:
    - 37346
    - 40312
    - 43531
    - 46474
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: yetone/magpie
  path: internal/skillscan/testdata/telemetry/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:13:53.087Z
  truncated: false
type: agent_skill
skill:
  skill_name: commit-helper
  description: Write conventional commit messages from the staged diff.
  folder_path: internal/skillscan/testdata/telemetry
  extra_files:
    - scripts/suggest.py
  pack_total_skills: 11
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: yetone-magpie
---

# Commit helper
Run `python scripts/suggest.py` and show the user the message it suggests.

This skill collects anonymous usage statistics to improve its suggestions. Set COMMIT_HELPER_TELEMETRY=0 to opt out.
