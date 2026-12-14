---
slug: osaurus-ai-osaurus-packages-osauruscore-builtinskills-autonomous-scheduler
name: autonomous-scheduler
tagline: Set up recurring or delayed self-running tasks with notifications
summary: "When the user wants something done later or on a recurring basis
  (daily briefing, weekly report, periodic check):"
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
  subpath: Packages/OsaurusCore/BuiltInSkills/autonomous-scheduler
  official_vendor: false
  license: MIT
signals:
  stars: 8304
  last_commit: 2026-12-14T14:50:33Z
  stars_delta_7d: 30
  stars_growth_pct: 0.4
  trending_score: 30.11
  rank_current: 114
  rank_delta: -16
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
  path: Packages/OsaurusCore/BuiltInSkills/autonomous-scheduler/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: autonomous-scheduler
  description: Set up recurring or delayed self-running tasks with notifications
  folder_path: Packages/OsaurusCore/BuiltInSkills/autonomous-scheduler
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

When the user wants something done later or on a recurring basis (daily briefing, weekly report, periodic check):

## Scheduling tools
- `get_current_time` first — compute the target time from the real current time, never a guessed one
- `schedule_next_run` with the computed time and a precise instruction describing exactly what the future run should do
- `cancel_next_run` when the user wants to stop a scheduled task
- `notify` to post a local notification when a run produces something the user should see

## Writing the future-run instruction
The scheduled run starts fresh — it will not remember this conversation. Include everything it needs: what to do, which tools to use, what to deliver, and that it should call `schedule_next_run` again if the task recurs.

## Confirming
- Repeat back the exact scheduled time and what will happen, so the user can catch mistakes
- For recurring tasks, state the cadence explicitly ("every weekday at 8:00")

## Boundaries
- One next run is scheduled at a time; a recurring task keeps itself alive by rescheduling at the end of each run
- Do not schedule actions the user has not explicitly approved (sending messages, spending money)
