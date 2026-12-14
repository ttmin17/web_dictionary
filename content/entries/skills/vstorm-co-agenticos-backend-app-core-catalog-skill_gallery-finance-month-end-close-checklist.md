---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-finance-month-end-close-checklist
name: month-end-close-checklist
tagline: Drive a close through its dependencies and report what is blocking it.
summary: Say which outstanding item is holding up the most downstream work, not
  simply how many remain. Nine trivial items and one blocking reconciliation is
  not "90% done".
categories:
  - productivity-ops
tags:
  - agentic-ai
  - agentic-os
  - agents
  - ai-agents
status: active
quality_percentile: 81
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: vstorm-co/agenticos
  subpath: backend/app/core/catalog/skill_gallery/finance/month-end-close-checklist
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 1030
  last_commit: 2026-12-14T16:41:47Z
  stars_delta_7d: 44
  stars_growth_pct: 4.5
  trending_score: 45.96
  velocity_source: snapshot_delta
  sparkline_4w:
    - 941
    - 986
    - 1030
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: vstorm-co/agenticos
  path: backend/app/core/catalog/skill_gallery/finance/month-end-close-checklist/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.041Z
  truncated: false
type: agent_skill
skill:
  skill_name: month-end-close-checklist
  description: Drive a close through its dependencies and report what is blocking it.
  folder_path: backend/app/core/catalog/skill_gallery/finance/month-end-close-checklist
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Running the month-end close
The close is a dependency graph, not a list. The status somebody wants is
"what is blocking us", not "what is done".

## Track four states

Not started · in progress · **blocked, with the blocker named** · complete and
reviewed. A task is never complete without its review.

## Report the critical path

Say which outstanding item is holding up the most downstream work, not simply
how many remain. Nine trivial items and one blocking reconciliation is not
"90% done".

## Flag on sight

A reconciliation with a difference above the threshold · an accrual carried
forward unchanged for a third month · a manual journal with no supporting
document · anything posted after the cut-off.

## Always finish with

A short list of what to fix before next close, so the same blocker does not
recur. That list is the only part of the close that compounds.

## Never

Mark a task complete on somebody's behalf, or propose a journal to make a
reconciliation balance.
