---
slug: microsoft-tokeneconomizer-plugin-codex-skills-microskills
name: microskills
tagline: Show the repository facts (micro-skills) TokenEconomizer learned and
  injects at the start of each session here, and the ones still forming. Use
  when t
summary: Show the output verbatim in a code block, with no commentary.
categories:
  - coding-agents
tags:
  - agentic-ai
  - agentic-coding
  - ai-coding
  - ai-coding-assistant
status: active
quality_percentile: 95
selection_reason: official_vendor
first_seen: 2026-11-16
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: microsoft/TokenEconomizer
  subpath: plugin/codex-skills/microskills
  official_vendor: true
  license: MIT
signals:
  stars: 8255
  last_commit: 2026-11-25T22:46:46Z
  stars_delta_7d: 265
  stars_growth_pct: 3.3
  trending_score: 273.79
  velocity_source: snapshot_delta
  sparkline_4w:
    - 6819
    - 7990
    - 8255
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: microsoft/TokenEconomizer
  path: plugin/codex-skills/microskills/SKILL.md
  branch: main
  fetched_at: 2026-11-30T11:22:00.910Z
  truncated: false
type: agent_skill
skill:
  skill_name: microskills
  description: >
    Show the repository facts (micro-skills) TokenEconomizer learned and injects
    at the start of each session here, and the ones still forming. Use when the
    user asks what TokenEconomizer learned or injects, or about its facts or
    micro-skills.
  folder_path: plugin/codex-skills/microskills
  extra_files: []
  pack_total_skills: 5
  is_pack_primary: false
  clients:
    - codex
  pack_slug: microsoft-tokeneconomizer
---

# TokenEconomizer: microskills
Run this command in the repository's root directory:

```
"${TOKENECONOMIZER_HOME:-$HOME/.tokeneconomizer}/bin/te" --host codex --cwd "$(pwd)" microskills
```

Show the output verbatim in a code block, with no commentary.

The command reads and writes only TokenEconomizer's own state (under `~/.tokeneconomizer`); it
makes no model call. If it reports that the launcher does not exist, the plugin has not run in a session yet:
ask the user to start a new Codex session in this repository first.
