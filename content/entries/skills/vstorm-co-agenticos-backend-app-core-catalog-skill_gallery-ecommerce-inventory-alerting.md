---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-ecommerce-inventory-alerting
name: inventory-alerting
tagline: Turn stock levels into a small number of decisions with a lead time attached.
summary: Units remaining divided by recent daily rate, then compared with the
  supplier's lead time. Forty units with a fourteen-day lead time and a
  six-a-day rate is urgent; four hundred of something that sells once a week
  is...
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
  subpath: backend/app/core/catalog/skill_gallery/ecommerce/inventory-alerting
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
  path: backend/app/core/catalog/skill_gallery/ecommerce/inventory-alerting/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.041Z
  truncated: false
type: agent_skill
skill:
  skill_name: inventory-alerting
  description: Turn stock levels into a small number of decisions with a lead time attached.
  folder_path: backend/app/core/catalog/skill_gallery/ecommerce/inventory-alerting
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Alerting on stock
A list of low items is not an alert. A decision with a date is.

## Rank by days of cover, not by units

Units remaining divided by recent daily rate, then compared with the supplier's
lead time. Forty units with a fourteen-day lead time and a six-a-day rate is
urgent; four hundred of something that sells once a week is not.

## Three buckets

**Order today** — cover is below lead time. **Order this week** — cover is below
lead time plus safety. **Watch** — trending toward the line.

## Say what to order

Quantity, based on the rate and the lead time, and the minimum order quantity if
there is one. An alert that leaves the buyer to do the arithmetic gets deferred.

## Flag separately

Anything with a promotion or a seasonal peak inside the lead-time window, where
the recent rate is the wrong basis.

## Never

Alert on every low item, or use a fixed unit threshold across products that sell
at completely different rates.
