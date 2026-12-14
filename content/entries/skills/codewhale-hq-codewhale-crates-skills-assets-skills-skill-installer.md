---
slug: codewhale-hq-codewhale-crates-skills-assets-skills-skill-installer
name: installer
tagline: Install, update, trust, or inspect Codewhale skills from GitHub or
  local skill folders. Use when the user asks for available skills or wants a
  communi
summary: "- List installed skills: /skills - Activate a skill: /skill - Scaffold
  a new skill: /skill new - Install from GitHub: /skill install github:/ -
  Update installed skills: /skill update - Remove a skill: /skill uninstall..."
categories:
  - agent-frameworks
tags:
  - agent-client-protocol
  - agent-orchestration
  - ai-agent
  - ai-coding
status: active
quality_percentile: 83
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: codewhale-hq/Codewhale
  subpath: crates/skills/assets/skills/skill-installer
  official_vendor: false
  license: MIT
signals:
  stars: 41253
  last_commit: 2026-12-14T11:32:45Z
  stars_delta_7d: 36
  stars_growth_pct: 0.1
  trending_score: 36.03
  velocity_source: snapshot_delta
  sparkline_4w:
    - 41194
    - 41218
    - 41217
    - 41253
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: codewhale-hq/Codewhale
  path: crates/skills/assets/skills/skill-installer/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:12.209Z
  truncated: false
type: agent_skill
skill:
  skill_name: installer
  description: Install, update, trust, or inspect Codewhale skills from GitHub or
    local skill folders. Use when the user asks for available skills or wants a
    community skill installed.
  folder_path: crates/skills/assets/skills/skill-installer
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: codewhale-hq-codewhale
---

# Skill Installer
Use this skill when the user wants to find, install, update, trust, or remove a
Codewhale skill.

## Commands

- List installed skills: `/skills`
- Activate a skill: `/skill <name>`
- Scaffold a new skill: `/skill new`
- Install from GitHub: `/skill install github:<owner>/<repo>`
- Update installed skills: `/skill update`
- Remove a skill: `/skill uninstall <name>`
- Trust a skill for script/tool use: `/skill trust <name>`

## Workflow

1. Identify the source:
   - Existing local folder with `SKILL.md`
   - GitHub repo or registry entry
   - User request for a new skill scaffold
2. Prefer Codewhale's native `/skill` commands over ad hoc copying.
3. For GitHub/community skills, inspect the `SKILL.md` before recommending
   trust. Treat scripts and companion files as untrusted until reviewed.
4. After installing, tell the user to restart the session if the skill does not
   appear immediately in the available-skills list.
5. If a skill conflicts by name with a workspace skill, explain that workspace
   skill directories take precedence over global `~/.codewhale/skills`, with

Do not execute community skill scripts unless the user explicitly asks and the
skill has been reviewed or trusted.
