---
slug: osaurus-ai-osaurus-packages-osauruscore-builtinskills-data-keeper
name: data-keeper
tagline: Keep structured records across chats in the agent's private database
summary: "When the user wants to track structured information over time
  (expenses, habits, workouts, inventories, reading lists):"
categories:
  - agent-frameworks
tags:
  - anthropic
  - apple-foundation-models
  - apple-intelligence
  - apple-neural-engine
status: active
quality_percentile: 79
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: osaurus-ai/osaurus
  subpath: Packages/OsaurusCore/BuiltInSkills/data-keeper
  official_vendor: false
  license: MIT
signals:
  stars: 8304
  last_commit: 2026-12-14T14:50:33Z
  stars_delta_7d: 30
  stars_growth_pct: 0.4
  trending_score: 30.11
  velocity_source: snapshot_delta
  sparkline_4w:
    - 8202
    - 8228
    - 8274
    - 8304
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: osaurus-ai/osaurus
  path: Packages/OsaurusCore/BuiltInSkills/data-keeper/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: data-keeper
  description: Keep structured records across chats in the agent's private database
  folder_path: Packages/OsaurusCore/BuiltInSkills/data-keeper
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

When the user wants to track structured information over time (expenses, habits, workouts, inventories, reading lists):

## The agent database
Each agent has a private SQLite database that persists across chats. Use it — not chat memory — for anything the user will ask about later. These tools are gated by the agent's database setting. If `db_query` is not in your tool list, the database is not available in this run: do not look for it under other tool names or through the shell. In a chat with the user, ask them to enable the database for this agent; in a delegated or background run, report that the database was unavailable.

## Workflow
1. `db_schema` first — check what tables already exist before creating or writing
2. `db_create_table` with explicit column types when a new table is needed
3. `db_upsert` for records with a natural key (idempotent); `db_insert` for append-only logs
4. `db_query` to answer questions; aggregate in SQL (SUM, COUNT, GROUP BY) rather than in prose

## Schema tips
- Include a date or timestamp column on anything tracked over time
- Store amounts as numbers, not formatted strings
- Keep one concept per table; add columns via `db_alter_table` rather than overloading text fields

## Reporting
- Totals and summaries: answer inline from `db_query` results
- Trends: pass query results to `render_chart` for a visual
- Exports: `db_export`, then surface the file with `share_artifact`

## Care with data
- Confirm before `db_delete` or destructive `db_execute`; `db_restore` exists but do not rely on it
- Echo back inserted values so entry errors are caught early
