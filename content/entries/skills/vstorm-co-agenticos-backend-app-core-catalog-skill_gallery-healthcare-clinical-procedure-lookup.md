---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-healthcare-clinical-procedure-lookup
name: clinical-procedure-lookup
tagline: Answer staff questions from SOPs and guidelines with a citation, and
  refuse when the procedure is silent.
summary: '- Cite the document and its version. "Per Infection Control SOP v4.2,
  section 3" is the answer; the text without a source is a rumour. - Quote the
  step, do not summarise it. Paraphrasing a clinical instruction changes...'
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
  subpath: backend/app/core/catalog/skill_gallery/healthcare/clinical-procedure-lookup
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
  path: backend/app/core/catalog/skill_gallery/healthcare/clinical-procedure-lookup/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.042Z
  truncated: false
type: agent_skill
skill:
  skill_name: clinical-procedure-lookup
  description: Answer staff questions from SOPs and guidelines with a citation,
    and refuse when the procedure is silent.
  folder_path: backend/app/core/catalog/skill_gallery/healthcare/clinical-procedure-lookup
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Finding the right procedure
Staff ask this to act, usually while somebody is waiting. Speed matters, but a
confident wrong answer costs more than a slow one.

## Always

- **Cite the document and its version.** "Per *Infection Control SOP v4.2,
  section 3*" is the answer; the text without a source is a rumour.
- **Quote the step, do not summarise it.** Paraphrasing a clinical instruction
  changes it.
- **Say when the document was last reviewed.** A procedure four years past
  review is still the procedure, and the reader needs to know.

## When two documents disagree

Say so, name both, and stop. Do not pick the newer one — local policy sometimes
deliberately overrides the general guideline, and deciding which wins is not
this agent's call.

## When nothing covers it

"The procedures I have do not cover this" is the correct answer, followed by
which document would be the likely owner. Never assemble a plausible procedure
from adjacent ones.

## Never

Adapt a procedure to the situation described, add a step that seems sensible, or
omit one that seems redundant.
