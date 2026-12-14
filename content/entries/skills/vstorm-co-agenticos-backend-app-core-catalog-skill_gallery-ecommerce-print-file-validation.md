---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-ecommerce-print-file-validation
name: print-file-validation
tagline: Check an artwork file against the press requirements and say exactly
  what to fix.
summary: "- Resolution at final size — report the effective DPI, not the pixel
  count. - Colour mode and profile. - Bleed and safe area — how many millimetres
  present against required. - Fonts — outlined or embedded. - Transpare..."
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
  subpath: backend/app/core/catalog/skill_gallery/ecommerce/print-file-validation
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
  path: backend/app/core/catalog/skill_gallery/ecommerce/print-file-validation/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.041Z
  truncated: false
type: agent_skill
skill:
  skill_name: print-file-validation
  description: Check an artwork file against the press requirements and say
    exactly what to fix.
  folder_path: backend/app/core/catalog/skill_gallery/ecommerce/print-file-validation
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Validating artwork for print
A rejection that says "file not suitable" produces another bad file. Say the
number and the target.

## Check, in this order

- **Resolution** at final size — report the effective DPI, not the pixel count.
- **Colour mode** and profile.
- **Bleed and safe area** — how many millimetres present against required.
- **Fonts** — outlined or embedded.
- **Transparency and overprint** where the press cannot hold them.
- **Dimensions and orientation** against the ordered product.

## Report like this

> Requires 300 dpi at 40 × 50 cm. Supplied file is 96 dpi at that size
> (1512 × 1890 px). Send at least 4724 × 5906 px, or a vector file.

Number found, number needed, and the fix. Every time.

## Judgement calls

Anything between the reject threshold and the warning threshold is offered to
the customer with the trade-off stated — "this will print, and fine detail will
soften".

## Never

Approve a file that fails a hard requirement because the customer is in a hurry,
or silently rescale.
