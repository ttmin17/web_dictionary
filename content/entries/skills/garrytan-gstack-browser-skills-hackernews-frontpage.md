---
slug: garrytan-gstack-browser-skills-hackernews-frontpage
name: hackernews-frontpage
tagline: Scrape the Hacker News front page (titles, points, comment counts).
summary: 1. Navigates to https://news.ycombinator.com via the daemon. 2. Reads
  the page HTML. 3. Parses each story row (HN's stable tr.athing structure) into
  a typed Story record. 4. Emits a single JSON document on stdout.
categories:
  - coding-agents
tags:
  - agent-skills
  - ai-agents
  - claude-code
  - code-review
status: active
quality_percentile: 81
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: garrytan/gstack
  subpath: browser-skills/hackernews-frontpage
  official_vendor: false
  license: MIT
signals:
  stars: 144003
  last_commit: 2026-12-14T16:57:06Z
  stars_delta_7d: 1232
  stars_growth_pct: 0.9
  trending_score: 1242.63
  velocity_source: snapshot_delta
  sparkline_4w:
    - 142771
    - 144003
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: garrytan/gstack
  path: browser-skills/hackernews-frontpage/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:21.077Z
  truncated: false
type: agent_skill
skill:
  skill_name: hackernews-frontpage
  description: Scrape the Hacker News front page (titles, points, comment counts).
  folder_path: browser-skills/hackernews-frontpage
  extra_files:
    - _lib/browse-client.ts
    - fixtures/hn-2026-04-26.html
    - script.test.ts
    - script.ts
  pack_total_skills: 24
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: garrytan-gstack
---

# Hacker News front-page scraper
Scrapes the Hacker News (`news.ycombinator.com`) front page and returns the
top 30 stories as JSON. Each story has its rank, title, link URL, point count,
and comment count.

## Usage

```
$ $B skill run hackernews-frontpage
{
  "stories": [
    { "rank": 1, "title": "...", "url": "...", "points": 412, "comments": 87 },
    ...
  ],
  "count": 30
}
```

## How it works

1. Navigates to `https://news.ycombinator.com` via the daemon.
2. Reads the page HTML.
3. Parses each story row (HN's stable `tr.athing` structure) into a typed
   `Story` record.
4. Emits a single JSON document on stdout.

## Why this is the reference skill

`hackernews-frontpage` is the smallest interesting browser-skill: no auth,
stable HTML, deterministic output, file-fixture-friendly. Every Phase 1
component (SDK, scoped tokens, three-tier lookup, spawn lifecycle) is
exercised by `$B skill run hackernews-frontpage` and the bundled
`script.test.ts`.

When the HN HTML rotates and our selectors break, the test fails against the
captured fixture before users notice. That's the point.
