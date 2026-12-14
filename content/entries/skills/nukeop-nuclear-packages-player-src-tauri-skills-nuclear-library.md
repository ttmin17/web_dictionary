---
slug: nukeop-nuclear-packages-player-src-tauri-skills-nuclear-library
name: library
tagline: "Create, edit, and organize playlists and folders, and manage favorite
  tracks, albums, and artists in Nuclear through MCP tools. Use this skill when
  a "
summary: Use Playlists methods to list, read, create, edit, import, and delete
  playlists.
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
  subpath: packages/player/src-tauri/skills/nuclear-library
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
  path: packages/player/src-tauri/skills/nuclear-library/SKILL.md
  branch: master
  fetched_at: 2026-12-14T17:03:47.686Z
  truncated: false
type: agent_skill
skill:
  skill_name: library
  description: Create, edit, and organize playlists and folders, and manage
    favorite tracks, albums, and artists in Nuclear through MCP tools. Use this
    skill when a user tells you to create or update a playlist, save the queue
    as a playlist, organize playlist folders, or add, remove, or list favorites.
  folder_path: packages/player/src-tauri/skills/nuclear-library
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

# Playlists and Favorites
The `nuclear` skill explains the four MCP tools and the discovery workflow. Call `describe_type` to get the fields of any data type.

## Playlists

Use `Playlists` methods to list, read, create, edit, import, and delete playlists.

```
call { method: "Playlists.getIndex" }
call { method: "Playlists.getPlaylist", params: { id: "playlist-id" } }
call { method: "Playlists.createPlaylist", params: { name: "My Playlist" } }
call {
  method: "Playlists.addTracks",
  params: { playlistId: "playlist-id", tracks: [...] }
}
call {
  method: "Playlists.removeTracks",
  params: { playlistId: "playlist-id", itemIds: ["item-1", "item-2"] }
}
```

- `Playlists.createPlaylist` returns the ID of the new playlist as a string.
- `Playlists.addTracks` returns the created `PlaylistItem[]` objects.
- `Playlists.removeTracks` takes playlist item IDs from `PlaylistItem.id`, not track IDs.
- `Playlists.reorderTracks` moves one track from index `from` to index `to`.
- `Playlists.importPlaylist` imports a full `Playlist` object and returns the new playlist ID.

To save the current queue as a playlist, call `Playlists.saveQueueAsPlaylist`:

```
call { method: "Playlists.saveQueueAsPlaylist", params: { name: "Queue Snapshot" } }
```

## Playlist folders

Use folder methods in `Playlists` to organize playlists into folders. A folder can contain only playlists. A folder cannot contain other folders.

```
call { method: "Playlists.getIndexTree" }
call { method: "Playlists.createFolder", params: { name: "Workouts" } }
call {
  method: "Playlists.movePlaylistToFolder",
  params: { playlistId: "playlist-id", folderId: "folder-id" }
}
call {
  method: "Playlists.saveQueueAsPlaylist",
  params: { name: "Cardio", folderId: "folder-id" }
}
```

- `Playlists.getIndexTree` returns the top level of the index in display order. Each item has `kind: "playlist"` or `kind: "folder"`.
- Each `PlaylistFolder` has its playlists in the `playlists` field.
- `Playlists.getIndex` returns a flat list of all playlists. The list also contains playlists in folders.
- `Playlists.createFolder` creates an empty folder at the end of the top level and returns the folder ID.
- `Playlists.renameFolder` changes the name of a folder by ID.
- To move a playlist to the end of the top level, call `Playlists.movePlaylistToFolder` without `folderId`.
- `Playlists.deleteFolder` does not delete the playlists in the folder. The playlists move to the position of the folder.
- If a folder ID or a playlist ID does not exist, the folder methods return an error.

## Favorites

Use `Favorites` methods to list, add, remove, and check favorite tracks, albums, and artists.

```
call { method: "Favorites.getTracks" }
call { method: "Favorites.addTrack", params: { track: <track object> } }
call {
  method: "Favorites.removeTrack",
  params: { source: { provider: "provider-id", id: "track-id" } }
}
call {
  method: "Favorites.isTrackFavorite",
  params: { source: { provider: "provider-id", id: "track-id" } }
}
```

- `Favorites.getTracks`, `Favorites.getAlbums`, and `Favorites.getArtists` return `FavoriteEntry[]` objects with `ref` and `addedAtIso` fields.
- Use `Favorites.addAlbum`, `Favorites.removeAlbum`, and `Favorites.isAlbumFavorite` for albums.
- Use `Favorites.addArtist`, `Favorites.removeArtist`, and `Favorites.isArtistFavorite` for artists.
- To remove or check a track, album, or artist, pass its `ProviderRef` in `source`.

## Reference

For the full list of methods in `Playlists` and `Favorites`, refer to [api-reference.md](https://github.com/nukeop/nuclear/blob/master/packages/player/src-tauri/skills/nuclear-library/references/api-reference.md).
