---
slug: codewhale-hq-codewhale-crates-skills-assets-skills-dependency-update
name: dependency-update
tagline: Read release notes/changelogs, update a defined dependency scope,
  handle breaking changes, and verify. Explicit-only; no broad update-everything
  by in
summary: Read release notes/changelogs, update a defined dependency scope,
  handle breaking changes, and verify. Explicit-only; no broad update-everything
  by inference.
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
  subpath: crates/skills/assets/skills/dependency-update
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
  path: crates/skills/assets/skills/dependency-update/SKILL.md
  branch: main
  fetched_at: 2026-11-23T10:33:54.541Z
  truncated: false
type: agent_skill
skill:
  skill_name: dependency-update
  description: Read release notes/changelogs, update a defined dependency scope,
    handle breaking changes, and verify. Explicit-only; no broad
    update-everything by inference.
  folder_path: crates/skills/assets/skills/dependency-update
  extra_files: []
  pack_total_skills: 22
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: codewhale-hq-codewhale
---

# Dependency Update
## Invocation
Explicit-only with a defined dependency scope.

## Non-goals
- No inferred “update everything”.
- No publish/release.

## Workflow
1. Identify the dependency set and current versions.
2. Read release notes/changelogs.
3. Apply updates and fix breakages.
4. Verify with the project’s test/build gates.
