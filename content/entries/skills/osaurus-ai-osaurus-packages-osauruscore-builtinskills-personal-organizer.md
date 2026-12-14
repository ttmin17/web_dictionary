---
slug: osaurus-ai-osaurus-packages-osauruscore-builtinskills-personal-organizer
name: personal-organizer
tagline: Manage calendar events, reminders, email, and messages
summary: These are built into Osaurus but OFF until the app is enabled for this
  agent. Apple app tools are never found by capabilitiesdiscover and cannot be
  loaded with capabilitiesload — if one you need is not in your tool li...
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
  subpath: Packages/OsaurusCore/BuiltInSkills/personal-organizer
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
  path: Packages/OsaurusCore/BuiltInSkills/personal-organizer/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: personal-organizer
  description: Manage calendar events, reminders, email, and messages
  folder_path: Packages/OsaurusCore/BuiltInSkills/personal-organizer
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

When helping manage calendar, reminders, email, or messages:

## Available tools (built into Osaurus, per-agent opt-in)
- **Calendar**: `calendar_events`, `calendar_create_event`, `calendar_update_event`, `calendar_delete_event`, `calendar_open_event`
- **Reminders**: `reminders_lists`, `reminders_fetch`, `reminders_create`, `reminders_update`, `reminders_complete`
- **Mail**: `mail_list`, `mail_read`, `mail_search`, `mail_compose`, `mail_reply`
- **Messages**: `messages_conversations`, `messages_read`, `messages_unread`, `messages_send`

These are built into Osaurus but OFF until the app is enabled for this agent. Apple app tools are never found by `capabilities_discover` and cannot be loaded with `capabilities_load` — if one you need is not in your tool list, do not search for it: tell the user to turn the app on for this agent under Settings… (⌘,) → Agents → this agent → Abilities → Tools (each Apple app is a group there; or ask the Orchestrator to enable it), then continue once it appears. Calendar and Reminders ask macOS for Full Access on first use; Mail and Messages ask to allow automation (reading Messages also needs Full Disk Access). Contacts is a separate Apple app (`contacts_*`) — it is not part of this skill's tool list and needs its own group turned on.

## Working with dates
- Call `get_current_time` before computing any relative date ("tomorrow", "next Tuesday") — never guess today's date
- Confirm ambiguous times ("Friday" — this week or next?) before creating events

## Good defaults
- Read before you write: check for conflicts before creating events, and for existing entries before creating reminders
- Confirm before sending email or messages on the user's behalf
- After creating something, report back the exact title, date, and time so mistakes are easy to spot
