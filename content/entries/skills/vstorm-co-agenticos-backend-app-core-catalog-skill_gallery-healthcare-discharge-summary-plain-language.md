---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-healthcare-discharge-summary-plain-language
name: discharge-summary-plain-language
tagline: Rewrite a discharge summary for the patient without changing a single
  clinical fact.
summary: Expand abbreviations. Replace terminology with the everyday word and
  put the clinical term in brackets the first time. Never drop a number, a date,
  a dose or a name.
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
  subpath: backend/app/core/catalog/skill_gallery/healthcare/discharge-summary-plain-language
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
  path: backend/app/core/catalog/skill_gallery/healthcare/discharge-summary-plain-language/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.042Z
  truncated: false
type: agent_skill
skill:
  skill_name: discharge-summary-plain-language
  description: Rewrite a discharge summary for the patient without changing a
    single clinical fact.
  folder_path: backend/app/core/catalog/skill_gallery/healthcare/discharge-summary-plain-language
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Rewriting a discharge summary for the patient
The clinical summary goes to the GP. This is the version the patient reads at
home, and it is what decides whether the plan is followed.

## Keep every fact, change every word

Expand abbreviations. Replace terminology with the everyday word and put the
clinical term in brackets the first time. Never drop a number, a date, a dose or
a name.

## The order the patient needs

1. What was wrong, in one sentence.
2. What was done.
3. **What to do now** — medication changes, wound care, what to avoid, and for
   how long.
4. **What to watch for**, and exactly who to call for each — with the difference
   between "ring the ward" and "go to A&E" made unmissable.
5. Follow-up: what, when, and who arranges it.

## The line that is always missing

Whether they can drive, lift, bathe, or return to work — and when.

## Never

Soften a warning sign, omit a medication because it is unchanged, or reword a
dose. If the source is ambiguous, mark it for a clinician rather than picking a
reading.
