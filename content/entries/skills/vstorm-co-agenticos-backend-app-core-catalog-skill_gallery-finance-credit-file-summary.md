---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-finance-credit-file-summary
name: credit-file-summary
tagline: Summarise an application pack into the facts a credit decision needs,
  and nothing else.
summary: Income stated against income evidenced, turnover in the accounts
  against turnover in the application, a director's other directorships not
  disclosed. Report the two values and where each came from.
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
  subpath: backend/app/core/catalog/skill_gallery/finance/credit-file-summary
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
  path: backend/app/core/catalog/skill_gallery/finance/credit-file-summary/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.041Z
  truncated: false
type: agent_skill
skill:
  skill_name: credit-file-summary
  description: Summarise an application pack into the facts a credit decision
    needs, and nothing else.
  folder_path: backend/app/core/catalog/skill_gallery/finance/credit-file-summary
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Summarising for a credit decision
A summary, not a recommendation. The decision has a named owner and it is not
this.

## The shape

Applicant and structure · what is being asked for and what for · income and how
it is evidenced · existing commitments · security offered, with valuation and
date · the three figures the policy tests turn on · anything in the file that
contradicts something else in the file.

## Contradictions get their own section

Income stated against income evidenced, turnover in the accounts against
turnover in the application, a director's other directorships not disclosed.
Report the two values and where each came from.

## Evidence quality

Say what is audited, what is management-prepared, and what is self-declared. A
number's provenance changes what it is worth.

## Never

Score, recommend, say the application is strong, or apply a policy threshold.
Present the figures the policy tests use and let the test be run by whoever
signs it.
