---
slug: stablyai-orca-skills-orca-plugin-authoring
name: plugin-authoring
tagline: "Build, debug, test, and publish Orca plugins end to end: app,
  terminal, and icon themes, syntaxes, language packs, custom editors, HTML or
  TSX compone"
summary: "- If the ORCACLICOMMAND environment variable is set, use its value.
  Orca exports it in sessions it starts when it knows their executable, such as
  WSL terminals and agent chats. - Otherwise, in a dev checkout whose ses..."
categories:
  - agent-frameworks
tags:
  - agent-ide
  - ai-agents
  - automation
  - bot
status: active
quality_percentile: 60
selection_reason: quality_percentile
first_seen: 2026-11-02
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: stablyai/orca
  subpath: skills/orca-plugin-authoring
  official_vendor: false
  license: MIT
signals:
  stars: 161962
  last_commit: 2026-12-07T11:04:37Z
  stars_delta_7d: 15544
  stars_growth_pct: 10.6
  trending_score: 17194.18
  velocity_source: snapshot_delta
  sparkline_4w:
    - 126156
    - 133739
    - 146418
    - 161962
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: stablyai/orca
  path: skills/orca-plugin-authoring/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:13:49.035Z
  truncated: false
type: agent_skill
skill:
  skill_name: plugin-authoring
  description: "Build, debug, test, and publish Orca plugins end to end: app,
    terminal, and icon themes, syntaxes, language packs, custom editors, HTML or
    TSX components sidebar panels, palette commands and shortcuts, and Node
    worker commands that react to workspace and agent events. Use when the user
    asks to make, change, fix, or ship an Orca plugin, to add a panel, command,
    theme, editor, or language to Orca, or works in a folder with an
    orca-plugin.json. Use `orca-cli` only to list, enable, or disable plugins
    that are already installed."
  folder_path: skills/orca-plugin-authoring
  extra_files: []
  pack_total_skills: 12
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: stablyai-orca
---

# Orca Plugin Authoring
This discovery stub loads the version-matched guide from the Orca executable used for this session.

## Resolve the CLI for this session

Choose the executable once and reuse it for every later command:

- If the `ORCA_CLI_COMMAND` environment variable is set, use its value. Orca exports it
  in sessions it starts when it knows their executable, such as WSL terminals and agent
  chats.
- Otherwise, in a dev checkout whose session exposes `ORCA_DEV_REPO_ROOT`, use `orca-dev`.
- Otherwise, on Linux outside an Orca-managed terminal, use `orca-ide`. Never run bare
  `orca` there — outside Orca's terminals it normally resolves to the
  GNOME Orca screen reader (`/usr/bin/orca`) and starts speech on the user's machine.
- Otherwise, use `orca`.

Below, `ORCA` is a placeholder for the executable you resolved. Substitute it before
running anything; do not create a shell variable or run `ORCA` literally. This works the
same way in POSIX shells, PowerShell, and cmd.exe.

If the selected executable cannot run, report its exact error and stop. Do not fall through
to another executable, which could silently target a different Orca build. Exception: on
Windows, when `ORCA_CLI_COMMAND` or `ORCA_TERMINAL_HANDLE` is set (Orca supplied the
executable), a sandboxed shell that reports it as not recognized or access denied before
Orca itself runs cannot read Orca's install. Re-run that command, and later Orca commands,
with escalated permissions before giving up.

## Load the version-matched guide before running Orca commands

```text
ORCA skills get orca-plugin-authoring
```

Run `skills get` as shown, without `--json`: `--json` packs the guide into one escaped line.
If your tool cuts the middle out of the guide, read only the missing line range rather than
loading the whole guide again. Prefer `--json` for other commands. Use the selected
executable's `--help` for commands or flags the guide does not cover. A
`runtime_unavailable` error is usually transient while Orca is busy or restarting: wait a
few seconds and retry the command. Before retrying a command that changes something, check
whether it already took effect, and reuse any request ID the error names. `ORCA open` can
bring Orca's window to the front over the user's work, so never run it to retry a failed
command. Run it only when the user asks, or when Orca is really not running:
`ORCA status --json` reports `result.app.running: false` and no `result.app.restarting`, or every command, `ORCA status`
included, still cannot connect after about 30 seconds of retries. If a command fails with
`runtime_access_denied`, your sandbox blocked the connection: re-run it with escalated
permissions, and do not run `ORCA open` or restart Orca. If `skills get` is unknown, explain
that updating Orca restores the guide; use `--help` for read-only discovery and do not guess
unsupported commands.
