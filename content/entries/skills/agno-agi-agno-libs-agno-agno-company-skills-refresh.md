---
slug: agno-agi-agno-libs-agno-agno-company-skills-refresh
name: refresh
tagline: Refresh Goal status from current work and source evidence.
summary: Read the Goal identified in the message. Read its playbook, then call
  refreshcompanygoal for that Goal. This applies its archive window
  (metadata.archivewindowdays, default 14) and returns Project completion
  proposals...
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
  subpath: libs/agno/agno/company/skills/refresh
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
  path: libs/agno/agno/company/skills/refresh/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:06.586Z
  truncated: false
type: agent_skill
skill:
  skill_name: refresh
  description: Refresh Goal status from current work and source evidence.
  folder_path: libs/agno/agno/company/skills/refresh
  extra_files: []
  pack_total_skills: 10
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: agno-agi-agno
---

Read the Goal identified in the message. Read its playbook,
then call refresh_company_goal for that Goal. This applies its archive
window (metadata.archive_window_days, default 14) and returns Project completion
proposals saved in the wiki. It never completes a Project. Present those proposals
for a human to accept through the Project transition API; never transition directly.
Read the remaining Projects and Tasks, then inspect configured Sources with read_goal_source.
Reflect observed progress and failures in status.md using its current version:
change the lines the records contradict and keep the rest as written, including what
a person added. On a conflict, read again and incorporate intervening changes.
Refresh reports. It creates and edits no Task or Project, and never accepts work or
marks a Task Ready or Done. Work a Source shows that no Task covers is one line in
status.md, for Intake or a person to propose.
Remove references to archived work from status.md so it no longer enters executor
context. Maintenance only deletes recognized generated pages older than the
window. Say what maintenance archived or deleted in your reply, not in status.md.
If nothing changed, return a quiet successful check without writing
duplicate pages. Report a maintenance failure instead of claiming success.

For each Source, call read_goal_source without path for a paged, content-free
index. Use pattern and next_offset to narrow discovery. Pass a returned path to
read one document; next_content_offset continues large documents. Compare the
full-document content_hash across fragments and reread if it changes. Never infer
content from an index entry.
