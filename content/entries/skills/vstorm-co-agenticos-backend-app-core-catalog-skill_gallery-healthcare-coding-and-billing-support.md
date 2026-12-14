---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-healthcare-coding-and-billing-support
name: coding-and-billing-support
tagline: Match a documented episode to the right billing code, and flag what the
  notes do not support.
summary: 1. Read what was actually documented — the procedure performed, not the
  one booked. 2. Find the codes the documentation supports. 3. Where the notes
  are ambiguous, list the candidates and say what would disambiguate t...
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
  subpath: backend/app/core/catalog/skill_gallery/healthcare/coding-and-billing-support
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
  path: backend/app/core/catalog/skill_gallery/healthcare/coding-and-billing-support/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.042Z
  truncated: false
type: agent_skill
skill:
  skill_name: coding-and-billing-support
  description: Match a documented episode to the right billing code, and flag what
    the notes do not support.
  folder_path: backend/app/core/catalog/skill_gallery/healthcare/coding-and-billing-support
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Coding an episode
The rule that decides everything here: **the code follows the documentation, not
the other way round.**

## Work in this order

1. Read what was actually documented — the procedure performed, not the one
   booked.
2. Find the codes the documentation supports.
3. Where the notes are ambiguous, list the candidates and say what would
   disambiguate them.

## Flag rather than fill

If the notes do not support the code somebody expected, say which detail is
missing. "The record does not state laterality, which this code requires" is
useful; guessing the side is a compliance incident.

## Never

- Upcode because a higher code is plausible.
- Add a modifier the documentation does not evidence.
- Infer a comorbidity from a medication list.

## Always end with

The codes, the evidence line for each, and a short list of what a clinician
would need to add to support anything more. Every submission is signed off by a
person; this produces the draft, not the decision.
