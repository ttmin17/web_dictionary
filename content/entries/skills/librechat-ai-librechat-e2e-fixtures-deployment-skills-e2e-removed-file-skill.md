---
slug: librechat-ai-librechat-e2e-fixtures-deployment-skills-e2e-removed-file-skill
name: e2e-removed-file-skill
tagline: Use this deployment skill to verify priming survives a bundled file
  removed at runtime.
summary: Use this deployment skill to verify priming survives a bundled file
  removed at runtime.
categories:
  - agent-frameworks
tags:
  - agentic-ai
  - ai-agents
  - anthropic
  - artificial-intelligence
status: active
quality_percentile: 97
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: LibreChat-AI/LibreChat
  subpath: e2e/fixtures/deployment-skills/e2e-removed-file-skill
  official_vendor: false
  license: MIT
signals:
  stars: 48213
  last_commit: 2026-12-14T16:58:41Z
  stars_delta_7d: 298
  stars_growth_pct: 0.6
  trending_score: 299.85
  velocity_source: snapshot_delta
  sparkline_4w:
    - 47915
    - 48213
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: LibreChat-AI/LibreChat
  path: e2e/fixtures/deployment-skills/e2e-removed-file-skill/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:02.170Z
  truncated: false
type: agent_skill
skill:
  skill_name: e2e-removed-file-skill
  description: Use this deployment skill to verify priming survives a bundled file
    removed at runtime.
  folder_path: e2e/fixtures/deployment-skills/e2e-removed-file-skill
  extra_files:
    - a-first.txt
    - b-removed.txt
    - z-last.txt
  pack_total_skills: 2
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: librechat-ai-librechat
---

# e2e-removed-file-skill
Bundled files sort around the one the scenario removes while the server is running.
