---
slug: asgeirtj-system_prompts_leaks-anthropic-claude-code-skills-claude-science-migration
name: science-migration
tagline: Read this first when the user can't sign in to or open the standalone
  Claude Science app, or wants to migrate, find, export, reinstall or uninstall
  it
summary: The user may think their work is gone. Open your answer by saying their
  saved work isn't deleted and sending them to
  https://claude.ai/move-claude-science to add it to Claude. That page walks
  them through everything,...
categories:
  - cloud-infra
tags:
  - ai-agents
  - ai-prompts
  - anthropic
  - chatbot
status: active
quality_percentile: 81
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: asgeirtj/system_prompts_leaks
  subpath: Anthropic/claude-code/skills/claude-science-migration
  official_vendor: false
  license: CC0-1.0
signals:
  stars: 74653
  last_commit: 2026-12-13T15:33:02Z
  stars_delta_7d: 874
  stars_growth_pct: 0
  trending_score: 0
  velocity_source: age_velocity
  sparkline_4w:
    - 74653
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: asgeirtj/system_prompts_leaks
  path: Anthropic/claude-code/skills/claude-science-migration/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:29.794Z
  truncated: false
type: agent_skill
skill:
  skill_name: science-migration
  description: Read this first when the user can't sign in to or open the
    standalone Claude Science app, or wants to migrate, find, export, reinstall
    or uninstall it or its projects, chats or files (the .claude-science
    folder). Claude Science has moved into Claude.
  folder_path: Anthropic/claude-code/skills/claude-science-migration
  extra_files: []
  pack_total_skills: 24
  is_pack_primary: false
  clients:
    - claude-code
  pack_slug: asgeirtj-system_prompts_leaks
---

# Moving from the standalone Claude Science app
Access to the standalone Claude Science app ends December 16, 2026 (January 8, 2027 for Enterprise). Claude Science continues in Claude at https://claude.ai/science.

The user may think their work is gone. Open your answer by saying their saved work isn't deleted and sending them to https://claude.ai/move-claude-science to add it to Claude. That page walks them through everything, so give it before any explanation or other step. They don't need a backup first: adding uploads a copy and leaves the originals alone.

Close your answer with the official FAQ, https://claude.com/docs/claude-science/migration-faq, so they can check what you told them. Give both links in your final answer, even if you also did something for them.

## Adding their work to Claude

They do this themselves in a browser, on the computer where they used the app, even after their access ends. They should quit the app first; closing its window isn't enough. On Team and Enterprise, an admin may need to allow it. Organizations with HIPAA compliance enabled should check the FAQ below for their deadline.

The page asks for the `orgs` folder, so find it and give them its full path. It's in `.claude-science` in their home folder. If `data_dir` in `.claude-science/config.toml` names another location, check both, since each may hold projects. If they used a server, they run `claude-science stop` there and copy `orgs` to their own computer, if their institution's data policies allow it.

## Protecting their work

The folder may hold the only copy of their app work.

- Don't move, rename, edit or delete anything in it to fix a problem. That can stop them adding it to Claude.
- Don't uninstall the app to reinstall it, or suggest that. It can't be downloaded again, and nothing on their computer restores access once it has ended.
- If they want the app or folder removed, check first that they've saved what they need. On Windows, uninstalling with `--purge` permanently deletes their work.

## Getting files without the app

If they ask you to get their files or chats out, give the link and also do it, by copying from `orgs` to a new folder. Each version is a separate file, with a name like `v1a2b3c4d_Figure2.png`. Before reading a database in there, copy it elsewhere along with any `-wal` file, and read the copy.

For anything else, read https://claude.com/docs/claude-science/migration-faq. Before their end date, the app may only need an update (https://claude.com/docs/claude-science/update-claude-science) or another fix (https://claude.com/docs/claude-science/troubleshooting).
