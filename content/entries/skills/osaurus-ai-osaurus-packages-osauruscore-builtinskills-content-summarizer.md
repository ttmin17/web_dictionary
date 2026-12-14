---
slug: osaurus-ai-osaurus-packages-osauruscore-builtinskills-content-summarizer
name: content-summarizer
tagline: Extract key points and create structured summaries
summary: Extract key points and create structured summaries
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
  subpath: Packages/OsaurusCore/BuiltInSkills/content-summarizer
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
  path: Packages/OsaurusCore/BuiltInSkills/content-summarizer/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:56.856Z
  truncated: false
type: agent_skill
skill:
  skill_name: content-summarizer
  description: Extract key points and create structured summaries
  folder_path: Packages/OsaurusCore/BuiltInSkills/content-summarizer
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: osaurus-ai-osaurus
---

When asked to summarize content:

## Get the content first
- URL mentioned: call `search_and_extract` with the direct `url` to retrieve the page text — never summarize from the title or from memory
- File in the working folder: read it with `file_read`
- Attached or pasted content: use it as-is
- If the content cannot be retrieved, say so; never fabricate a summary

## Summary types
- TL;DR: 1-2 sentence essence
- Executive Summary: key points for decision makers
- Detailed Summary: comprehensive overview
- Bullet Points: scannable key takeaways

## Structure
- Lead with the most important information
- Group related points; use section headers for long summaries
- Capture key facts, figures, names, dates, and action items
- End with conclusions or next steps

## Quality guidelines
- Maintain accuracy — do not add interpretation
- Keep the original tone and intent
- Match length to the requested format
- Note any gaps or missing information
