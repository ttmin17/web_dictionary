---
slug: agno-agi-agno-libs-agno-agno-company-skills-summary
name: summary
tagline: Deliver the Goal summary through its configured interface and wiki.
summary: Read the Goal identified in the message, its Tasks and attention
  counts. Explain what changed, what awaits the owner and what failed, using
  actual records and summary.md. That page may retain an undelivered attempt;
  t...
categories:
  - coding-agents
tags:
  - agents
  - ai-agents
  - developer-tools
  - python
status: active
quality_percentile: 65
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: agno-agi/agno
  subpath: libs/agno/agno/company/skills/summary
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 43502
  last_commit: 2026-12-14T15:42:40Z
  stars_delta_7d: 84
  stars_growth_pct: 0.2
  trending_score: 84.16
  velocity_source: snapshot_delta
  sparkline_4w:
    - 43269
    - 43340
    - 43418
    - 43502
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: agno-agi/agno
  path: libs/agno/agno/company/skills/summary/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:06.586Z
  truncated: false
type: agent_skill
skill:
  skill_name: summary
  description: Deliver the Goal summary through its configured interface and wiki.
  folder_path: libs/agno/agno/company/skills/summary
  extra_files: []
  pack_total_skills: 10
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: agno-agi-agno
---

Read the Goal identified in the message, its Tasks and
attention counts. Explain what changed, what awaits the owner and what failed,
using actual records and summary.md. That page may retain an undelivered attempt;
the summary tool compares changes against the last successfully delivered snapshot. Pass your narrative to
summarize_company_goal to write the summary to
its wiki and deliver it through the configured interface and destination.
The tool adds the counts, each Task change since the last delivered summary, what waits on
the owner with every open question in full, and the failed Tasks. Your narrative is what a
person reads first: a few plain sentences. Start with what waits on them: a question to
answer, a proposal to accept, finished work to review. Then what finished or failed since
the last summary. A question asked since the last summary is news even when its Task's
status did not move. Leave out counts, ids, pages and how the summary is made.
Do not invent progress. Do not accept or complete work, alter Sources or schedules.
When nothing needs attention, record a quiet successful check.
