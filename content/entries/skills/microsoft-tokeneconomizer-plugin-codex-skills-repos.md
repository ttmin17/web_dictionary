---
slug: microsoft-tokeneconomizer-plugin-codex-skills-repos
name: repos
tagline: List every repository TokenEconomizer keeps state for (how each was
  identified, its agents and sessions, the checkouts seen), or merge one
  repository'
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
quality_percentile: 94
selection_reason: official_vendor
first_seen: 2026-11-16
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: microsoft/TokenEconomizer
  subpath: plugin/codex-skills/repos
  official_vendor: true
  license: MIT
signals:
  stars: 9128
  last_commit: 2026-12-01T06:30:32Z
  stars_delta_7d: 685
  stars_growth_pct: 8.1
  trending_score: 740.58
  velocity_source: snapshot_delta
  sparkline_4w:
    - 7990
    - 8255
    - 8443
    - 9128
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: microsoft/TokenEconomizer
  path: plugin/codex-skills/repos/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:12.909Z
  truncated: false
type: agent_skill
skill:
  skill_name: repos
  description: >
    List every repository TokenEconomizer keeps state for (how each was
    identified, its agents and sessions, the checkouts seen), or merge one
    repository's state into another. Use when the user asks which repositories
    TokenEconomizer tracks, why state looks split or missing, or asks to merge
    or migrate it.
  folder_path: plugin/codex-skills/repos
  extra_files: []
  pack_total_skills: 5
  is_pack_primary: false
  clients:
    - codex
  pack_slug: microsoft-tokeneconomizer
---

# TokenEconomizer: repos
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
& $launcher.python -X utf8 $launcher.bootstrap cli --host codex --cwd (Get-Location).Path repos list
```

## Bash or sh

```sh
"${TOKENECONOMIZER_HOME:-$HOME/.tokeneconomizer}/bin/te" --host codex --cwd "$(pwd)" repos list
```

Use `list` unless the user asked to `migrate`, or to `merge KEY [INTO]` (keys as the list shows them; INTO defaults to this repository). Never run `migrate` or `merge` unless the user asked for it. Show the output verbatim in a code block.

`migrate` and `merge` move state between repositories; that writes TokenEconomizer's own state under `~/.tokeneconomizer`, outside the workspace, which the sandbox keeps read-only: run that command with `sandbox_permissions` set to `"require_escalated"` and a one-line `justification`, so that Codex asks the user to approve it. `list` reads only and needs no approval.

The command reads and writes only TokenEconomizer's own state (under `~/.tokeneconomizer`);
it makes no model call, and a merge keeps the old state directory under
`~/.tokeneconomizer/merged/`. If it reports that the launcher does not exist, the plugin has
not run in a session yet: ask the user to start a new Codex session in this repository first.
