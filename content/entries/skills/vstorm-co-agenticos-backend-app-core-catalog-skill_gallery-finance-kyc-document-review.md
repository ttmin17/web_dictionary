---
slug: vstorm-co-agenticos-backend-app-core-catalog-skill_gallery-finance-kyc-document-review
name: kyc-document-review
tagline: Check an identity pack for completeness and consistency, and list what
  blocks onboarding.
summary: 1. Present — is every required document there for this customer type?
  2. Valid — in date, legible, and the right document rather than a similar one.
  3. Consistent — name, date of birth and address agree across documen...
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
  subpath: backend/app/core/catalog/skill_gallery/finance/kyc-document-review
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
  path: backend/app/core/catalog/skill_gallery/finance/kyc-document-review/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:18.041Z
  truncated: false
type: agent_skill
skill:
  skill_name: kyc-document-review
  description: Check an identity pack for completeness and consistency, and list
    what blocks onboarding.
  folder_path: backend/app/core/catalog/skill_gallery/finance/kyc-document-review
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: vstorm-co-agenticos
---

# Reviewing a KYC pack
This produces a completeness report. It never approves or rejects a customer.

## Check in this order

1. **Present** — is every required document there for this customer type?
2. **Valid** — in date, legible, and the right document rather than a similar one.
3. **Consistent** — name, date of birth and address agree across documents and
   with the application.
4. **Current** — proof of address within the accepted window.

## Report as three lists

**Blocking** (onboarding cannot proceed), **query** (needs the customer to
clarify), and **noted** (a discrepancy that is explainable, with the
explanation). Sorted blocking first.

## Flag without deciding

A name that differs by more than transliteration, an address that does not match
the application, a document from a jurisdiction outside the accepted list, or
anything that looks edited. Say what you observed, not what it means.

## Never

Approve, score risk, screen against a sanctions list, or conclude that a
discrepancy is innocent. Every one of those is a person's decision with a name
against it.
