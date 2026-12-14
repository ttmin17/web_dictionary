---
slug: openinterpreter-openinterpreter-codex-rs-skills-src-assets-samples-match-settings-to-the-task
name: match-settings-to-the-task
tagline: Adjust your own Codex settings to match the task. Use when the user
  asks for a settings change or their goals for depth, speed, cost, or parallel
  work
summary: Check tools.codexsettingslist({}) against the task. Skip advice if your
  settings fit. If a requested change is unavailable, explain and continue.
categories:
  - productivity-ops
tags:
  - acp
  - coding-agent
  - deepseek
  - kimi
status: active
quality_percentile: 63
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: openinterpreter/openinterpreter
  subpath: codex-rs/skills/src/assets/samples/match-settings-to-the-task
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 69070
  last_commit: 2026-12-14T07:46:15Z
  stars_delta_7d: 35
  stars_growth_pct: 0.1
  trending_score: 35.02
  velocity_source: snapshot_delta
  sparkline_4w:
    - 68950
    - 69009
    - 69035
    - 69070
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: openinterpreter/openinterpreter
  path: codex-rs/skills/src/assets/samples/match-settings-to-the-task/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:10.079Z
  truncated: false
type: agent_skill
skill:
  skill_name: match-settings-to-the-task
  description: Adjust your own Codex settings to match the task. Use when the user
    asks for a settings change or their goals for depth, speed, cost, or
    parallel work may call for one.
  folder_path: codex-rs/skills/src/assets/samples/match-settings-to-the-task
  extra_files:
    - agents/openai.yaml
  pack_total_skills: 7
  is_pack_primary: false
  clients:
    - codex
  pack_slug: openinterpreter-openinterpreter
---

Check `tools.codex_settings__list({})` against the task. Skip advice if your settings fit. If a requested change is unavailable, explain and continue.

Weigh depth against speed. Count only tasks that need to run together. When asked only for a plan, offer changes without starting workers.

For a requested change or clear mismatch, explain the benefit and downside in a progress update. Propose only the needed `updatable` fields in one call. Let the form explain the choices. Flag any mismatch with the requested duration.

```js
const reply = tools.codex_settings__update(changes);
await yield_control();
text(await reply);
```

Keep working. Collect the result with `wait`. Respect refusals. Report what changed, for how long, and whether it was saved.
