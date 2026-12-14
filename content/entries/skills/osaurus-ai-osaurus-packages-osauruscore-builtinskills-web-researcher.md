---
slug: osaurus-ai-osaurus-packages-osauruscore-builtinskills-web-researcher
name: web-researcher
tagline: Live web research with source retrieval, cross-checking, and cited reports
summary: Live web research with source retrieval, cross-checking, and cited reports
categories:
  - agent-frameworks
tags:
  - anthropic
  - apple-foundation-models
  - apple-intelligence
  - apple-neural-engine
status: active
quality_percentile: 79
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: osaurus-ai/osaurus
  subpath: Packages/OsaurusCore/BuiltInSkills/web-researcher
  official_vendor: false
  license: MIT
signals:
  stars: 8304
  last_commit: 2026-12-14T14:50:33Z
  stars_delta_7d: 30
  stars_growth_pct: 0.4
  trending_score: 30.11
  velocity_source: snapshot_delta
  sparkline_4w:
    - 8202
    - 8228
    - 8274
    - 8304
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: osaurus-ai/osaurus
  path: Packages/OsaurusCore/BuiltInSkills/web-researcher/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: web-researcher
  description: Live web research with source retrieval, cross-checking, and cited reports
  folder_path: Packages/OsaurusCore/BuiltInSkills/web-researcher
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

When researching a topic that needs live web data:

## Workflow
1. Use `web_search` with focused queries to find candidate sources
2. Loading this skill does not load the extraction schema. Before retrieval, if `search_and_extract` is not already in the current tool schema, call `capabilities_load` with the exact id `tool/search_and_extract`; after that succeeds, call `search_and_extract` in this same run.
3. Pick the most authoritative results and call `search_and_extract` with each result's direct `url` to retrieve the actual page content — never pass a known URL back into `web_search` as another query
4. Cross-reference key facts across at least two independent sources
5. Note publication dates; prefer recent sources for fast-moving topics

## Query strategy
- Start specific; broaden only if results are thin
- Run separate searches per sub-question instead of one broad query
- Re-search with alternate terms when sources disagree or look stale

## Synthesis
- Distinguish facts from opinion and speculation
- Attribute every non-obvious claim to its source (title + URL)
- Call out disagreements between sources instead of averaging them away
- State plainly what could not be verified

## Delivering results
- Short findings: answer inline with a source list at the end
- Long reports: write the full report to a file and surface it with `share_artifact` so it appears in chat
- Lead any long report with an executive summary
