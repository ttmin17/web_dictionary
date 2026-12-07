---
slug: marker-inc-korea-autorag-internal-skills-organize
name: organize
tagline: Rules for acting on files and folders on disk — sort, move, copy,
  bulk-rename, rename by content, convert formats, create folder structures, or
  move t
summary: "- Inspect the target location first (read a file only when its content
  decides the new name or destination). Ask the user if the target folder is
  ambiguous. - Follow Local File Safety: never permanently delete; move r..."
categories:
  - databases-memory
tags:
  - agentic-rag
  - ai-agents
  - document-parser
  - embeddings
status: active
quality_percentile: 79
selection_reason: quality_percentile
first_seen: 2026-11-16
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: Marker-Inc-Korea/AutoRAG
  subpath: internal-skills/organize
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 6723
  last_commit: 2026-12-07T10:33:29Z
  stars_delta_7d: 546
  stars_growth_pct: 8.8
  trending_score: 594.26
  rank_current: 39
  rank_delta: 98
  velocity_source: snapshot_delta
  sparkline_4w:
    - 5874
    - 6239
    - 6177
    - 6723
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: Marker-Inc-Korea/AutoRAG
  path: internal-skills/organize/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:13:27.412Z
  truncated: false
type: agent_skill
skill:
  skill_name: organize
  description: Rules for acting on files and folders on disk — sort, move, copy,
    bulk-rename, rename by content, convert formats, create folder structures,
    or move to the trash. Inspect first, never permanently delete, and confirm
    the result with a listing.
  folder_path: internal-skills/organize
  extra_files: []
  pack_total_skills: 8
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: marker-inc-korea-autorag
---

# Organizing files and folders
The deliverable is the change on disk, not information retrieved from documents.

## Objective & Safety

- Inspect the target location first (read a file only when its content decides the new name or destination). Ask the user if the target folder is ambiguous.
- Follow Local File Safety: never permanently delete; move removed items to the OS trash instead.
- Use `convert_files` / `list_file_conversions` for format conversion, `scan_duplicate_documents` for duplicate checks, and file-name search tools when locating files by name.
- Verify the resulting directory after making changes, and report what you did alongside anything skipped or needing user input.
