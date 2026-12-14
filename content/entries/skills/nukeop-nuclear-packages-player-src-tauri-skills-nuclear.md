---
slug: nukeop-nuclear-packages-player-src-tauri-skills-nuclear
name: nuclear
tagline: Core guide for the Nuclear music player MCP tools. Use this skill when
  you start using Nuclear MCP tools, need to discover domains, methods, or data
  t
summary: Use the Domain.method format for method names in methoddetails and call.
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
  subpath: packages/player/src-tauri/skills/nuclear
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
  path: packages/player/src-tauri/skills/nuclear/SKILL.md
  branch: master
  fetched_at: 2026-12-14T17:03:47.686Z
  truncated: false
type: agent_skill
skill:
  skill_name: nuclear
  description: Core guide for the Nuclear music player MCP tools. Use this skill
    when you start using Nuclear MCP tools, need to discover domains, methods,
    or data types, pass parameters to call, or list and inspect music providers.
    Read this skill first for any task that controls Nuclear.
  folder_path: packages/player/src-tauri/skills/nuclear
  extra_files:
    - references/types.md
  pack_total_skills: 6
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: nukeop-nuclear
---

# Control Nuclear through MCP
Nuclear exposes four MCP tools that control the music player. There are three tools that handle discovery, and one tool for executing methods.

## Tools

| Tool | Input | Purpose |
|------|-------|---------|
| `list_methods` | `{ domain: string }` | List the methods in a domain |
| `method_details` | `{ method: string }` | Get the parameters, types, and return type of a method |
| `describe_type` | `{ type: string }` | Get the JSON shape of a data type |
| `call` | `{ method: string, params: object }` | Execute a method |

Use the `Domain.method` format for method names in `method_details` and `call`.

## Available domains

Nuclear groups its API into 12 domains. Separate domain skills cover the methods and recipes for each area:

| Domain | Skill | Description |
|--------|-------|-------------|
| `Providers` | `nuclear` | List and inspect the registered music providers. |
| `Queue` | `nuclear-playback` | Add, remove, and reorder tracks. Navigate the queue. Get the queue and its play order. |
| `Playback` | `nuclear-playback` | Play, pause, stop, and seek. Get the playback state. Set volume, mute, shuffle, and repeat. |
| `Playlists` | `nuclear-library` | Create, edit, delete, and import playlists. Save the queue. Manage playlist folders. |
| `Favorites` | `nuclear-library` | Add, remove, and check favorite tracks, albums, and artists. |
| `History` | `nuclear-history` | Read listening history, listening stats, and plain-text listening summaries. |
| `Metadata` | `nuclear-discover` | Search for music. Fetch artist bios, albums, and top tracks. |
| `Dashboard` | `nuclear-discover` | Fetch top tracks, top artists, top albums, editorial playlists, and new releases. |
| `Lyrics` | `nuclear-discover` | Fetch the lyrics of a track. |
| `Navigation` | `nuclear-ui` | Open a page of the player. Go back and forward. Get the current page. |
| `Views` | `nuclear-ui` | Add custom TSX pages to the left sidebar. |
| `Windows` | `nuclear-ui` | Register TSX components, open desktop windows, send messages, and close windows. |

## Discovery workflow

Discover a method before you call it. Do not guess parameter names or types.

1. Call `list_methods` with a domain to list its methods.
2. Call `method_details` with `Domain.method` to get the parameter names, parameter types, and return type.
3. If a parameter or return type is complex (for example, `Track`), call `describe_type` to get its fields.
4. Call `call` with the method name and a `params` object.

```text
list_methods { domain: "Queue" }
  -> getQueue, getCurrentItem, addToQueue, addNext, clearQueue, ...

method_details { method: "Queue.addToQueue" }
  -> params: [{ name: "tracks", type: "Track[]" }], returns: "void"

describe_type { type: "Track" }
  -> { title: string, artists: ArtistCredit[], source: ProviderRef, ... }

call { method: "Queue.addToQueue", params: { tracks: [...] } }
```

## Parameter passing

- Pass parameters as a JSON object with named fields, not as positional arguments.
- If a method has no parameters, omit `params` or pass `{}`.
- If a method returns `void`, `call` returns `null`.
- If `call` fails, it returns an error that describes the cause: unknown domain, unknown method, or missing parameter.

## Providers

Most `Metadata` methods, `Dashboard` methods, and `Lyrics.getLyricsForTrack` accept an optional `providerId` parameter. Use the `Providers` domain to find available providers first.

| Method | Params | Returns | Description |
|--------|--------|---------|-------------|
| `Providers.list` | `kind?: string` | `ProviderDescriptor[]` | List all registered providers, optionally filtered by kind (`metadata`, `streaming`, `lyrics`, `dashboard`). |
| `Providers.get` | `id: string, kind: string` | `ProviderDescriptor \| undefined` | Get a specific provider by ID and kind. |

### Find a provider first

Call `Providers.list` to see the available providers for a kind:

```text
call { method: "Providers.list", params: { kind: "metadata" } }
```

The result is an array of `ProviderDescriptor` objects with `id`, `kind`, `name`, and optional `pluginId` fields. Pass the `id` value as the `providerId` parameter in subsequent calls.

To inspect one provider, call `Providers.get`:

```text
call { method: "Providers.get", params: { id: "musicbrainz", kind: "metadata" } }
```

## Reference

For all data types returned by `describe_type`, see [types.md](https://github.com/nukeop/nuclear/blob/master/packages/player/src-tauri/skills/nuclear/references/types.md).
