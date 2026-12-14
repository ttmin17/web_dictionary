---
slug: nukeop-nuclear-packages-player-src-tauri-skills-nuclear-playback
name: playback
tagline: Control playback and edit the queue in Nuclear through MCP tools. Use
  this skill when a user asks to play, pause, stop, seek, skip, change volume,
  mut
summary: Playback.getState returns { status, seek, duration }. The value of
  status is "playing", "paused", or "stopped". The unit of seek and duration is
  seconds.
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
  subpath: packages/player/src-tauri/skills/nuclear-playback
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
  path: packages/player/src-tauri/skills/nuclear-playback/SKILL.md
  branch: master
  fetched_at: 2026-12-14T17:03:47.686Z
  truncated: false
type: agent_skill
skill:
  skill_name: playback
  description: Control playback and edit the queue in Nuclear through MCP tools.
    Use this skill when a user asks to play, pause, stop, seek, skip, change
    volume, mute, toggle shuffle or repeat, or add, remove, reorder, or inspect
    queue items.
  folder_path: packages/player/src-tauri/skills/nuclear-playback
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

# Playback and Queue
This skill covers the `Queue` and `Playback` domains. The `nuclear` skill explains the four MCP tools and the discovery workflow. Call `describe_type` to inspect any type definition.

## Recipes

### Control playback

Call `Playback` transport methods to control audio playback:

```
call { method: "Playback.play" }
call { method: "Playback.pause" }
call { method: "Playback.toggle" }
call { method: "Playback.stop" }
call { method: "Playback.seekTo", params: { seconds: 90 } }
call { method: "Playback.getState" }
```

`Playback.getState` returns `{ status, seek, duration }`. The value of `status` is `"playing"`, `"paused"`, or `"stopped"`. The unit of `seek` and `duration` is seconds.

### Set volume, shuffle, and repeat

Call `Playback` state methods to read or change volume, mute, shuffle, and repeat:

```
call { method: "Playback.getVolume" }
call { method: "Playback.setVolume", params: { volume: 0.5 } }
call { method: "Playback.isMuted" }
call { method: "Playback.setMuted", params: { muted: true } }
call { method: "Playback.isShuffleEnabled" }
call { method: "Playback.setShuffleEnabled", params: { enabled: true } }
call { method: "Playback.getRepeatMode" }
call { method: "Playback.setRepeatMode", params: { mode: "all" } }
```

The `volume` parameter is a number from `0` (silent) to `1` (full volume). The `mode` parameter for `Playback.setRepeatMode` is `"off"`, `"all"` (repeat the queue), or `"one"` (repeat the current track).

With shuffle on, each queue item plays one time before any item plays again. `Queue.goToPrevious` moves to the item that played before. The sequence of items in `Queue.getQueue` does not change.

### Inspect and navigate the queue

Call `Queue.getQueue` to read the queue state. Call `Queue.getCurrentItem` to get only the current item:

```
call { method: "Queue.getQueue" }
call { method: "Queue.getCurrentItem" }
```

`Queue.getQueue` returns `{ items, currentIndex, playOrder }`. Each item has an `id`, a `track`, and a `status`. `currentIndex` is the position of the current item in `items`.

`playOrder` has `{ itemIds, currentIndex }`. `itemIds` lists every queue item ID in play sequence. `playOrder.currentIndex` is the position of the current item in `itemIds`. The IDs after it are the items that play next. With shuffle on, use `playOrder` instead of `currentIndex + 1` to find the next item.

Call `Queue.goToNext`, `Queue.goToPrevious`, `Queue.goToIndex`, or `Queue.goToId` to change the current item:

```
call { method: "Queue.goToNext" }
call { method: "Queue.goToPrevious" }
call { method: "Queue.goToIndex", params: { index: 0 } }
call { method: "Queue.goToId", params: { id: "item-id" } }
```

### Edit the queue

Call `Queue.addToQueue` to append `Track` objects to the end of the queue. Call `Queue.addNext` to insert tracks immediately after the current item. Call `Queue.addAt` to insert tracks at a specific index.

```
call { method: "Queue.addToQueue", params: { tracks: [<Track objects>] } }
call { method: "Queue.addNext", params: { tracks: [<Track objects>] } }
call { method: "Queue.addAt", params: { tracks: [<Track objects>], index: 0 } }
```

Call `Queue.reorder` to move an item. Call `Queue.removeByIds` or `Queue.removeByIndices` to remove items. Call `Queue.clearQueue` to empty the queue.

```
call { method: "Queue.reorder", params: { fromIndex: 2, toIndex: 0 } }
call { method: "Queue.removeByIds", params: { ids: ["item-id"] } }
call { method: "Queue.removeByIndices", params: { indices: [0, 1] } }
call { method: "Queue.clearQueue" }
```

## Reference

For all methods in `Queue` and `Playback`, see [api-reference.md](https://github.com/nukeop/nuclear/blob/master/packages/player/src-tauri/skills/nuclear-playback/references/api-reference.md).
