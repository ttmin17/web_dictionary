---
slug: thedotmack-claude-mem-plugin-skills-codex-setup
name: setup
tagline: Verify Claude-Mem in Codex Desktop after installation or when the user
  asks whether this Codex checkout captures and recalls memory. Run a synthetic
  c
summary: 1. From the checkout, run node "/scripts/codex-capture.cjs" --json.
  Resolve the plugin root two directories above the directory containing this
  loaded SKILL.md. This checker ships with the plugin and needs no npm down...
categories:
  - databases-memory
tags:
  - ai-agents
  - ai-memory
  - anthropic
  - artificial-intelligence
status: active
quality_percentile: 67
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: thedotmack/claude-mem
  subpath: plugin/skills/codex-setup
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 122892
  last_commit: 2026-12-14T16:30:24Z
  stars_delta_7d: 806
  stars_growth_pct: 0.7
  trending_score: 811.32
  velocity_source: snapshot_delta
  sparkline_4w:
    - 119184
    - 120752
    - 122086
    - 122892
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: thedotmack/claude-mem
  path: plugin/skills/codex-setup/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:24.127Z
  truncated: false
type: agent_skill
skill:
  skill_name: setup
  description: Verify Claude-Mem in Codex Desktop after installation or when the
    user asks whether this Codex checkout captures and recalls memory. Run a
    synthetic capture check and guide a separate fresh-chat recall check.
  folder_path: plugin/skills/codex-setup
  extra_files: []
  pack_total_skills: 17
  is_pack_primary: false
  clients:
    - codex
  pack_slug: thedotmack-claude-mem
---

# Verify Claude-Mem in Codex Desktop
Use a local Codex chat in the user's checkout or a disposable checkout they choose. If the chat is hosted or there is no checkout, explain that this check requires a local Codex checkout with the local memory worker available. Keep this exercise to one disposable file, one capture turn, and one fresh recall turn.

## Capture

1. From the checkout, run `node "<plugin root>/scripts/codex-capture.cjs" --json`. Resolve the plugin root two directories above the directory containing this loaded SKILL.md. This checker ships with the plugin and needs no npm download. If the shell cannot reach the local worker because loopback is restricted, request normal approval to retry that read-only check. An empty receipt can be normal before a test. If the check is unavailable, give the specific error. Some older workers support capture checks through their scoped records, so a missing pending count can be normal. If no hooks run, ask the user to review the Claude-Mem hooks through Codex and start a new chat after approval. Do not change trust settings.
2. Use a uniquely named temporary file in the selected checkout. Use an innocuous test decision with a distinctive project label and an arbitrary exact detail. Create a new file with the native edit tool. Never overwrite an existing file, include unrelated project content, or use the memory save tool. Give the normal observer a chance to process the edit. Use the project-level receipt for evidence.
3. Report separate evidence for the prompt, the native file action, and the observation. Re-run the packaged checker with `--json --session "<capture session ID>" --file "<temporary filename>" --fact "<exact synthetic detail>"`. The `fileObservation` field identifies an observation for that edit that contains the exact detail. A generic tool or observation receipt can describe a different action, so it does not verify the edit. If evidence is pending, report that and recheck after the turn ends in a separate chat. Avoid an unbounded wait.

## Fresh recall

Once a matching observation exists, remove only the temporary file you created. If the receipt is pending until the capture turn ends, leave it for removal after the observation is confirmed and before the recall check.

Finish the capture turn before checking readiness. In a follow-up turn or from a terminal in the same checkout, run the packaged checker with the capture session, filename and exact synthetic detail from step 3:

```bash
node "<plugin root>/scripts/codex-capture.cjs" --session "<capture session ID>" --file "<temporary filename>" --fact "<exact synthetic detail>" --startup --wait 30
```

Show the user the Claude-Mem recall readiness line from the checker. If it is still waiting for capture or startup context, report which evidence is pending. A timed-out check can be run again after the observer finishes. Only hand off to a fresh chat once the checker says Ready. Readiness means the worker's startup preview contains the exact file and detail. The fresh chat verifies delivery and recall.

Ask the user to start a new local Codex chat in the same checkout. Give them a ready-to-paste question that names the test label and asks for the exact detail and file. Keep the actual question free of both answers. Ask them to use only startup context, make no tool calls, and return UNKNOWN for details they did not receive.

Treat a correct no-tool response as automatic recall of the demonstrated detail. A title-level answer is partial recall. If the detail is missing, use the memory tool in a separate explicit-retrieval check and report that result separately. Setup is verified when the user has evidence for both capture and the result of a genuinely fresh recall turn.
