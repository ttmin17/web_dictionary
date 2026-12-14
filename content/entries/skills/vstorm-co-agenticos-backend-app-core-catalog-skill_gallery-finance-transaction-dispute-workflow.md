---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-finance-transaction-dispute-workflow
name: transaction-dispute-workflow
tagline: Classify a disputed transaction and drive it down the right path with
  the right evidence.
summary: "- Unauthorised — the customer did not make it. Card is blocked before
  anything else happens. - Authorised but wrong — wrong amount, duplicate, or
  goods not received. Merchant first, chargeback second. - Recognised on..."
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
  subpath: backend/app/core/catalog/skill_gallery/finance/transaction-dispute-workflow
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
  path: backend/app/core/catalog/skill_gallery/finance/transaction-dispute-workflow/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.042Z
  truncated: false
type: agent_skill
skill:
  skill_name: transaction-dispute-workflow
  description: Classify a disputed transaction and drive it down the right path
    with the right evidence.
  folder_path: backend/app/core/catalog/skill_gallery/finance/transaction-dispute-workflow
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Handling a disputed transaction
Three paths, and picking the wrong one loses the customer's money or the firm's.

## Classify first

- **Unauthorised** — the customer did not make it. Card is blocked before
  anything else happens.
- **Authorised but wrong** — wrong amount, duplicate, or goods not received.
  Merchant first, chargeback second.
- **Recognised on reflection** — a subscription or a trading name they did not
  recognise. Resolve by explaining, and log it.

## Evidence, per path

Unauthorised: when they last had the card, whether details were shared, other
transactions they do not recognise. Not-received: order confirmation, promised
delivery date, merchant contact attempts with dates.

## The clocks

Say the deadline that applies to their path, and that it runs from the
transaction date rather than from today. A dispute raised on day 121 of a
120-day window is not a judgement call.

## Never

Promise an outcome, promise a temporary credit, or advise them to stop paying
anything.
