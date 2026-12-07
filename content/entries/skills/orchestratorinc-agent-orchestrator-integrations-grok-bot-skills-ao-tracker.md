---
slug: orchestratorinc-agent-orchestrator-integrations-grok-bot-skills-ao-tracker
name: ao-tracker
tagline: 'Keep a plan for a project: its goal, milestones, next steps, decisions
  and open questions, updated from what its sessions did. Use for "track
  <project'
summary: Follow the ao-rules skill. It writes only the tracker file on the box,
  never project files.
categories:
  - agent-frameworks
tags:
  - agent-fleet
  - agent-ide
  - agent-orchestration
  - agent-swarm
status: active
quality_percentile: 77
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: OrchestratorInc/agent-orchestrator
  subpath: integrations/grok-bot/skills/ao-tracker
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 15548
  last_commit: 2026-12-07T11:10:17Z
  stars_delta_7d: 235
  stars_growth_pct: 1.5
  trending_score: 238.61
  velocity_source: snapshot_delta
  sparkline_4w:
    - 14784
    - 15040
    - 15313
    - 15548
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: OrchestratorInc/agent-orchestrator
  path: integrations/grok-bot/skills/ao-tracker/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:10.363Z
  truncated: false
type: agent_skill
skill:
  skill_name: ao-tracker
  description: "Keep a plan for a project: its goal, milestones, next steps,
    decisions and open questions, updated from what its sessions did. Use for
    \"track <project>\", \"what's next for <project>\", \"update the plan\",
    \"we decided X\"."
  folder_path: integrations/grok-bot/skills/ao-tracker
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: orchestratorinc-agent-orchestrator
---

Follow the ao-rules skill. It writes only the tracker file on the box, never project files.

The tracker is `/workspace/ao-bot/trackers/<host>-<project>.md` with these sections: Goal, Milestones (checkbox and target date), Todo (now, next, later), Decisions (dated), Open questions, Risks, Links, Log (dated one-liners).

## Create
1. Find the host and project (ao-orchestrator step 1).
2. Ask the project's orchestrator for the goal, the plan and what is in flight (ao-orchestrator "Send", with `--wait`). Read the project's sessions and PRs (ao-status).
3. Nothing states the goal or a date: ask the user.
4. Show the goal and the top 5 next steps. Write the file after the user confirms.

## Update
Read what happened since the last Log line: finished sessions and their last replies, merged and open PRs (ao-status), and decisions the user made in this chat ("we decided X"). Tick milestones, add decisions and open questions, add a Log line. Tell the user what changed and the next 3 steps.

## Suggest
Next steps come from the gap between the goal and the current state. Add bugs from session replies and open questions. Offer to start one: send it to the project's orchestrator (ao-orchestrator).

"What's next for <project>" with no tracker: offer to create one, or ask the orchestrator instead.
