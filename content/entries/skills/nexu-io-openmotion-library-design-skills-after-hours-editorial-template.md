---
slug: nexu-io-openmotion-library-design-skills-after-hours-editorial-template
name: after-hours-editorial-template
tagline: >-
  Luxury dark-editorial HyperFrames template for three-page cinematic
  storyboards,

  inspired by haute couture title cards and magazine chapter spreads. U
summary: 1. Read active DESIGN.md and map colors, typography tone, and layout
  rhythm into CSS variables while preserving a dark editorial baseline. 2. Copy
  assets/template.html to index.html. 3. Keep three narrative pages in s...
categories:
  - media-creative
tags:
  - agent-skills
  - ai-agents
  - animation
  - claude-code
status: active
quality_percentile: 89
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: nexu-io/openmotion
  subpath: library/design/skills/after-hours-editorial-template
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 19030
  last_commit: 2026-12-07T11:10:47Z
  stars_delta_7d: 1294
  stars_growth_pct: 7.3
  trending_score: 1388.41
  velocity_source: snapshot_delta
  sparkline_4w:
    - 10016
    - 15562
    - 17736
    - 19030
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: nexu-io/openmotion
  path: library/design/skills/after-hours-editorial-template/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:05.117Z
  truncated: false
type: agent_skill
skill:
  skill_name: after-hours-editorial-template
  description: >
    Luxury dark-editorial HyperFrames template for three-page cinematic
    storyboards,

    inspired by haute couture title cards and magazine chapter spreads. Use when
    the

    user asks for premium fashion-style motion pages, moody serif-led
    storytelling,

    or a high-end dark presentation aesthetic with rich transitions.
  folder_path: library/design/skills/after-hours-editorial-template
  extra_files:
    - assets/template.html
    - example.html
    - references/checklist.md
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: nexu-io-openmotion
---

# After Hours Editorial Template
Produce a self-contained HTML editorial motion artifact in a dark luxury style,
with three short pages, cinematic typography, and premium transition language.

## Resource map

```text
after-hours-editorial-template/
├── SKILL.md
├── assets/
│   └── template.html
├── references/
│   └── checklist.md
└── example.html
```

## Workflow

1. Read active `DESIGN.md` and map colors, typography tone, and layout rhythm
   into CSS variables while preserving a dark editorial baseline.
2. Copy `assets/template.html` to `index.html`.
3. Keep three narrative pages in sequence; do not increase default page dwell
   above 3 seconds.
4. Preserve premium motion behavior:
   - staged text reveal hierarchy
   - chapter wipe transitions
   - ambient grain/vignette depth
   - restrained cursor-light interaction for local preview
5. Keep output single-file HTML with inline CSS and JS.
6. Avoid sandbox-hostile browser APIs (e.g. localStorage and confirm).
7. Validate with `references/checklist.md` before emitting.

## Output contract

One short orientation sentence, then:

```xml
<artifact identifier="after-hours-editorial" type="text/html" title="After Hours Editorial Template">
<!doctype html>
<html>...</html>
</artifact>
```
