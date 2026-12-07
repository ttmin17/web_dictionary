---
slug: nexu-io-openmotion-library-design-skills-d3-visualization
name: d3-visualization
tagline: Teaches the agent to produce D3 charts and interactive data
  visualizations. A comprehensive D3.js skill with examples across chart types
  and technique
summary: Teaches the agent to produce D3 charts and interactive data
  visualizations. A comprehensive D3.js skill with examples across chart types
  and techniques giving the agent expert-level knowledge to generate complex,
  inte...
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
  subpath: library/design/skills/d3-visualization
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
  path: library/design/skills/d3-visualization/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:05.119Z
  truncated: false
type: agent_skill
skill:
  skill_name: d3-visualization
  description: >
    Teaches the agent to produce D3 charts and interactive data visualizations.
    A comprehensive D3.js skill with examples across chart types and techniques
    giving the agent expert-level knowledge to generate complex, interactive
    visualizations. Useful for editorial dashboards, reports, data-rich
    prototypes, and explanatory graphics.
  folder_path: library/design/skills/d3-visualization
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: nexu-io-openmotion
---

# d3-visualization
> Curated from @jiannanya.

## What it does

Teaches the agent to produce D3 charts and interactive data visualizations. A comprehensive D3.js skill with examples across chart types and techniques giving the agent expert-level knowledge to generate complex, interactive visualizations. Useful for editorial dashboards, reports, data-rich prototypes, and explanatory graphics.

## Source

- Upstream: https://github.com/jiannanya/snow-d3/
- Category: `diagrams`

## How to use

This catalogue entry advertises the skill in OpenDesign so the agent
discovers it during planning. To run the full upstream workflow with
its original assets, scripts, and reference documents, install the upstream
bundle into your active agent's skills directory:

```bash
# Inspect the upstream README for exact paths
open https://github.com/jiannanya/snow-d3/

# Clone or copy the snow-d3/ folder into your workspace's skills/ directory
git clone https://github.com/jiannanya/snow-d3.git skills/snow-d3

```

Then ask the agent to invoke this skill by name (`d3-visualization`) or with
one of the trigger phrases listed in this skill's frontmatter, e.g.:

> "Create a zoomable treemap for my sales data"
> "Build a force-directed network graph like example 07 but for my own dataset"
> "Generate a calendar heatmap in D3"
