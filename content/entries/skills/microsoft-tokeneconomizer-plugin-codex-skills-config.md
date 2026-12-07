---
slug: microsoft-tokeneconomizer-plugin-codex-skills-config
name: config
tagline: "Show or change TokenEconomizer's settings: turn micro-skills, tool
  pruning or the loop guard on or off, or tune them, for this repository or
  (with --g"
summary: The extensionless te file is a shell script. Use the Python launcher
  recorded by the hook.
categories:
  - coding-agents
tags:
  - agentic-ai
  - agentic-coding
  - ai-coding
  - ai-coding-assistant
status: active
quality_percentile: 96
selection_reason: official_vendor
first_seen: 2026-11-16
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: microsoft/TokenEconomizer
  subpath: plugin/codex-skills/config
  official_vendor: true
  license: MIT
signals:
  stars: 8443
  last_commit: 2026-12-01T06:30:32Z
  stars_delta_7d: 188
  stars_growth_pct: 2.3
  trending_score: 192.28
  rank_current: 69
  rank_delta: -8
  velocity_source: snapshot_delta
  sparkline_4w:
    - 6819
    - 7990
    - 8255
    - 8443
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: microsoft/TokenEconomizer
  path: plugin/codex-skills/config/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:37.069Z
  truncated: false
type: agent_skill
skill:
  skill_name: config
  description: >
    Show or change TokenEconomizer's settings: turn micro-skills, tool pruning
    or the loop guard on or off, or tune them, for this repository or (with
    --global) every repository. Use when the user asks to configure, enable or
    disable TokenEconomizer or one of its mechanisms.
  folder_path: plugin/codex-skills/config
  extra_files: []
  pack_total_skills: 5
  is_pack_primary: true
  clients:
    - codex
  pack_slug: microsoft-tokeneconomizer
---

# TokenEconomizer: config
Run the block for your shell from the repository root.

## Windows PowerShell

The extensionless `te` file is a shell script. Use the Python launcher recorded by the hook.

```powershell
$root = if ($env:TOKENECONOMIZER_HOME) { $env:TOKENECONOMIZER_HOME } else { Join-Path $HOME '.tokeneconomizer' }
$meta = Join-Path $root 'bin\te.json'
if (-not (Test-Path -LiteralPath $meta -PathType Leaf)) {
    throw "Missing $meta. Start a new Codex session in this repository to initialize TokenEconomizer."
}
$launcher = Get-Content -LiteralPath $meta -Encoding UTF8 -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
& $launcher.python -X utf8 $launcher.bootstrap cli --host codex --cwd (Get-Location).Path config show
```

## Bash or sh

```sh
"${TOKENECONOMIZER_HOME:-$HOME/.tokeneconomizer}/bin/te" --host codex --cwd "$(pwd)" config show
```

Use `show` unless the user asked to change a setting; then `set KEY=VALUE ...` or `unset KEY ...`, adding `--global` only if they asked for every repository. Show the output verbatim in a code block; if a setting was rejected, say why in one sentence.

Changing a setting (`set`, `unset`) writes TokenEconomizer's own state under `~/.tokeneconomizer`, outside the workspace, which the sandbox keeps read-only: run that command with `sandbox_permissions` set to `"require_escalated"` and a one-line `justification`, so that Codex asks the user to approve it. `show` reads only and needs no approval.

The command reads and writes only TokenEconomizer's own state (under `~/.tokeneconomizer`); it
makes no model call. If it reports that the launcher does not exist, the plugin has not run in a session yet:
ask the user to start a new Codex session in this repository first.
