---
slug: mcp-use-mcp-use-libraries-typescript-packages-server-examples-skills-over-mcp-skills-refunds
name: refunds
tagline: Check refund eligibility and use the refund-order tool safely
summary: Check refund eligibility and use the refund-order tool safely
categories:
  - agent-frameworks
tags:
  - agent-plugins
  - agentic-framework
  - apps-sdk
  - chatgpt
status: active
quality_percentile: 93
selection_reason: quality_percentile
first_seen: 2026-10-14
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: mcp-use/mcp-use
  subpath: libraries/typescript/packages/server/examples/skills-over-mcp/skills/refunds
  official_vendor: false
  license: MIT
signals:
  stars: 11057
  last_commit: 2026-12-04T23:31:07Z
  stars_delta_7d: 39
  stars_growth_pct: 0.4
  trending_score: 39.14
  velocity_source: snapshot_delta
  sparkline_4w:
    - 10979
    - 11004
    - 11018
    - 11057
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: mcp-use/mcp-use
  path: libraries/typescript/packages/server/examples/skills-over-mcp/skills/refunds/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:13:23.376Z
  truncated: false
type: agent_skill
skill:
  skill_name: refunds
  description: Check refund eligibility and use the refund-order tool safely
  folder_path: libraries/typescript/packages/server/examples/skills-over-mcp/skills/refunds
  extra_files:
    - references/policy.md
    - templates/confirmation.md
  pack_total_skills: 8
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: mcp-use-mcp-use
---

# Refund orders
Before refunding an order, read [the refund policy](https://github.com/mcp-use/mcp-use/blob/main/libraries/typescript/packages/server/examples/skills-over-mcp/skills/refunds/references/policy.md).
When an order is eligible, call `refund-order` with its order ID and use
[the confirmation template](https://github.com/mcp-use/mcp-use/blob/main/libraries/typescript/packages/server/examples/skills-over-mcp/skills/refunds/templates/confirmation.md) in the response.
