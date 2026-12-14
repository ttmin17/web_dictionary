---
slug: nexu-io-openmotion-library-design-skills-8-bit-orbit-video-template
name: 8-bit-orbit-video-template
tagline: |-
  Hyperframes-based video template for retro pixel deck motion design.
  Use when users want a high-fidelity, multi-scene HTML-to-video composition
  with a
summary: The rendered MP4 showcase used by example.html is hosted at
  https://repo-assets.open-design.ai/resources/videos/skills/8-bit-orbit-video-template/default-showcase.mp4.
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
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: nexu-io/openmotion
  subpath: library/design/skills/8-bit-orbit-video-template
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 19890
  last_commit: 2026-12-14T12:56:14Z
  stars_delta_7d: 860
  stars_growth_pct: 4.5
  trending_score: 898.86
  rank_current: 27
  rank_delta: -3
  velocity_source: snapshot_delta
  sparkline_4w:
    - 15562
    - 17736
    - 19030
    - 19890
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: nexu-io/openmotion
  path: library/design/skills/8-bit-orbit-video-template/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:40.475Z
  truncated: false
type: agent_skill
skill:
  skill_name: 8-bit-orbit-video-template
  description: |
    Hyperframes-based video template for retro pixel deck motion design.
    Use when users want a high-fidelity, multi-scene HTML-to-video composition
    with advanced transitions, interactive preview controls, and ready-to-render
    default style.
  folder_path: library/design/skills/8-bit-orbit-video-template
  extra_files:
    - assets/template.html
    - example.html
    - references/checklist.md
  pack_total_skills: 25
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: nexu-io-openmotion
---

# Hyperframes Video Template
Ship a premium template-mode Hyperframes composition with a ready default showcase and deterministic timeline behavior.

## Resource map

```text
8-bit-orbit-video-template/
├── SKILL.md
├── assets/
│   └── template.html
├── references/
│   └── checklist.md
└── example.html
```

The rendered MP4 showcase used by `example.html` is hosted at
`https://repo-assets.open-design.ai/resources/videos/skills/8-bit-orbit-video-template/default-showcase.mp4`.

## Workflow

1. Copy `assets/template.html` to `index.html`.
2. Keep the 3-scene structure and transition rhythm intact unless the user explicitly asks to change pacing.
3. Personalize titles, subtitle lines, labels, and palette while preserving the retro pixel aesthetic.
4. Keep timing constraint: every scene hold should stay within 3 seconds.
5. Preserve deterministic behavior in generated compositions (no unseeded randomness, no infinite GSAP loops).
6. Keep all code self-contained in one HTML file with inline CSS/JS.
7. Validate against `references/checklist.md` before emitting the artifact.

## Output contract

Emit one short sentence before the artifact, then a single HTML artifact:

```xml
<artifact identifier="8-bit-orbit-video-template" type="text/html" title="8-Bit Orbit Video Template">
<!doctype html>
<html>...</html>
</artifact>
```
