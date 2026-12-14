---
slug: nukeop-nuclear-packages-player-src-tauri-skills-nuclear-history
name: history
tagline: Read listening history and stats in Nuclear through MCP tools. Use this
  skill when a user asks what they have been listening to, wants recent plays, t
summary: '- History.getSummary: Use first for general questions ("what have I
  been listening to?"). Returns plain text with total listening time and
  numbered top artists, albums, and tracks. - History.getEntries: Paged plays
  (n...'
categories:
  - media-creative
tags:
  - desktop-app
  - linux
  - mac
  - music
status: active
quality_percentile: 83
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: nukeop/nuclear
  subpath: packages/player/src-tauri/skills/nuclear-history
  official_vendor: false
  license: AGPL-3.0
signals:
  stars: 19166
  last_commit: 2026-12-13T01:13:35Z
  stars_delta_7d: 54
  stars_growth_pct: 0.3
  trending_score: 54.15
  velocity_source: snapshot_delta
  sparkline_4w:
    - 19112
    - 19166
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: nukeop/nuclear
  path: packages/player/src-tauri/skills/nuclear-history/SKILL.md
  branch: master
  fetched_at: 2026-12-14T17:03:47.686Z
  truncated: false
type: agent_skill
skill:
  skill_name: history
  description: Read listening history and stats in Nuclear through MCP tools. Use
    this skill when a user asks what they have been listening to, wants recent
    plays, top artists, albums, or tracks, or wants to build a playlist from
    their listening history.
  folder_path: packages/player/src-tauri/skills/nuclear-history
  extra_files:
    - references/api-reference.md
  pack_total_skills: 6
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: nukeop-nuclear
---

# Listening history and stats
The `nuclear` skill explains the four MCP tools and discovery workflow. Call `describe_type` to inspect any parameter type or return type.

## Picking a method

- **`History.getSummary`**: Use first for general questions ("what have I been listening to?"). Returns plain text with total listening time and numbered top artists, albums, and tracks.
- **`History.getEntries`**: Paged plays (newest first) with flat metadata fields (`title`, `artists`, `albumTitle`, `provider`, `providerId`, `startedAt`, `msPlayed`); missing fields are `null`.
- **`History.getTopArtists` / `History.getTopAlbums` / `History.getTopTracks`**: Top lists for a range `{ from, to }` matched by play start time. One day is `86400000` ms; use `from: 0` for all time.

## Recipes

### Summarize listening

Valid periods are `"week"` (7d), `"month"` (30d), `"year"` (365d), and `"all"` (from the start of history). `limit` defaults to `10`.

```json
call { "method": "History.getSummary", "params": { "period": "month", "limit": 5 } }
```

### Recent plays

```json
call { "method": "History.getEntries", "params": { "page": { "limit": 20, "offset": 0 } } }
```

### Make a playlist from history

History results contain flat metadata rather than playable `Track` objects, so resolve each item with `Metadata.search` before calling `Playlists.addTracks` or `Queue.addToQueue`:

```json
call { "method": "History.getTopTracks", "params": { "range": { "from": 1767225600000, "to": 1769903999999 }, "limit": 10 } }
call { "method": "Metadata.search", "params": { "params": { "query": "Example Band Sample Song", "types": ["tracks"], "limit": 5 } } }
call { "method": "Playlists.createPlaylist", "params": { "name": "Top Picks" } }
call { "method": "Playlists.addTracks", "params": { "playlistId": "<playlist-id>", "tracks": ["<matched Track objects>"] } }
```

## Reference

For all `History` methods, see [api-reference.md](https://github.com/nukeop/nuclear/blob/master/packages/player/src-tauri/skills/nuclear-history/references/api-reference.md).
