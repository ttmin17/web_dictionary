---
slug: codewhale-hq-codewhale-crates-skills-assets-skills-batch
name: batch
tagline: Break a large, parallelizable goal into bounded work units, coordinate
  existing agent/worktree machinery, integrate, and verify. Explicit-only.
summary: Break a large, parallelizable goal into bounded work units, coordinate
  existing agent/worktree machinery, integrate, and verify. Explicit-only.
categories:
  - agent-frameworks
tags:
  - agent-client-protocol
  - agent-orchestration
  - ai-agent
  - ai-coding
status: active
quality_percentile: 85
selection_reason: quality_percentile
first_seen: 2026-11-02
last_updated: 2026-11-23T10:34:45.896Z
source:
  kind: github_repo
  repo: codewhale-hq/Codewhale
  subpath: crates/skills/assets/skills/batch
  official_vendor: false
  license: MIT
signals:
  stars: 41194
  last_commit: 2026-11-23T10:12:37Z
  stars_delta_7d: 14
  stars_growth_pct: 0
  trending_score: 14
  velocity_source: snapshot_delta
  sparkline_4w:
    - 41158
    - 41160
    - 41180
    - 41194
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: codewhale-hq/Codewhale
  path: crates/skills/assets/skills/batch/SKILL.md
  branch: main
  fetched_at: 2026-11-23T10:33:54.541Z
  truncated: false
type: agent_skill
skill:
  skill_name: batch
  description: Break a large, parallelizable goal into bounded work units,
    coordinate existing agent/worktree machinery, integrate, and verify.
    Explicit-only.
  folder_path: crates/skills/assets/skills/batch
  extra_files: []
  pack_total_skills: 22
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: codewhale-hq-codewhale
---

# Batch
## Invocation
Explicit-only. Do not start from ambient wording alone.

## When to use
Use for large parallelizable goals that need coordinated sub-work.

## Non-goals
- Do not invent a second orchestration engine; reuse delegate/fleet.
- Do not publish or deploy as part of batching.

## Workflow
1. Partition into bounded units.
2. Run units with existing agent/worktree tools.
3. Integrate results and verify.
