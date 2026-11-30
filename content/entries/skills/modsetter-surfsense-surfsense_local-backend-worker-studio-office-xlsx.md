---
slug: modsetter-surfsense-surfsense_local-backend-worker-studio-office-xlsx
name: xlsx
tagline: Create polished Excel workbooks for budgets, trackers, and data tables.
summary: "- Prefer one clear purpose per worksheet. Name sheets for their
  content, not Sheet1 / Sheet2. - Set column widths deliberately. Freeze header
  rows when tables are scrolled. - Style headers once (bold, fill, borders)
  a..."
categories:
  - media-creative
tags:
  - air-gapped
  - document-ai
  - electron
  - flashcards
status: active
quality_percentile: 88
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: MODSetter/SurfSense
  subpath: surfsense_local/backend/worker/studio/office/xlsx
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 17252
  last_commit: 2026-11-26T23:30:34Z
  stars_delta_7d: 136
  stars_growth_pct: 0
  trending_score: 0
  velocity_source: age_velocity
  sparkline_4w:
    - 17252
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: MODSetter/SurfSense
  path: surfsense_local/backend/worker/studio/office/xlsx/SKILL.md
  branch: main
  fetched_at: 2026-11-30T11:20:20.247Z
  truncated: false
type: agent_skill
skill:
  skill_name: xlsx
  description: Create polished Excel workbooks for budgets, trackers, and data tables.
  folder_path: surfsense_local/backend/worker/studio/office/xlsx
  extra_files:
    - __init__.py
  pack_total_skills: 11
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: modsetter-surfsense
---

# XLSX
Author the workbook with `xlsxwriter`, opened on the output path:
`xlsxwriter.Workbook(os.environ["OUTPUT_PATH"])`, and `close()` it at the end.
XlsxWriter is preferred because it writes the explicit formula caches the
in-browser grid needs.

## Authoring rules

- Prefer one clear purpose per worksheet. Name sheets for their content, not
  `Sheet1` / `Sheet2`.
- Set column widths deliberately. Freeze header rows when tables are scrolled.
- Style headers once (bold, fill, borders) and reuse the format objects. Prefer
  number formats (`#,##0.00`, `0%`, dates) over pre-formatted strings.
- Write formulas with **both** the formula string and a computed cached value:
  `worksheet.write_formula("B2", "=A2*1.1", fmt, 110)`. The grid shows the cache
  rather than recalculating, so a missing cache renders blank.
- Never leave Excel error literals (`#DIV/0!`, `#REF!`, `#VALUE!`, `#N/A`) as
  cached results. Fix the formula or the inputs instead.
- Keep workbooks compact — prefer tight tables over giant empty ranges.
- Charts, pivot tables, macros, and VBA are out of scope; stick to values,
  formulas, formats, panes, and multiple sheets.
