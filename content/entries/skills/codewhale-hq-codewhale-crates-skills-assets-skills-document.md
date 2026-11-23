---
slug: codewhale-hq-codewhale-crates-skills-assets-skills-document
name: document
tagline: Agent skill from codewhale-hq/Codewhale
summary: "--- name: document description: Write or update repository/product
  documentation: README, user guides, API docs, architecture, migration notes,
  and changelog material. This is not the Word-document artifact skill. inv..."
categories:
  - agent-frameworks
tags:
  - agent-client-protocol
  - agent-orchestration
  - ai-agent
  - ai-coding
status: active
quality_percentile: 85
selection_reason: quality_percentile
first_seen: 2026-11-02
last_updated: 2026-11-23T10:34:45.896Z
source:
  kind: github_repo
  repo: codewhale-hq/Codewhale
  subpath: crates/skills/assets/skills/document
  official_vendor: false
  license: MIT
signals:
  stars: 41194
  last_commit: 2026-11-23T10:12:37Z
  stars_delta_7d: 14
  stars_growth_pct: 0
  trending_score: 14
  velocity_source: snapshot_delta
  sparkline_4w:
    - 41158
    - 41160
    - 41180
    - 41194
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: codewhale-hq/Codewhale
  path: crates/skills/assets/skills/document/SKILL.md
  branch: main
  fetched_at: 2026-11-23T10:33:54.541Z
  truncated: false
type: agent_skill
skill:
  skill_name: document
  description: Agent skill from codewhale-hq/Codewhale
  folder_path: crates/skills/assets/skills/document
  extra_files: []
  pack_total_skills: 22
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: codewhale-hq-codewhale
---

---
name: document
description: Write or update repository/product documentation: README, user guides, API docs, architecture, migration notes, and changelog material. This is not the Word-document artifact skill.
invocation: model+user
---

# Document

## When to use
Use for repo/product docs: README, guides, API docs, architecture, migrations, changelog notes.

## Non-goals
- Not Word/DOCX authoring (use docx).
- Not release publication (use release only when explicit).

## Workflow
1. Identify the doc audience and location.
2. Prefer updating existing docs over creating duplicates.
3. Keep commands and paths verified.
4. Call out unknowns instead of inventing them.
