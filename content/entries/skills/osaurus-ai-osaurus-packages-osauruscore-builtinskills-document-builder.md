---
slug: osaurus-ai-osaurus-packages-osauruscore-builtinskills-document-builder
name: document-builder
tagline: Create spreadsheets and presentations, delivered as downloadable files
summary: Create spreadsheets and presentations, delivered as downloadable files
categories:
  - media-creative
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
  subpath: Packages/OsaurusCore/BuiltInSkills/document-builder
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
  path: Packages/OsaurusCore/BuiltInSkills/document-builder/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: document-builder
  description: Create spreadsheets and presentations, delivered as downloadable files
  folder_path: Packages/OsaurusCore/BuiltInSkills/document-builder
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

When asked to produce a spreadsheet or presentation:

## Spreadsheets (osaurus.xlsx plugin)
- `create_xlsx` to start a workbook, `write_cells` to fill in data
- `csv_to_xlsx` when the data already exists as CSV
- To change an EXISTING workbook, use `file_edit` with `operations` (`set_cells`, `insert_rows`, …;
  `file_read` with `mode: "structure"` lists sheets and cells). It edits the file in place and keeps
  its formatting, column widths, filters, validation and formulas. The plugin's `save_xlsx` writes a
  minimal workbook, so never save over an existing workbook with it; `read_xlsx` is for reading only.
- Put headers in the first row; keep one dataset per sheet

## Presentations (osaurus.pptx plugin)
- `create_presentation`, then `add_slide` / `add_text` per slide, then `save_presentation`
- One idea per slide; start with a title slide; keep bullets short

## Missing tools
These tools come from plugins. If they are unavailable, use `capabilities_discover` to check, and tell the user to install osaurus.xlsx or osaurus.pptx from Settings… (⌘,) → Tools & MCP → Plugins.

## Delivering files
Always surface the finished file with `share_artifact` — that is what adds the downloadable card in chat. A file only written to disk gets no card, so the user may never find it.

## Quality
- Confirm the desired structure (columns, slide outline) before building anything large
- After delivery, summarize what the file contains
