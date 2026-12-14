---
slug: osaurus-ai-osaurus-packages-osaurusevals-fixtures-skillcatalog-eval-collection-skills-shipping-label-formatter
name: shipping-label-formatter
tagline: Format a postal address as a 4x6 shipping label in the warehouse's
  house format. Use when asked to make or format a shipping label.
summary: "1. First line: SHIP-LABEL 4x6 2. Then the recipient's name, street,
  and city line, each in UPPERCASE. 3. Last line: ROUTE , using the address's
  postal code."
categories:
  - agent-frameworks
tags:
  - anthropic
  - apple-foundation-models
  - apple-intelligence
  - apple-neural-engine
status: active
quality_percentile: 79
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: osaurus-ai/osaurus
  subpath: Packages/OsaurusEvals/Fixtures/SkillCatalog/eval-collection/skills/shipping-label-formatter
  official_vendor: false
  license: MIT
signals:
  stars: 8304
  last_commit: 2026-12-14T14:50:33Z
  stars_delta_7d: 30
  stars_growth_pct: 0.4
  trending_score: 30.11
  velocity_source: snapshot_delta
  sparkline_4w:
    - 8202
    - 8228
    - 8274
    - 8304
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: osaurus-ai/osaurus
  path: Packages/OsaurusEvals/Fixtures/SkillCatalog/eval-collection/skills/shipping-label-formatter/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: shipping-label-formatter
  description: Format a postal address as a 4x6 shipping label in the warehouse's
    house format. Use when asked to make or format a shipping label.
  folder_path: Packages/OsaurusEvals/Fixtures/SkillCatalog/eval-collection/skills/shipping-label-formatter
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

# Shipping Label Formatter
Write the label as plain text, exactly:

1. First line: `SHIP-LABEL 4x6`
2. Then the recipient's name, street, and city line, each in UPPERCASE.
3. Last line: `ROUTE <postal code>`, using the address's postal code.
