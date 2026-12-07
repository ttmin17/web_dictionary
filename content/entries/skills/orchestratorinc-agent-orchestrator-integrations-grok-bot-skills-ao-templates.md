---
slug: orchestratorinc-agent-orchestrator-integrations-grok-bot-skills-ao-templates
name: ao-templates
tagline: 'Saved prompts with {variables} for work the user starts often: run,
  list, save and suggest them. Use for "run <template>", "my templates", "save
  this '
summary: Follow the ao-rules skill. Run only the template the user names.
categories:
  - agent-frameworks
tags:
  - agent-fleet
  - agent-ide
  - agent-orchestration
  - agent-swarm
status: active
quality_percentile: 77
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: OrchestratorInc/agent-orchestrator
  subpath: integrations/grok-bot/skills/ao-templates
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 15548
  last_commit: 2026-12-07T11:10:17Z
  stars_delta_7d: 235
  stars_growth_pct: 1.5
  trending_score: 238.61
  velocity_source: snapshot_delta
  sparkline_4w:
    - 14784
    - 15040
    - 15313
    - 15548
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: OrchestratorInc/agent-orchestrator
  path: integrations/grok-bot/skills/ao-templates/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:10.363Z
  truncated: false
type: agent_skill
skill:
  skill_name: ao-templates
  description: 'Saved prompts with {variables} for work the user starts often:
    run, list, save and suggest them. Use for "run <template>", "my templates",
    "save this as a template", and when the user sends the same kind of request
    again and again.'
  folder_path: integrations/grok-bot/skills/ao-templates
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: orchestratorinc-agent-orchestrator
---

Follow the ao-rules skill. Run only the template the user names.

Templates live on the box in `/workspace/ao-bot/templates.md`, one section each:
````
## <name>
purpose: <one line>
host: <host, or ask>
project: <project id, or ask>
send-to: orchestrator | worker
status: suggested | active
```
<prompt with {vars}>
```
````

- **Run**: match the name loosely and fill each `{var}` from the message. Ask for any that are missing. A host or project in the message overrides the template's. `send-to: orchestrator` (the default) goes through ao-orchestrator with the filled prompt as the request. `worker` starts one worker (ao-actions).
- **List**: name, purpose, host, project and status, one line each.
- **Save**: turn the given prompt, or a session's first request (ao-proof "The ask"), into a template with `{vars}` for the parts that change. Show it; write it after an OK.
- **Suggest**: when the user sends the same kind of request three or more times, offer a template with `status: suggested`. Once per kind.
- Edit or remove a template only when the user asks. Never put a key or password in a template.
