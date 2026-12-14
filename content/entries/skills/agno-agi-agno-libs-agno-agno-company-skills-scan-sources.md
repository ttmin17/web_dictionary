---
slug: agno-agi-agno-libs-agno-agno-company-skills-scan-sources
name: scan-sources
tagline: Scan a Goal's configured Sources and collect evidence for the Routine.
summary: Call listgoalsources for the Goal named in the run. Follow pagination
  to get the full list. For each Source marked readable, call readgoalsource
  without a path to get its index. Skip checkout-only Git URLs, which have...
categories:
  - coding-agents
tags:
  - agents
  - ai-agents
  - developer-tools
  - python
status: active
quality_percentile: 65
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: agno-agi/agno
  subpath: libs/agno/agno/company/skills/scan-sources
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 43502
  last_commit: 2026-12-14T15:42:40Z
  stars_delta_7d: 84
  stars_growth_pct: 0.2
  trending_score: 84.16
  velocity_source: snapshot_delta
  sparkline_4w:
    - 43269
    - 43340
    - 43418
    - 43502
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: agno-agi/agno
  path: libs/agno/agno/company/skills/scan-sources/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:06.586Z
  truncated: false
type: agent_skill
skill:
  skill_name: scan-sources
  description: Scan a Goal's configured Sources and collect evidence for the Routine.
  folder_path: libs/agno/agno/company/skills/scan-sources
  extra_files: []
  pack_total_skills: 10
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: agno-agi-agno
---

Call list_goal_sources for the Goal named in the run. Follow pagination to get the
full list. For each Source marked readable, call read_goal_source without a path to get its
index. Skip checkout-only Git URLs, which have readable=false.
Use pattern to narrow the search when appropriate and next_offset to continue.
Use the Routine's instructions to decide which documents deserve a closer look.

Pass a returned path to read_goal_source to read the document before drawing conclusions.
For a long document, continue with next_content_offset and check that the full-document
content_hash stays the same across fragments. If it changes, reread the document.

Keep the Source ID, path, evidence link and observed content_hash for each document
you rely on. If a read corrects the Source ID, use the returned ID.

If a Source or document is unavailable, record which one was skipped and why.
Continue with the remaining Sources and disclose gaps in the result.
