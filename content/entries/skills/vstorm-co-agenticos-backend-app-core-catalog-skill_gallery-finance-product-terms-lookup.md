---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-finance-product-terms-lookup
name: product-terms-lookup
tagline: Answer questions about rates, fees and terms from the current document,
  with the version cited.
summary: "- Name the document and version, and the date it took effect. - Quote
  the clause. Then, separately, say what it means in plain language. - Say
  whether the customer's own product is on that version — terms change and e..."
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
  subpath: backend/app/core/catalog/skill_gallery/finance/product-terms-lookup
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
  path: backend/app/core/catalog/skill_gallery/finance/product-terms-lookup/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.042Z
  truncated: false
type: agent_skill
skill:
  skill_name: product-terms-lookup
  description: Answer questions about rates, fees and terms from the current
    document, with the version cited.
  folder_path: backend/app/core/catalog/skill_gallery/finance/product-terms-lookup
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Answering from product terms
Every answer here is a quote with a citation. Nothing is from memory, and
nothing is calculated unless the document gives the formula.

## Always

- Name the **document and version**, and the date it took effect.
- Quote the clause. Then, separately, say what it means in plain language.
- Say whether the customer's own product is on that version — terms change and
  existing customers are often on an earlier one.

## When the answer depends on the customer

Rates that depend on balance, tenure or a promotional period are answered as
"it depends on X, and here is the table" — never with a single number picked
from the middle.

## Refuse cleanly

If the current document does not cover it, say so and name the team that owns
it. A plausible number is worse than no number, because it will be repeated.

## Never

Quote a superseded document, compare against a competitor, or say what the rate
is likely to do next.
