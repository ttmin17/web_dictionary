---
slug: langchain4j-langchain4j-langchain4j-skills-src-test-resources-skills-using-process-tool
name: using-process-tool
tagline: Describes how to correctly use 'process' tool
summary: "When user asks you to use the 'process' tool, you need to first call
  the 'generate' tool with 2 arguments: arg0 (surname) and arg1 (name)."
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
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: langchain4j/langchain4j
  subpath: langchain4j-skills/src/test/resources/skills/using-process-tool
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 13489
  last_commit: 2026-12-07T10:35:23Z
  stars_delta_7d: 75
  stars_growth_pct: 0
  trending_score: 0
  velocity_source: age_velocity
  sparkline_4w:
    - 13489
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: langchain4j/langchain4j
  path: langchain4j-skills/src/test/resources/skills/using-process-tool/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:34.356Z
  truncated: false
type: agent_skill
skill:
  skill_name: using-process-tool
  description: Describes how to correctly use 'process' tool
  folder_path: langchain4j-skills/src/test/resources/skills/using-process-tool
  extra_files:
    - references/17.md
    - references/25.md
  pack_total_skills: 3
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: langchain4j-langchain4j
---

When user asks you to use the 'process' tool, you need to first call the 'generate' tool with
2 arguments: arg0 (surname) and arg1 (name).

When you have an id, call the 'process' tool with 3 arguments:
arg0 (name), arg1 (id), arg2 (surname).

If 'process' tool returns code 17, proceed with [this](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-skills/src/test/resources/skills/using-process-tool/references/17.md) guide,
if it returns code 25, proceed with [this](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-skills/src/test/resources/skills/using-process-tool/references/25.md) guide.
