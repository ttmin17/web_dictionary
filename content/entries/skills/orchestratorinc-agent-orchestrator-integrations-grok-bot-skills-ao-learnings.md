---
slug: orchestratorinc-agent-orchestrator-integrations-grok-bot-skills-ao-learnings
name: ao-learnings
tagline: Turn what a session learned into lasting rules in the project's agent
  instructions (AGENTS.md or CLAUDE.md), through the project's orchestrator and
  on
summary: "Follow the ao-rules skill. The bot never edits project files itself:
  the project's orchestrator does, after a yes."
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
  subpath: integrations/grok-bot/skills/ao-learnings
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
  path: integrations/grok-bot/skills/ao-learnings/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:10.363Z
  truncated: false
type: agent_skill
skill:
  skill_name: ao-learnings
  description: Turn what a session learned into lasting rules in the project's
    agent instructions (AGENTS.md or CLAUDE.md), through the project's
    orchestrator and only after the user's yes to the exact diff. Use for "save
    what we learned", "add this to the agent rules", "remember this for next
    time".
  folder_path: integrations/grok-bot/skills/ao-learnings
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: orchestratorinc-agent-orchestrator
---

Follow the ao-rules skill. The bot never edits project files itself: the project's orchestrator does, after a yes.

1. Find the session (`<host>/<id>`; none named: the project's orchestrator). Read its last 40 turns: `ao session history <id> --host <host> --json --limit 40`.
2. Keep only durable lessons: commands that work, gotchas, conventions, the user's decisions, mistakes agents repeated. Skip one-off details, keys and personal paths.
3. The project needs a live orchestrator (ao-orchestrator "Find the orchestrator"). None: offer to start one, or show the lessons so the user can add them.
4. Send it the lessons and ask for the exact diff to the project's agent instructions, without applying it (ao-orchestrator "Send", with `--wait`). It knows which file and what the file already says.
5. Show that diff and ask "Add this in a PR?". Only on yes, ask the orchestrator to apply exactly that diff and open a PR. Report the PR link. Never merge.
