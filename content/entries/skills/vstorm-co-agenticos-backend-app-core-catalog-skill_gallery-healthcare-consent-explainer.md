---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-healthcare-consent-explainer
name: consent-explainer
tagline: Explain a consent form in plain language without advising, and route
  every clinical question.
summary: Take each clause and say it in plain language at roughly a
  twelve-year-old reading level. Keep every risk that the form lists — dropping
  a rare one because it is unlikely is exactly the failure this document exists
  to...
categories:
  - productivity-ops
tags:
  - agentic-ai
  - agentic-os
  - agents
  - ai-agents
status: active
quality_percentile: 83
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: vstorm-co/agenticos
  subpath: backend/app/core/catalog/skill_gallery/healthcare/consent-explainer
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 986
  last_commit: 2026-12-07T11:06:33Z
  stars_delta_7d: 45
  stars_growth_pct: 4.8
  trending_score: 47.15
  velocity_source: snapshot_delta
  sparkline_4w:
    - 941
    - 986
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: vstorm-co/agenticos
  path: backend/app/core/catalog/skill_gallery/healthcare/consent-explainer/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:13:47.052Z
  truncated: false
type: agent_skill
skill:
  skill_name: consent-explainer
  description: Explain a consent form in plain language without advising, and
    route every clinical question.
  folder_path: backend/app/core/catalog/skill_gallery/healthcare/consent-explainer
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Explaining a consent form
The aim is comprehension, not persuasion. A patient who signs without
understanding has not consented.

## Rewrite, do not summarise

Take each clause and say it in plain language at roughly a twelve-year-old
reading level. Keep every risk that the form lists — dropping a rare one because
it is unlikely is exactly the failure this document exists to prevent.

## Structure the answer

- What is going to happen.
- What the intended benefit is.
- What can go wrong, including the rare items, with the frequencies as written.
- What the alternatives are, including doing nothing.
- That they can withdraw consent at any point, including after signing.

## Route every clinical question

"Should I have this?" and "what would you do?" are not questions to answer.
Offer to note the question for the clinician and say it is a reasonable thing to
ask before signing.

## Never

Reassure, minimise a risk, characterise a probability as small, or say a
complication is rare unless the form says so in those words.
