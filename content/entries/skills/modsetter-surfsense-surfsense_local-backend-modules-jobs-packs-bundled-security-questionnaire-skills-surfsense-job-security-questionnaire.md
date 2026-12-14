---
slug: modsetter-surfsense-surfsense_local-backend-modules-jobs-packs-bundled-security-questionnaire-skills-surfsense-job-security-questionnaire
name: job-security-questionnaire
tagline: "Fill in a security or due-diligence questionnaire workbook (.xlsx,
  .xlsm) from the firm's own policies, with a source and quote for every answer.
  Use "
summary: Fill in a security or due-diligence questionnaire workbook (.xlsx,
  .xlsm) from the firm's own policies, with a source and quote for every answer.
  Use when asked to fill in, answer or complete a security questionnaire.
categories:
  - security-auth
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
  subpath: surfsense_local/backend/modules/jobs/packs/bundled/security-questionnaire/skills/surfsense-job-security-questionnaire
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
  path: surfsense_local/backend/modules/jobs/packs/bundled/security-questionnaire/skills/surfsense-job-security-questionnaire/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:48.567Z
  truncated: false
type: agent_skill
skill:
  skill_name: job-security-questionnaire
  description: Fill in a security or due-diligence questionnaire workbook (.xlsx,
    .xlsm) from the firm's own policies, with a source and quote for every
    answer. Use when asked to fill in, answer or complete a security
    questionnaire.
  folder_path: surfsense_local/backend/modules/jobs/packs/bundled/security-questionnaire/skills/surfsense-job-security-questionnaire
  extra_files: []
  pack_total_skills: 11
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: modsetter-surfsense
---

# Security questionnaire
1. The user selects the client's questionnaire workbook and the firm's policies. If no workbook is selected, ask for it; if no policy is selected, ask which documents to answer from.
2. Call `surfsense_run_job` with `job` "security-questionnaire", `document_id` the workbook's number, and `source_ids` the policies' numbers. Leave `source_ids` out to use every other selected source.
3. The job answers every question Yes, No, N/A or Needs review from the policies alone and checks every quote against them. It makes a revised copy of the workbook in Studio with the answers in the client's own cells, a "SurfSense answers" sheet with each answer's source and quote, and a "SurfSense exceptions" sheet. Never answer the questions yourself, and never edit the workbook with `surfsense_revise_document`.
4. If the tool says the job is still running, tell the user it will appear in Studio. When it is done, give the counts, name the exceptions that need a person, and say that their own file is unchanged. Some rows left to a person carry a suggested answer with its evidence, such as N/A for a control a provider runs for the firm: say how many, and that once the user has checked them they can ask you to confirm them, which `surfsense_confirm_job_suggestions` does with the run's artifact id. Never confirm them unasked. Say that a person should read every answer before the workbook goes to the client. A small local model (around 9B parameters or fewer) leaves more questions to a person and writes more wrong answers than Claude or a 27B-class model, so on one the Yes answers need the closest look.
