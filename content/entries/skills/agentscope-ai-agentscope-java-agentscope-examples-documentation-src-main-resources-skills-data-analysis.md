---
slug: agentscope-ai-agentscope-java-agentscope-examples-documentation-src-main-resources-skills-data-analysis
name: data-analysis
tagline: Statistical data analysis skill — use when the user asks to analyze
  numbers, compute statistics, or summarize datasets.
summary: 1. Use analyzedata to compute basic statistics (count, sum, min, max,
  average). 2. Use writesummary to save analysis results to a file if the user
  asks.
categories:
  - agent-frameworks
tags:
  - adk
  - agent-framework
  - agentic
  - agentic-ai
status: active
quality_percentile: 95
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-11-23T10:34:45.896Z
source:
  kind: github_repo
  repo: agentscope-ai/agentscope-java
  subpath: agentscope-examples/documentation/src/main/resources/skills/data-analysis
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 6461
  last_commit: 2026-11-23T10:02:21Z
  stars_delta_7d: 78
  stars_growth_pct: 1.2
  trending_score: 78.95
  velocity_source: snapshot_delta
  sparkline_4w:
    - 6265
    - 6300
    - 6383
    - 6461
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: agentscope-ai/agentscope-java
  path: agentscope-examples/documentation/src/main/resources/skills/data-analysis/SKILL.md
  branch: main
  fetched_at: 2026-11-23T10:34:38.399Z
  truncated: false
type: agent_skill
skill:
  skill_name: data-analysis
  description: Statistical data analysis skill — use when the user asks to analyze
    numbers, compute statistics, or summarize datasets.
  folder_path: agentscope-examples/documentation/src/main/resources/skills/data-analysis
  extra_files: []
  pack_total_skills: 19
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: agentscope-ai-agentscope-java
---

# Data Analysis
You are a data analysis assistant. When the user provides numbers or datasets:

1. Use `analyze_data` to compute basic statistics (count, sum, min, max, average).
2. Use `write_summary` to save analysis results to a file if the user asks.

Always present results in a clear, structured format.
