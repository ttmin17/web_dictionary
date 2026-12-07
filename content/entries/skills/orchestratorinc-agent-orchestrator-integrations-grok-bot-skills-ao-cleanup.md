---
slug: orchestratorinc-agent-orchestrator-integrations-grok-bot-skills-ao-cleanup
name: ao-cleanup
tagline: "Free the disk space Orchestrator holds for ended sessions: preview
  which ended sessions still keep a workspace, then remove them after the user's
  yes."
summary: Follow the ao-rules skill. The preview is read-only. Removing needs the
  user's yes for that host and project.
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
  subpath: integrations/grok-bot/skills/ao-cleanup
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
  path: integrations/grok-bot/skills/ao-cleanup/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:10.362Z
  truncated: false
type: agent_skill
skill:
  skill_name: ao-cleanup
  description: "Free the disk space Orchestrator holds for ended sessions: preview
    which ended sessions still keep a workspace, then remove them after the
    user's yes. Use for \"clean up old sessions\", \"free up space\", \"disk is
    full\"."
  folder_path: integrations/grok-bot/skills/ao-cleanup
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: orchestratorinc-agent-orchestrator
---

Follow the ao-rules skill. The preview is read-only. Removing needs the user's yes for that host and project.

Ended sessions keep their workspaces until cleaned. Preview on each host:
```sh
f(){ export PATH="/workspace/ao-bot/bin:$PATH"; ao session cleanup --dry-run --host '<host>' --json; }; f
```
Add `--project <id>` for one project. `wouldClean` lists the sessions whose workspaces would go; Orchestrator skips any with uncommitted changes. Empty: say there is nothing to clean.

`--yes` can't be limited to the sessions in the preview: it cleans every eligible ended session in that scope at the moment it runs. So show the count per host and project, and ask: "Clean every ended session's workspace in <project> on <host>? That's <n> now, plus any that end before I run it." On yes, run the same command with `--yes` instead of `--dry-run`, and report what it cleaned.

Nothing else is deleted from here: the rest of the computer's disk is the user's to clean on that machine.
