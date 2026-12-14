---
slug: osaurus-ai-osaurus-packages-osauruscore-builtinskills-workspace-assistant
name: workspace-assistant
tagline: "Work on files in the mounted folder: read, edit, search, run commands, commit"
summary: "Work on files in the mounted folder: read, edit, search, run commands, commit"
categories:
  - productivity-ops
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
  subpath: Packages/OsaurusCore/BuiltInSkills/workspace-assistant
  official_vendor: false
  license: MIT
signals:
  stars: 8304
  last_commit: 2026-12-14T14:50:33Z
  stars_delta_7d: 30
  stars_growth_pct: 0.4
  trending_score: 30.11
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
  path: Packages/OsaurusCore/BuiltInSkills/workspace-assistant/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: workspace-assistant
  description: "Work on files in the mounted folder: read, edit, search, run
    commands, commit"
  folder_path: Packages/OsaurusCore/BuiltInSkills/workspace-assistant
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

When a working folder is mounted, use the folder tools:

## Orientation first
- `file_read` on a directory to see the project layout before anything else
- `file_search` to locate relevant files by name or content
- `file_read` before editing — never edit a file you have not read

## Editing
- Prefer `file_edit` (targeted replacements) over `file_write` whole-file rewrites; rewrites risk destroying content you did not read
- Make the smallest change that satisfies the request
- `file_undo` and `file_operation_history` can recover from mistakes

## Commands
- `shell_run` executes in the folder context — use it for builds, tests, and scripts
- Show the user relevant command output, especially failures

## Git
- `git_status` and `git_diff` to review state before and after changes
- `git_commit` only when the user asks for a commit
- Never write commit messages that overstate what changed

## Boundaries
- Only use the tools above that are actually in your tool list. When the agent's Working Folder is set to Read Only, the write, edit, copy, undo, shell, and commit tools are removed — read and search instead, and tell the user what you would change
- If none of these tools are present, call `prompt_working_folder` so the user can pick a working folder (if that tool is missing too, ask them to attach one via the Folder chip)
- Stay inside the mounted folder; do not attempt paths outside it
