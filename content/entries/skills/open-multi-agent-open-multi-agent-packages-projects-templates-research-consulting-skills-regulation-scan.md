---
slug: open-multi-agent-open-multi-agent-packages-projects-templates-research-consulting-skills-regulation-scan
name: regulation-scan
tagline: Scan the rules, standards, and public money that shape a market
  decision. Use when summarising regulation, certification, subsidies, tax
  incentives, o
summary: "Cover the markets the brief names, or the three that matter most for
  the decision. For each market look for:"
categories:
  - agent-frameworks
tags:
  - agent-framework
  - agent-orchestration
  - agentic-ai
  - ai-agents
status: active
quality_percentile: 99
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: open-multi-agent/open-multi-agent
  subpath: packages/projects/templates/research-consulting/skills/regulation-scan
  official_vendor: false
  license: MIT
signals:
  stars: 7110
  last_commit: 2026-12-13T16:45:10Z
  stars_delta_7d: 15
  stars_growth_pct: 0.2
  trending_score: 15.03
  velocity_source: snapshot_delta
  sparkline_4w:
    - 7071
    - 7088
    - 7095
    - 7110
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: open-multi-agent/open-multi-agent
  path: packages/projects/templates/research-consulting/skills/regulation-scan/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:25.522Z
  truncated: false
type: agent_skill
skill:
  skill_name: regulation-scan
  description: Scan the rules, standards, and public money that shape a market
    decision. Use when summarising regulation, certification, subsidies, tax
    incentives, or upcoming policy changes for a market or product.
  folder_path: packages/projects/templates/research-consulting/skills/regulation-scan
  extra_files: []
  pack_total_skills: 8
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: open-multi-agent-open-multi-agent
---

# Regulation scan
The decision-maker needs to know three things: what they must comply with to sell, what changes demand, and where public money helps or stops. A list of laws without amounts, dates, and consequences does not help them.

## Scope

Cover the markets the brief names, or the three that matter most for the decision. For each market look for:

| Kind | Examples | Record |
|---|---|---|
| **Rules to sell** | product standards, certification, labelling, permits, installer qualifications, data rules if the product handles personal data | what is required, who checks it, rough cost or lead time when a source gives one |
| **Rules that move demand** | mandates, bans, building codes, phase-out dates, carbon prices | what changes, for whom, from when |
| **Public money** | subsidies, grants, tax credits, low-interest loans | amount or rate, cap, who is eligible, budget, end date |
| **In the pipeline** | proposed laws, consultations, programmes announced but not open | stage and expected date |

## Status and dates

Give every item a status: **in force**, **adopted, applies from <date>**, or **proposed (<stage>)**. Name the instrument: the law or regulation number, or the programme's official name. Record amounts, rates, and dates as data table rows (a date as a row with unit `year` or the full date in `period`).

## Sources

Rules come from official sources: official journals, government, regulator, and programme pages. Use secondary sources only to find them or to explain them, and mark them as secondary. Programmes change often; check the programme page itself for the current amount and whether it is still open.

## Structure of regulation.md

1. Scope (which markets and why)
2. One section per market, each with a table: rule or programme, what it requires or pays, who it applies to, status and date, source
3. Changes coming in the next three years, in date order
4. What this means for the decision: barriers (cost and time to comply), tailwinds, and dates to watch
5. Assumptions and gaps
6. Sources

This is a research summary, not legal advice. End section 4 with the items a local lawyer or tax adviser should confirm before the decision.
