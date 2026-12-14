---
slug: codewhale-hq-codewhale-docs-examples-plugins-hello-codewhale-skills-hello
name: hello
tagline: Greet the user when they explicitly try the hello-codewhale example.
summary: Respond with one short greeting in the user's language. Include the
  exact text hello-codewhale:hello so they can identify the example they
  invoked.
categories:
  - agent-frameworks
tags:
  - agent-client-protocol
  - agent-orchestration
  - ai-agent
  - ai-coding
status: active
quality_percentile: 83
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: codewhale-hq/Codewhale
  subpath: docs/examples/plugins/hello-codewhale/skills/hello
  official_vendor: false
  license: MIT
signals:
  stars: 41253
  last_commit: 2026-12-14T11:32:45Z
  stars_delta_7d: 36
  stars_growth_pct: 0.1
  trending_score: 36.03
  velocity_source: snapshot_delta
  sparkline_4w:
    - 41194
    - 41218
    - 41217
    - 41253
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: codewhale-hq/Codewhale
  path: docs/examples/plugins/hello-codewhale/skills/hello/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:12.209Z
  truncated: false
type: agent_skill
skill:
  skill_name: hello
  description: Greet the user when they explicitly try the hello-codewhale example.
  folder_path: docs/examples/plugins/hello-codewhale/skills/hello
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: codewhale-hq-codewhale
---

Respond with one short greeting in the user's language. Include the exact text
`hello-codewhale:hello` so they can identify the example they invoked.

Use only the conversation. Do not call tools, run commands, read or write files,
or contact external services.
