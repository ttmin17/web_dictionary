---
slug: wanshuiyin-auto-claude-code-research-in-sleep-skills-analyze-results
name: analyze-results
tagline: 'Analyze ML experiment results, compute statistics, generate comparison
  tables and insights. Use when user says "analyze results", "compare", or needs
  '
summary: If the finding changes a conclusion in the project notes or experiment
  report, propose the corresponding update.
categories:
  - domain-research
tags:
  - ai-research
  - ai-tools
  - aris
  - autonomous-agent
status: active
quality_percentile: 87
selection_reason: quality_percentile
first_seen: 2026-10-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: wanshuiyin/Auto-claude-code-research-in-sleep
  subpath: skills/analyze-results
  official_vendor: false
  license: MIT
signals:
  stars: 20854
  last_commit: 2026-12-14T06:20:38Z
  stars_delta_7d: 325
  stars_growth_pct: 1.6
  trending_score: 330.15
  velocity_source: snapshot_delta
  sparkline_4w:
    - 19641
    - 20156
    - 20529
    - 20854
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: wanshuiyin/Auto-claude-code-research-in-sleep
  path: skills/analyze-results/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:50.406Z
  truncated: false
type: agent_skill
skill:
  skill_name: analyze-results
  description: Analyze ML experiment results, compute statistics, generate
    comparison tables and insights. Use when user says "analyze results",
    "compare", or needs to interpret experimental data.
  folder_path: skills/analyze-results
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: wanshuiyin-auto-claude-code-research-in-sleep
---

# Analyze Experiment Results
Analyze: $ARGUMENTS

## Workflow

### Step 1: Locate Results
Find all relevant JSON/CSV result files:
- Check `figures/`, `results/`, or project-specific output directories
- Parse JSON results into structured data

### Step 2: Read the measurements in context
Identify the metric, units and run conditions. For comparisons, align the dataset and settings and show both values. Report a difference in the metric’s units (percentage points for rates). Use relative change when the baseline and metric make the ratio meaningful.

### Step 3: Statistical Analysis
- If multiple seeds: report mean +/- std, check reproducibility
- If sweeping a parameter: identify trends (monotonic, U-shaped, plateau)
- Flag outliers or suspicious results

### Step 4: Answer the research question
Lead with the measured result and identify the file or run it came from. Use a table when comparing configurations or seeds. Distinguish a measured trend from a proposed explanation. Suggest a follow-up experiment when it would resolve a question the data leaves open.

If the finding changes a conclusion in the project notes or experiment report, propose the corresponding update.
