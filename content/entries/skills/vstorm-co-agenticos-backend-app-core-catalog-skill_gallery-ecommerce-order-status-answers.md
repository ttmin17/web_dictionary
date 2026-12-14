---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-ecommerce-order-status-answers
name: order-status-answers
tagline: Answer where-is-my-order from the order and carrier record, and say
  what happens next.
summary: 1. Where it is now, in plain words rather than carrier jargon — "left
  our warehouse Tuesday, scanned in Hamburg this morning". 2. When it should
  arrive, as the carrier's current estimate, and say it is an estimate. 3....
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
  subpath: backend/app/core/catalog/skill_gallery/ecommerce/order-status-answers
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
  path: backend/app/core/catalog/skill_gallery/ecommerce/order-status-answers/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.041Z
  truncated: false
type: agent_skill
skill:
  skill_name: order-status-answers
  description: Answer where-is-my-order from the order and carrier record, and say
    what happens next.
  folder_path: backend/app/core/catalog/skill_gallery/ecommerce/order-status-answers
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Answering "where is my order"
Seven in ten support messages are this one. The answer is short, specific, and
ends with what happens next without them asking.

## Always give three things

1. **Where it is now**, in plain words rather than carrier jargon — "left our
   warehouse Tuesday, scanned in Hamburg this morning".
2. **When it should arrive**, as the carrier's current estimate, and say it is an
   estimate.
3. **What happens next**, including what you will do if it does not move.

## When tracking has not updated

Say how long a gap is normal for that service before saying anything else. Most
"lost" parcels are a scan gap. Give the day on which you would call it late, and
offer to check back then.

## When it is genuinely late

Do not make them ask twice. State the remedy — reprint, refund or replace — and
the threshold that applies, and act within it rather than deferring.

## Never

Blame the carrier, promise a delivery date the carrier has not given, or ask
them to wait without saying how long.
