---
slug: modsetter-surfsense-surfsense_local-backend-worker-studio-office-docx
name: docx
tagline: Create polished, editable Microsoft Word documents such as reports,
  letters, proposals, and handbooks.
summary: "- Use one page size and orientation unless the content asks for a
  different layout. Prefer portrait; narrow wide content instead of switching to
  landscape. - Set margins of at least 18 mm and use built-in heading leve..."
categories:
  - media-creative
tags:
  - air-gapped
  - document-ai
  - electron
  - flashcards
status: active
quality_percentile: 87
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: MODSetter/SurfSense
  subpath: surfsense_local/backend/worker/studio/office/docx
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 17503
  last_commit: 2026-12-11T07:05:13Z
  stars_delta_7d: 82
  stars_growth_pct: 0.5
  trending_score: 82.39
  velocity_source: snapshot_delta
  sparkline_4w:
    - 17252
    - 17421
    - 17503
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: MODSetter/SurfSense
  path: surfsense_local/backend/worker/studio/office/docx/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:48.567Z
  truncated: false
type: agent_skill
skill:
  skill_name: docx
  description: Create polished, editable Microsoft Word documents such as reports,
    letters, proposals, and handbooks.
  folder_path: surfsense_local/backend/worker/studio/office/docx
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

# DOCX
Author the Word document with `python-docx`, then save it to a `BytesIO`.

## Authoring rules

- Use one page size and orientation unless the content asks for a different
  layout. Prefer portrait; narrow wide content instead of switching to landscape.
- Set margins of at least 18 mm and use built-in heading levels.
- Set table and cell widths deliberately and use a visible table grid.
- Use Word numbering/list styles; never insert literal `•` characters.
- Put page breaks in their own paragraphs. Use separate paragraphs instead of
  newline characters for separate blocks.
- Do not add a table of contents unless it is asked for.
- For right-aligned text on the same line, use a right tab stop.
- Generate the document as one whole document. Do not assemble one DOCX per
  intended page; Word controls pagination through reflow.
- Open with a title, then organise the facts into clear, headed sections.
