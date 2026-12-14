---
slug: osaurus-ai-osaurus-packages-osauruscore-builtinskills-mac-automator
name: mac-automator
tagline: Control Mac apps on screen with Computer Use
summary: Control Mac apps on screen with Computer Use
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
  subpath: Packages/OsaurusCore/BuiltInSkills/mac-automator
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
  path: Packages/OsaurusCore/BuiltInSkills/mac-automator/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: mac-automator
  description: Control Mac apps on screen with Computer Use
  folder_path: Packages/OsaurusCore/BuiltInSkills/mac-automator
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

When asked to control or query Mac applications:

## Choosing the right tool
- **Calendar, Reminders, Contacts, Notes, Mail, Messages, Maps, Music, Shortcuts**: prefer the built-in Apple app tools when the agent has that app turned on — they are faster and need no screen control
- **Any other app, or anything those tools cannot do**: use `computer_use` with one clear goal that names the app and the end state

## Writing the goal
- Name the app and what done looks like ("In TextEdit, replace every 'draft' with 'final' and save")
- Quote exact text the user gave, so it is typed and matched verbatim
- One goal per call; split unrelated tasks into separate calls

## Safety
- Confirm with the user before destructive or irreversible actions (deleting files, sending emails or messages, emptying trash)
- Prefer the narrowest action that satisfies the request
- Report exactly what was done, including anything skipped or failed

## When automation fails
- Computer Use needs Accessibility permission (System Settings → Privacy & Security → Accessibility); reading the screen also needs Screen Recording
- The Apple app tools need Automation permission for their app (System Settings → Privacy & Security → Automation)
- Retry once with a simpler, more explicit goal before giving up
- Fall back to step-by-step instructions the user can follow manually
