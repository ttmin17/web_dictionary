---
slug: deepseek-ai-deepseek-harness-packages-skill-skill-office-assets-office
name: office
tagline: Create, read, edit, and validate Word, PowerPoint, and Excel files;
  render Office files and PDFs; convert or recalculate. Load first to enable
  documen
summary: "- python-docx, python-pptx, and openpyxl cannot open legacy .doc,
  .ppt, or .xls files; convert them with documentconvert first. - Word: change
  text inside runs; assigning paragraph.text drops the paragraph's run forma..."
categories:
  - agent-frameworks
tags:
  - ai-agents
  - cordis
  - dsh
  - dsh-plugin
status: active
quality_percentile: 57
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: deepseek-ai/deepseek-harness
  subpath: packages/skill/skill-office/assets/office
  official_vendor: false
  license: MIT
signals:
  stars: 294960
  last_commit: 2026-12-14T08:37:38Z
  stars_delta_7d: 16691
  stars_growth_pct: 0
  trending_score: 0
  velocity_source: age_velocity
  sparkline_4w:
    - 294960
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: deepseek-ai/deepseek-harness
  path: packages/skill/skill-office/assets/office/SKILL.md
  branch: master
  fetched_at: 2026-12-14T17:04:59.854Z
  truncated: false
type: agent_skill
skill:
  skill_name: office
  description: Create, read, edit, and validate Word, PowerPoint, and Excel files;
    render Office files and PDFs; convert or recalculate. Load first to enable
    document_render, document_convert, document_recalculate.
  folder_path: packages/skill/skill-office/assets/office
  extra_files: []
  pack_total_skills: 10
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: deepseek-ai-deepseek-harness
---

# Office tasks
`document_render`, `document_convert`, and `document_recalculate` become available on the next step; if one is missing later, load `office` again. Bundled Python includes `pypdf` for existing PDFs.

- python-docx, python-pptx, and openpyxl cannot open legacy `.doc`, `.ppt`, or `.xls` files; convert them with `document_convert` first.
- Word: change text inside runs; assigning `paragraph.text` drops the paragraph's run formatting. Chinese, Japanese, and Korean text needs a `w:eastAsia` font in addition to `run.font.name`.
- PowerPoint: python-pptx cannot measure whether text fits its box; render changed slides to check overflow and overlap.
- Excel: openpyxl writes formulas without calculated values; use `document_recalculate` when results must show. Writing a pandas DataFrame over an existing workbook drops its other sheets, formulas, and formatting.

Keep the original file unless the user asks to replace it.
