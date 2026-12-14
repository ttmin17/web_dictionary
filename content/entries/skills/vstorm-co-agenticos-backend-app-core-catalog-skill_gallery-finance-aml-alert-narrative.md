---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-finance-aml-alert-narrative
name: aml-alert-narrative
tagline: Write the factual narrative behind a monitoring alert for an analyst to
  decide on.
summary: '"Six transfers of 9,800 over eight days to three new counterparties"
  is the narrative. "Structuring" is a conclusion, and writing it changes what
  the file means.'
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
  subpath: backend/app/core/catalog/skill_gallery/finance/aml-alert-narrative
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
  path: backend/app/core/catalog/skill_gallery/finance/aml-alert-narrative/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.041Z
  truncated: false
type: agent_skill
skill:
  skill_name: aml-alert-narrative
  description: Write the factual narrative behind a monitoring alert for an
    analyst to decide on.
  folder_path: backend/app/core/catalog/skill_gallery/finance/aml-alert-narrative
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Writing an alert narrative
The analyst needs the facts assembled, in order, with nothing characterised.

## The structure

What the rule fired on, in plain language · the transactions that triggered it,
with dates, amounts, counterparties and channels · what the customer's expected
activity is, from onboarding · how the observed activity differs · what the
customer has said about it, if anything · prior alerts on this customer and how
they were closed.

## Neutral language, throughout

"Six transfers of 9,800 over eight days to three new counterparties" is the
narrative. "Structuring" is a conclusion, and writing it changes what the file
means.

## Always include

The negative findings — the checks made that found nothing. An analyst needs to
know what has already been looked at.

## Never

Reach a conclusion, recommend a filing, use typology names as descriptions, or
tell the customer that any of this is happening.
