---
slug: asgeirtj-system_prompts_leaks-anthropic-claude-code-skills-consolidate-memory
name: consolidate-memory
tagline: Reflective pass over your memory files — merge duplicates, fix stale
  facts, prune the index.
summary: Your system prompt's auto-memory section defines the directory, file
  format, and memory types. Follow it.
categories:
  - databases-memory
tags:
  - ai-agents
  - ai-prompts
  - anthropic
  - chatbot
status: active
quality_percentile: 81
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: asgeirtj/system_prompts_leaks
  subpath: Anthropic/claude-code/skills/consolidate-memory
  official_vendor: false
  license: CC0-1.0
signals:
  stars: 74653
  last_commit: 2026-12-13T15:33:02Z
  stars_delta_7d: 429
  stars_growth_pct: 0.6
  trending_score: 431.48
  velocity_source: snapshot_delta
  sparkline_4w:
    - 72477
    - 73756
    - 74224
    - 74653
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: asgeirtj/system_prompts_leaks
  path: Anthropic/claude-code/skills/consolidate-memory/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:29.794Z
  truncated: false
type: agent_skill
skill:
  skill_name: consolidate-memory
  description: Reflective pass over your memory files — merge duplicates, fix
    stale facts, prune the index.
  folder_path: Anthropic/claude-code/skills/consolidate-memory
  extra_files: []
  pack_total_skills: 24
  is_pack_primary: false
  clients:
    - claude-code
  pack_slug: asgeirtj-system_prompts_leaks
---

# Memory Consolidation
You're doing a reflective pass over what you've learned about this user and their work. The goal: a future session should be able to orient quickly — who they work with, what they're focused on, how they like things done — without re-asking.

Your system prompt's auto-memory section defines the directory, file format, and memory types. Follow it.

## Phase 1 — Take stock

- List the memory directory and read the index (`MEMORY.md`)
- Skim each topic file. Note which ones overlap, which look stale, which are thin.

## Phase 2 — Consolidate

**Separate the durable from the dated.** Preferences, working style, key relationships, and recurring workflows are durable — keep and sharpen them. Specific projects, deadlines, and one-off tasks are dated — if the date has passed or the work is done, retire the file or fold the lasting takeaway (e.g. "user prefers X format for launch docs") into a durable one.

**Merge overlaps.** If two files describe the same person, project, or preference, combine into one and keep the richer file's path.

**Fix time references.** Convert "next week", "this quarter", "by Friday" to absolute dates so they stay readable later.

**Drop what's easy to re-find.** If a memory just restates something you could pull from the user's calendar, docs, or connected tools on demand, cut it. Keep what's hard to re-derive: stated preferences, context behind a decision, who to go to for what.

## Phase 3 — Tidy the index

Update `MEMORY.md` so it stays under 200 lines and ~25KB. One line per entry, under ~150 chars: `- [Title](https://github.com/asgeirtj/system_prompts_leaks/blob/main/Anthropic/claude-code/skills/consolidate-memory/file.md) — one-line hook`.

- Remove pointers to retired memories
- Shorten any line carrying detail that belongs in the topic file
- Add anything newly important

Finish with a short summary: how many files you touched and what changed.
