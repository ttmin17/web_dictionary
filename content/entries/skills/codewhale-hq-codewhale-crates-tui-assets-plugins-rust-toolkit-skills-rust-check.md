---
slug: codewhale-hq-codewhale-crates-tui-assets-plugins-rust-toolkit-skills-rust-check
name: rust-check
tagline: Run cargo check on the current Rust project to find compile errors
summary: Use this skill when you need to check for Rust compile errors.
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
  subpath: crates/tui/assets/plugins/rust-toolkit/skills/rust-check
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
  path: crates/tui/assets/plugins/rust-toolkit/skills/rust-check/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:12.209Z
  truncated: false
type: agent_skill
skill:
  skill_name: rust-check
  description: Run cargo check on the current Rust project to find compile errors
  folder_path: crates/tui/assets/plugins/rust-toolkit/skills/rust-check
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: codewhale-hq-codewhale
---

Use this skill when you need to check for Rust compile errors.

**How to use:**
1. Run `cargo check` in the project root
2. Analyze the output for errors and warnings
3. Fix any issues found

**Example:**
```bash
cargo check --all-targets
```

This skill is part of the rust-toolkit plugin.
