---
slug: harnessmd-munder-difflin-resources-skills-md-fetch-summarize
name: md-fetch-summarize
tagline: |-
  Fetch a URL and return a concise markdown summary of its content.
  Read-only: no files are written; the summary is returned as output only.
  Use when as
summary: Given a URL, fetch its content and return a concise markdown summary.
categories:
  - agent-frameworks
tags:
  - agent-harness
  - agent-orchestration
  - agent-team
  - agentic-ai
status: active
quality_percentile: 75
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: HarnessMD/munder-difflin
  subpath: resources/skills/md-fetch-summarize
  official_vendor: false
  license: MIT
signals:
  stars: 10482
  last_commit: 2026-12-04T05:28:44Z
  stars_delta_7d: 274
  stars_growth_pct: 2.7
  trending_score: 281.35
  velocity_source: snapshot_delta
  sparkline_4w:
    - 9576
    - 9700
    - 10208
    - 10482
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: HarnessMD/munder-difflin
  path: resources/skills/md-fetch-summarize/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:44.623Z
  truncated: false
type: agent_skill
skill:
  skill_name: md-fetch-summarize
  description: >
    Fetch a URL and return a concise markdown summary of its content.

    Read-only: no files are written; the summary is returned as output only.

    Use when asked to "fetch and summarize", "summarize this URL", "what does

    this page say", or "get the content of <url>".

    Proactively suggest when the user pastes a URL and asks what it contains.
    (munder-difflin)
  folder_path: resources/skills/md-fetch-summarize
  extra_files: []
  pack_total_skills: 17
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: harnessmd-munder-difflin
---

## Fetch & Summarize

Given a URL, fetch its content and return a concise markdown summary.

Steps:
1. Fetch the page with `WebFetch` (or `Bash` with `curl -sL <url> | head -200` as a fallback).
2. Extract the main content — ignore nav, footer, ads, and boilerplate.
3. Return a structured summary with:
   - **Title** (the page's `<title>` or heading)
   - **One-paragraph overview** of what the page is about
   - **Key points** as a bullet list (max 5)
   - **Source** — the URL fetched

Do not save or write the fetched content anywhere. Return the summary directly.
