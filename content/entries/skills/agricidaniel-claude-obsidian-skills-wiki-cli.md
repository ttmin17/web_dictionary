---
slug: agricidaniel-claude-obsidian-skills-wiki-cli
name: wiki-cli
tagline: Detect and use the official Obsidian command-line interface as a
  read-only vault transport; use for wiki-cli, Obsidian CLI, Obsidian read,
  Obsidian se
summary: "Resolve the installed product root from this skill's own location, not
  from the vault or current working directory:"
categories:
  - productivity-ops
tags:
  - agent-skills
  - ai-note-taking
  - ai-second-brain
  - claude-code
status: active
quality_percentile: 65
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: AgriciDaniel/claude-obsidian
  subpath: skills/wiki-cli
  official_vendor: false
  license: MIT
signals:
  stars: 17145
  last_commit: 2026-12-13T12:46:36Z
  stars_delta_7d: 133
  stars_growth_pct: 0.8
  trending_score: 134.04
  velocity_source: snapshot_delta
  sparkline_4w:
    - 17012
    - 17145
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: AgriciDaniel/claude-obsidian
  path: skills/wiki-cli/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:43.331Z
  truncated: false
type: agent_skill
skill:
  skill_name: wiki-cli
  description: Detect and use the official Obsidian command-line interface as a
    read-only vault transport; use for wiki-cli, Obsidian CLI, Obsidian read,
    Obsidian search, vault transport, which transport, transport detection,
    backlinks, tags, or Obsidian command line. Route general vault Q&A to
    wiki-query and BM25 indexing or reranking to wiki-retrieve. Mutations always
    go through the claude-obsidian transaction core.
  folder_path: skills/wiki-cli
  extra_files: []
  pack_total_skills: 16
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: agricidaniel-claude-obsidian
---

# Obsidian CLI read transport
Use this skill only to detect transport and read or search a selected vault.
The official executable is `obsidian`; binary presence alone does not prove it
is usable.

Resolve the installed product root from this skill's own location, not from the
vault or current working directory:

```bash
PRODUCT_ROOT=/absolute/path/to/installed/claude-obsidian
DETECT_TRANSPORT="$PRODUCT_ROOT/scripts/detect-transport.sh"
test -f "$DETECT_TRANSPORT"
```

Every `../wiki/references/` link in this file resolves the same way, relative
to this skill's own directory under `$PRODUCT_ROOT`, never relative to the
selected vault's `wiki/` directory.

## Detect safely

Probe without persisting host state:

```bash
bash "$DETECT_TRANSPORT" --peek --vault "$VAULT"
```

Trust `available.cli.usable`, not merely `present` or exit status. A supported
CLI can still be unavailable because the Obsidian app is not running, command
line access is disabled, or its response is an error. Use filesystem reads as
the portable fallback.

Persist a refreshed `.vault-meta/transport.json` only when the user or setup
workflow asks for a transport snapshot:

```bash
bash "$DETECT_TRANSPORT" --force --vault "$VAULT"
```

That file is derived runtime configuration, not knowledge content. Preserve a
valid `manual_override` recorded by the detector.

## Read and search

Run official CLI commands from the selected vault so Obsidian resolves the
correct workspace. Confirm supported syntax with the installed CLI before
relying on optional commands. Typical read-only forms are:

```bash
(cd "$VAULT" && obsidian read path="$NOTE")
(cd "$VAULT" && obsidian search query="$QUERY")
```

Always double-quote `"$NOTE"` and `"$QUERY"`, pass key-value form (`path=` /
`query=`) or `--` where supported, and reject untrusted vault titles or queries
starting with `-` that could be interpreted as CLI options.

Use read-only commands for backlinks, tags, or Bases results only when the
detector reports the CLI ready. Otherwise read files under `$VAULT` directly
and use `rg` for search. Reject absolute note arguments, traversal, symlinks, or
resolved paths outside the selected vault.

## Mutation boundary

Do not use CLI create, write, append, property-set, daily-append, move, rename,
or delete commands. Do not replace those commands with direct filesystem
writes. Any knowledge or configuration change must be expressed as one
reviewed transaction through the portable core; see
[operation transactions](https://github.com/AgriciDaniel/claude-obsidian/blob/main/skills/wiki-cli/../wiki/references/operation-transactions.md).

Transport choice never changes mutation semantics. The CLI is an optional read
surface, not a lock manager, transaction engine, or Git checkpoint mechanism.

## Checkpoint

Observe actual capability, think about the least complex read transport, verify
that every resolved path stays in the vault, and accept filesystem fallback
when the CLI is not ready.
