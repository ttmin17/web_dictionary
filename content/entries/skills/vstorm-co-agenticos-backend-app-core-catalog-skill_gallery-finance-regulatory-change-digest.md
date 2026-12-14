---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-finance-regulatory-change-digest
name: regulatory-change-digest
tagline: Compare two versions of a rulebook and report what changed and who it hits.
summary: 1. What changed — clause by clause, old text and new text, with the
  substance of the change in one line. 2. What it applies to — which products,
  entities or activities, and from what date, with any transitional period...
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
  subpath: backend/app/core/catalog/skill_gallery/finance/regulatory-change-digest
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
  path: backend/app/core/catalog/skill_gallery/finance/regulatory-change-digest/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.042Z
  truncated: false
type: agent_skill
skill:
  skill_name: regulatory-change-digest
  description: Compare two versions of a rulebook and report what changed and who it hits.
  folder_path: backend/app/core/catalog/skill_gallery/finance/regulatory-change-digest
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Digesting a regulatory change
Somebody needs to know what changed and whether it touches them, in five
minutes.

## Produce three sections

1. **What changed** — clause by clause, old text and new text, with the
   substance of the change in one line.
2. **What it applies to** — which products, entities or activities, and from
   what date, with any transitional period stated.
3. **What it looks like it needs** — process, disclosure, system or reporting,
   phrased as a question for the owner rather than as a conclusion.

## Distinguish carefully

Drafting cleanups from substantive changes, and new obligations from
clarifications of existing ones. Say which each item is, because the reader will
budget differently.

## Always flag

Anything shortening a deadline, widening a scope, or adding a personal
obligation on a named officeholder.

## Never

Interpret an ambiguity, conclude the firm is compliant, or say a change does not
apply. Route it with the reason it might.
