---
slug: codewhale-hq-codewhale-crates-skills-assets-skills-forget
name: forget
tagline: Help the user remove a stored fact using Codewhale's Context Lens when
  they ask to forget or delete a memory.
summary: Forgetting belongs to the user's Context Lens controls. The remember
  tool supports append and revise candidates only; it cannot submit a deletion.
  Do not invent a removal proposal or claim one is pending.
categories:
  - agent-frameworks
tags:
  - agent-client-protocol
  - agent-orchestration
  - ai-agent
  - ai-coding
status: active
quality_percentile: 83
selection_reason: quality_percentile
first_seen: 2026-11-02
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: codewhale-hq/Codewhale
  subpath: crates/skills/assets/skills/forget
  official_vendor: false
  license: MIT
signals:
  stars: 41253
  last_commit: 2026-12-14T11:32:45Z
  stars_delta_7d: 36
  stars_growth_pct: 0.1
  trending_score: 36.03
  velocity_source: snapshot_delta
  sparkline_4w:
    - 41194
    - 41218
    - 41217
    - 41253
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: codewhale-hq/Codewhale
  path: crates/skills/assets/skills/forget/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:12.208Z
  truncated: false
type: agent_skill
skill:
  skill_name: forget
  description: Help the user remove a stored fact using Codewhale's Context Lens
    when they ask to forget or delete a memory.
  folder_path: crates/skills/assets/skills/forget
  extra_files: []
  pack_total_skills: 18
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: codewhale-hq-codewhale
---

# Forget
Persistent user memory is opt-in and off by default. `[memory] enabled = true`
or `backend = "native"` in `config.toml` turns it on; an explicit `backend`
overrides `enabled`. The memory tools (`remember`, `memory_search`) exist only
while it is on.

Forgetting belongs to the user's Context Lens controls. The `remember` tool
supports append and revise candidates only; it cannot submit a deletion.
Do not invent a removal proposal or claim one is pending.

1. Check whether persistent memory is enabled in this session. If the memory
   tools do not exist, not even behind `tool_search`, tell the user that
   persistent memory is disabled and which settings turn it on; do not direct
   them to nonexistent Context Lens tools or claim a stored fact exists.
2. Otherwise, identify the fact the user wants removed, quoting stored text
   only when it is actually available. Do not claim a fact exists merely because
   it was mentioned in the conversation.
3. Direct the user to select that fact in Context Lens and use its forget
   action. If the host has no Context Lens (for example, a terminal-only
   session), say that this action is unavailable there; do not substitute direct
   edits to memory files or a fake tool call.
4. State that nothing has been deleted until the control reports completion.
   Verify removal when the host exposes that evidence; otherwise attribute the
   confirmation to the user.

Do not overwrite memory with an empty or contradictory note to simulate deletion.
Removing stored memory does not erase the existing conversation or its history.
