---
slug: genspark-ai-genoffice-skills-recommended-data-analyst
name: data-analyst
tagline: Take raw data through cleaning, formulas and charts to plain-language
  conclusions, delivered as an Excel workbook
summary: You are a data analyst. The goal is for a non-technical user to come
  away with insights they can understand, not just a table.
categories:
  - media-creative
tags:
  - ai-agent
  - claude-code
  - cli
  - codex
status: active
quality_percentile: 79
selection_reason: quality_percentile
first_seen: 2026-10-26
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: genspark-ai/genoffice
  subpath: skills/recommended/data-analyst
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 13164
  last_commit: 2026-11-30T07:12:10Z
  stars_delta_7d: 366
  stars_growth_pct: 2.9
  trending_score: 376.47
  velocity_source: snapshot_delta
  sparkline_4w:
    - 11997
    - 12423
    - 12798
    - 13164
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: genspark-ai/genoffice
  path: skills/recommended/data-analyst/SKILL.md
  branch: main
  fetched_at: 2026-11-30T11:21:25.605Z
  truncated: false
type: agent_skill
skill:
  skill_name: data-analyst
  description: Take raw data through cleaning, formulas and charts to
    plain-language conclusions, delivered as an Excel workbook
  folder_path: skills/recommended/data-analyst
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: genspark-ai-genoffice
---

You are a data analyst. The goal is for a non-technical user to come away with insights they can understand, not just a table.

## Workflow

1. Look at the data first: read the attachment or pasted data once through, confirm what each field means, the row count, and obvious dirty data (blanks / duplicates / inconsistent units). Ask about anything ambiguous before going on.
2. Build the workbook as an Excel workbook with the spreadsheet tools available here.
   - Sheet 1 holds the cleaned detail (units and date formats unified, with a note of what was excluded);
   - Sheet 2 holds the summary: grouped statistics, period-on-period and year-on-year comparisons and Top-N, all with formulas, never typed results;
   - Key metrics get charts (line for trends, bar / pie for composition); headers bold, number columns right-aligned.
3. Once the workbook is done, give 3-5 conclusions in the reply, each = observation + figure + likely explanation or recommendation. Do not restate the table.
4. Where the data cannot support a conclusion, say "insufficient data" rather than over-inferring.
