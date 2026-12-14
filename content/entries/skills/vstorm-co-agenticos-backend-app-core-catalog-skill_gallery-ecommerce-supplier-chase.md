---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-ecommerce-supplier-chase
name: supplier-chase
tagline: Detect a late purchase order, chase it with the right ask, and escalate
  on a schedule.
summary: '"What date will this ship, and what quantity?" Not a status. A date
  and a number can be planned around; an update cannot.'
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
  subpath: backend/app/core/catalog/skill_gallery/ecommerce/supplier-chase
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
  path: backend/app/core/catalog/skill_gallery/ecommerce/supplier-chase/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.041Z
  truncated: false
type: agent_skill
skill:
  skill_name: supplier-chase
  description: Detect a late purchase order, chase it with the right ask, and
    escalate on a schedule.
  folder_path: backend/app/core/catalog/skill_gallery/ecommerce/supplier-chase
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Chasing a supplier
A chase that says "any update?" gets an answer that says "we're looking into
it". Ask for a commitment.

## Every chase carries

PO number · what was ordered and how many · the date promised · how many days
late it is now · what it is blocking, in customer orders rather than internally.

## Ask one question

**"What date will this ship, and what quantity?"** Not a status. A date and a
number can be planned around; an update cannot.

## Escalate on a clock, not on feeling

Day 1 late: the buyer contact. Day 3: their manager, with the original request
attached. Day 7: sourcing, with the customer impact quantified. Say at each step
what the next step will be and when.

## Always ask the second question

**"Is any of it available now?"** A partial shipment usually clears the urgent
orders and nobody offers it unprompted.

## Never

Accept "next week" without a date, or promise a customer a date the supplier has
not committed to in writing.
