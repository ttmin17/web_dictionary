---
slug: modsetter-surfsense-surfsense_local-backend-worker-studio-office-pptx
name: pptx
tagline: Create polished, editable PowerPoint decks for slide presentations.
summary: "- Use a 16:9 presentation unless another aspect ratio is asked for.
  Set prs.slidewidth and prs.slideheight once; slide size is deck-wide. - Use a
  consistent layout, palette, type scale, spacing, and placement grid acr..."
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
  subpath: surfsense_local/backend/worker/studio/office/pptx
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
  path: surfsense_local/backend/worker/studio/office/pptx/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:48.567Z
  truncated: false
type: agent_skill
skill:
  skill_name: pptx
  description: Create polished, editable PowerPoint decks for slide presentations.
  folder_path: surfsense_local/backend/worker/studio/office/pptx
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

# PPTX
Author the deck with `python-pptx`, then save it with
`prs.save(os.environ["OUTPUT_PATH"])`. Plan the slide purposes and visual system
first, then build the whole deck.

## Authoring rules

- Use a 16:9 presentation unless another aspect ratio is asked for. Set
  `prs.slide_width` and `prs.slide_height` once; slide size is deck-wide.
- Use a consistent layout, palette, type scale, spacing, and placement grid
  across the deck.
- Prefer a built-in slide layout and its native placeholders over free-floating
  text boxes. Populate every visible placeholder with final content — never
  leave filler copy or "add image here" notes on a finished slide.
- Keep at least 0.5 inches of outer margin and 0.3 inches between unrelated
  regions. Title and subtitle regions must not overlap.
- Give every slide one clear purpose. Keep body copy concise: normally no more
  than six short bullets, phrases rather than paragraphs.
- Set fonts by family name; default to a common sans like Arial. Use 32–40 pt
  titles, 18–24 pt subtitles, and body text of at least 18 pt. Set
  `text_frame.word_wrap = True`.
- Keep every shape on the slide canvas; do not park unused shapes off-canvas.
- Preserve image aspect ratios: when calling `add_picture`, derive the missing
  dimension from the source rather than stretching both width and height.
- Prefer editable native text, shapes, tables, and charts. Avoid SmartArt and
  elaborate gradients.
