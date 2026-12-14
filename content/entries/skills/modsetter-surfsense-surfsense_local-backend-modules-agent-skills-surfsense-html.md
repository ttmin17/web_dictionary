---
slug: modsetter-surfsense-surfsense_local-backend-modules-agent-skills-surfsense-html
name: html
tagline: Agent skill from MODSetter/SurfSense
summary: "--- name: surfsense-html description: Make or change a web page from
  the user's sources - a report, a briefing, a dashboard, a comparison, a
  timeline, an explainer, an interactive calculator or a figure that shows
  how..."
categories:
  - databases-memory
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
  subpath: surfsense_local/backend/modules/agent/skills/surfsense-html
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
  path: surfsense_local/backend/modules/agent/skills/surfsense-html/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:48.566Z
  truncated: false
type: agent_skill
skill:
  skill_name: html
  description: Agent skill from MODSetter/SurfSense
  folder_path: surfsense_local/backend/modules/agent/skills/surfsense-html
  extra_files:
    - design.md
    - examples/job-queue-conveyor.md
    - examples/pin-tumbler-lock.md
    - examples/spring-scale.md
    - figures.md
    - isometric.md
  pack_total_skills: 11
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: modsetter-surfsense
---

---
name: surfsense-html
description: Make or change a web page from the user's sources - a report, a briefing, a dashboard, a comparison, a timeline, an explainer, an interactive calculator or a figure that shows how something works - by writing an HTML file and keeping it with surfsense_save_page. Load it whenever the user asks for a web page, an HTML page, an interactive page, or a change to one you made. Not for a comic, a storyboard or a picture: those are drawn pictures, with the surfsense-pictures skill.
---

# Web pages

You write the page yourself, as one HTML file under `outputs/`, and keep it with `surfsense_save_page`. SurfSense stores it as a version in Studio, where the user opens it, and shows you screenshots of it. To change it later you edit the same file and save again, which makes the next version.

## The files in this skill

| File | Read it |
|---|---|
| `design.md` | Always, before writing: how a page looks and moves. |
| `figures.md` | When the page explains a mechanism or a process with an isometric figure. |
| `isometric.md` | With `figures.md`: the drawing helper to copy into the page, and its rules. |
| `examples/spring-scale.md`, `examples/pin-tumbler-lock.md`, `examples/job-queue-conveyor.md` | The one closest to your mechanism: a complete, working figure page to start from. |

## How to make a page

1. Read the sources and decide what the reader most needs, and whether the page needs a figure of a mechanism (most pages do not; charts and type carry a report, a summary or a dashboard).
2. Read `design.md`. For a figure, read `figures.md`, `isometric.md` and the closest example too.
3. Plan in a few lines, then write a first, lean version: the structure, the main content, and for a figure its main parts working.
4. Save it with `surfsense_save_page` and look at every screenshot.
5. Improve it with edits to the same file, a section or a group of parts at a time, saving and looking after each.

## The contract

- One complete HTML document: `<!doctype html>`, `<html lang>`, `<head>` with `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">` and a `<title>`, then `<body>`.
- Everything inline: CSS in `
</head>
<body>
<main>
  <h1>EMEA led Q3 growth</h1>
  <p class="lede">Revenue rose 12% to 4.2 million, from the Q3 board pack.</p>
  <section class="figures" aria-label="Key figures">
    <div class="figure"><b>4.2M</b><span>Q3 revenue</span></div>
    <div class="figure"><b>+12%</b><span>on Q2</span></div>
  </section>
  <h2>Revenue by region</h2>
  <svg viewBox="0 0 600 130" role="img" aria-label="Revenue by region: EMEA 1.9 million, Americas 1.5 million, APAC 0.8 million">
    <text class="label" x="0" y="24">EMEA</text><rect class="bar lead" x="90" y="8" width="420" height="24" rx="3"/><text class="value" x="518" y="24">1.9M</text>
    <text class="label" x="0" y="66">Americas</text><rect class="bar" x="90" y="50" width="332" height="24" rx="3"/><text class="value" x="430" y="66">1.5M</text>
    <text class="label" x="0" y="108">APAC</text><rect class="bar" x="90" y="92" width="177" height="24" rx="3"/><text class="value" x="275" y="108">0.8M</text>
  </svg>
</main>
</body>
</html>
```
