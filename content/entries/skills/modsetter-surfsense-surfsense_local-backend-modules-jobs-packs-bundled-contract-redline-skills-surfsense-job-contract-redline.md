---
slug: modsetter-surfsense-surfsense_local-backend-modules-jobs-packs-bundled-contract-redline-skills-surfsense-job-contract-redline
name: job-contract-redline
tagline: Review a counterparty's Word contract (.docx), such as an NDA, against
  the firm's own playbook and redline it with tracked changes and comments. Use
  w
summary: Review a counterparty's Word contract (.docx), such as an NDA, against
  the firm's own playbook and redline it with tracked changes and comments. Use
  when asked to review, check or mark up a contract against the firm's playbook,
  standard positions or standard agreement.
categories:
  - databases-memory
tags:
  - air-gapped
  - document-ai
  - electron
  - flashcards
status: active
quality_percentile: 87
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: MODSetter/SurfSense
  subpath: surfsense_local/backend/modules/jobs/packs/bundled/contract-redline/skills/surfsense-job-contract-redline
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 17503
  last_commit: 2026-12-11T07:05:13Z
  stars_delta_7d: 82
  stars_growth_pct: 0.5
  trending_score: 82.39
  velocity_source: snapshot_delta
  sparkline_4w:
    - 17252
    - 17421
    - 17503
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: MODSetter/SurfSense
  path: surfsense_local/backend/modules/jobs/packs/bundled/contract-redline/skills/surfsense-job-contract-redline/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:48.567Z
  truncated: false
type: agent_skill
skill:
  skill_name: job-contract-redline
  description: Review a counterparty's Word contract (.docx), such as an NDA,
    against the firm's own playbook and redline it with tracked changes and
    comments. Use when asked to review, check or mark up a contract against the
    firm's playbook, standard positions or standard agreement.
  folder_path: surfsense_local/backend/modules/jobs/packs/bundled/contract-redline/skills/surfsense-job-contract-redline
  extra_files: []
  pack_total_skills: 11
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: modsetter-surfsense
---

# Contract redline
1. The user selects the counterparty's contract, a Word file (.docx), and the firm's playbook: its standard positions, its own standard agreement, or both. If no contract is selected, ask for it; if no playbook is selected, ask which documents hold the firm's positions.
2. Call `surfsense_run_job` with `job` "contract-redline", `document_id` the contract's number, and `source_ids` the playbook's numbers. Leave `source_ids` out to use every other selected source.
3. The job checks each review point against the playbook alone and checks every playbook quote against it. It makes a revised copy of the contract in Studio with tracked changes by "SurfSense": each change carries a comment the other side may read, and SurfSense's reasoning with the playbook quote it rests on is an internal comment, which stays in Studio. Where the playbook takes no position, the contract is left alone. Never redline the contract yourself with `surfsense_revise_document` for a playbook review, and never invent a position the playbook does not state.
4. If the tool says the job is still running, tell the user it will appear in Studio. When it is done, give the counts, name the points left to a person and why, and say that their own file is unchanged. Say that a person should read every change before the contract goes back to the other side; they can accept or reject the changes in Studio or in Word.
