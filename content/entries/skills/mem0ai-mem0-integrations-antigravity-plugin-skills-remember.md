---
slug: mem0ai-mem0-integrations-antigravity-plugin-skills-remember
name: remember
tagline: Acknowledge a "remember this" request and make sure it is captured
  well. Use when the user explicitly asks to remember, note, or save something
  for fu
summary: 1. Restate the fact clearly and completely in your reply, in one or two
  sentences, including any names, values, or paths it depends on. Your visible
  reply is what memory extraction reads, so a precise restatement is w...
categories:
  - databases-memory
tags:
  - agentic-memory
  - agentic-memory-system
  - agents
  - ai-agents
status: active
quality_percentile: 71
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: mem0ai/mem0
  subpath: integrations/antigravity-plugin/skills/remember
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 70152
  last_commit: 2026-12-04T15:29:48Z
  stars_delta_7d: 492
  stars_growth_pct: 0.7
  trending_score: 495.47
  velocity_source: snapshot_delta
  sparkline_4w:
    - 69044
    - 69367
    - 69660
    - 70152
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: mem0ai/mem0
  path: integrations/antigravity-plugin/skills/remember/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:30.568Z
  truncated: false
type: agent_skill
skill:
  skill_name: remember
  description: Acknowledge a "remember this" request and make sure it is captured
    well. Use when the user explicitly asks to remember, note, or save something
    for future sessions.
  folder_path: integrations/antigravity-plugin/skills/remember
  extra_files: []
  pack_total_skills: 6
  is_pack_primary: false
  clients:
    - antigravity
    - claude-code
    - codex
    - cursor
  pack_slug: mem0ai-mem0
---

# Remember something for future sessions
Mem0 creates memories from the session automatically — there is no separate
write command. When the user asks to remember something:

1. Restate the fact clearly and completely in your reply, in one or two
   sentences, including any names, values, or paths it depends on. Your visible
   reply is what memory extraction reads, so a precise restatement is what gets
   remembered.
2. Tell the user it will be saved with this session's memories when the session
   ends or compacts, and that it will surface in future sessions in this
   repository (they can check later with /mem0:search).

Do not invent a storage confirmation or a memory ID — creation happens in the
background after the session.
