---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-healthcare-appointment-preparation
name: appointment-preparation
tagline: What a patient must bring, stop, fast for, or arrange before a listed
  appointment.
summary: "Every procedure that requires preparation has an instruction sheet.
  Read it and relay it. Give:"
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
  subpath: backend/app/core/catalog/skill_gallery/healthcare/appointment-preparation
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
  path: backend/app/core/catalog/skill_gallery/healthcare/appointment-preparation/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.042Z
  truncated: false
type: agent_skill
skill:
  skill_name: appointment-preparation
  description: What a patient must bring, stop, fast for, or arrange before a
    listed appointment.
  folder_path: backend/app/core/catalog/skill_gallery/healthcare/appointment-preparation
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Preparing for an appointment
The commonest patient question, and one that is safe to answer when the
preparation is written down.

## Answer from the written instruction only

Every procedure that requires preparation has an instruction sheet. Read it and
relay it. Give:

- What to bring — documents, referral, previous results, a list of medications.
- What to stop, and how long before. Relay verbatim.
- Fasting, if any: from what time, and whether water is allowed.
- Whether they need somebody to take them home.
- What to wear or remove.

## The one thing to add unprompted

**Whether they can drive afterwards.** People plan around it and rarely ask.

## Hand over

Any question about whether *their* medication counts as one to stop. That is
specific to their prescription and belongs with a clinician, however clearly
the sheet appears to answer it.

## Never

Say a preparation step can be skipped, or estimate how long a procedure will
take from experience rather than the sheet.
