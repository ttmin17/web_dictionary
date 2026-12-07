---
slug: the-open-agent-openagent-skills-blucli
name: blucli
tagline: BluOS CLI (blu) for discovery, playback, grouping, and volume.
summary: "- blu devices (pick target) - blu --device status - blu
  play|pause|stop - blu volume set 15"
categories:
  - agent-frameworks
tags:
  - agentic
  - agentic-ai
  - agi
  - chatbot
status: active
quality_percentile: 83
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: the-open-agent/openagent
  subpath: skills/blucli
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 5774
  last_commit: 2026-12-04T10:34:18Z
  stars_delta_7d: 14
  stars_growth_pct: 0.2
  trending_score: 14.03
  velocity_source: snapshot_delta
  sparkline_4w:
    - 5745
    - 5753
    - 5760
    - 5774
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: the-open-agent/openagent
  path: skills/blucli/SKILL.md
  branch: master
  fetched_at: 2026-12-07T11:13:36.312Z
  truncated: false
type: agent_skill
skill:
  skill_name: blucli
  description: BluOS CLI (blu) for discovery, playback, grouping, and volume.
  folder_path: skills/blucli
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: the-open-agent-openagent
---

# blucli (blu)
Use `blu` to control Bluesound/NAD players.

Quick start

- `blu devices` (pick target)
- `blu --device <id> status`
- `blu play|pause|stop`
- `blu volume set 15`

Target selection (in priority order)

- `--device <id|name|alias>`
- `BLU_DEVICE`
- config default (if set)

Common tasks

- Grouping: `blu group status|add|remove`
- TuneIn search/play: `blu tunein search "query"`, `blu tunein play "query"`

Prefer `--json` for scripts. Confirm the target device before changing playback.
