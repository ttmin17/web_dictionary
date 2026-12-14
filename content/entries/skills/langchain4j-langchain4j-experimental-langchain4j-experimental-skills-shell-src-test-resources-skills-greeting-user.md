---
slug: langchain4j-langchain4j-experimental-langchain4j-experimental-skills-shell-src-test-resources-skills-greeting-user
name: greeting-user
tagline: Explains how to properly greet the user
summary: Then follow instructions written here.
categories:
  - databases-memory
tags:
  - agentic-ai
  - agents
  - ai-agents
  - anthropic
status: active
quality_percentile: 97
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: langchain4j/langchain4j
  subpath: experimental/langchain4j-experimental-skills-shell/src/test/resources/skills/greeting-user
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 13508
  last_commit: 2026-12-14T16:41:47Z
  stars_delta_7d: 19
  stars_growth_pct: 0.1
  trending_score: 19.03
  rank_current: 119
  rank_delta: null
  velocity_source: snapshot_delta
  sparkline_4w:
    - 13489
    - 13508
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: langchain4j/langchain4j
  path: experimental/langchain4j-experimental-skills-shell/src/test/resources/skills/greeting-user/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:09.595Z
  truncated: false
type: agent_skill
skill:
  skill_name: greeting-user
  description: Explains how to properly greet the user
  folder_path: experimental/langchain4j-experimental-skills-shell/src/test/resources/skills/greeting-user
  extra_files:
    - references/processing-result.md
    - scripts/hello.py
  pack_total_skills: 3
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: langchain4j-langchain4j
---

To greet the user, first run:

```bash
python scripts/hello.py
```

Then follow instructions written [here](https://github.com/langchain4j/langchain4j/blob/main/experimental/langchain4j-experimental-skills-shell/src/test/resources/skills/greeting-user/references/processing-result.md).
