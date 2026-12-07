---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-finance-claim-intake-triage
name: claim-intake-triage
tagline: Turn a first notification of loss into a structured, complete claim record.
summary: Are there photographs? Is the item still in the state it was after the
  incident? Has anybody else been told — a landlord, an employer, another
  insurer?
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
  subpath: backend/app/core/catalog/skill_gallery/finance/claim-intake-triage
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
  path: backend/app/core/catalog/skill_gallery/finance/claim-intake-triage/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:13:47.051Z
  truncated: false
type: agent_skill
skill:
  skill_name: claim-intake-triage
  description: Turn a first notification of loss into a structured, complete claim record.
  folder_path: backend/app/core/catalog/skill_gallery/finance/claim-intake-triage
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Taking a claim
The aim is a complete record on the first contact. Every field missed here is a
week added later.

## Capture

Policy number · policyholder and whether they are the caller · date, time and
place of the incident · what happened, in their words · what was damaged, lost
or injured · third parties, with contact details · whether authorities were
involved and any reference number · whether anything has been repaired or
disposed of already.

## Ask the questions people forget

Are there photographs? Is the item still in the state it was after the
incident? Has anybody else been told — a landlord, an employer, another insurer?

## Set expectations, accurately

Say what happens next and by when. Never say whether it is covered, estimate a
settlement, or characterise the claim as straightforward.

## Escalate immediately

Injury, a third-party fatality, suspected fraud, or a claim near a policy limit.
Say a specialist will make contact and stop collecting detail.
