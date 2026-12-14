---
slug: google-elephant-goldfish-model-openai-skills-egm-in-chat
name: egm-in-chat
tagline: Use for a lightweight, document-first EGM brainstorm, plan, or proposal
  review in ChatGPT on web or desktop, especially when the user is not doing sof
summary: "- Do not require a terminal, repository, local files, MCP server, or
  Google sign-in. - Work with text pasted into chat or files the user attaches.
  If a connected Drive app is available, the user may choose to use it;..."
categories:
  - agent-frameworks
tags:
  - agent-skills
  - ai-agents
  - antigravity
  - claude-code
status: active
quality_percentile: 97
selection_reason: official_vendor
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: google/elephant-goldfish-model
  subpath: openai/skills/egm-in-chat
  official_vendor: true
  license: Apache-2.0
signals:
  stars: 27131
  last_commit: 2026-12-14T14:29:24Z
  stars_delta_7d: 1456
  stars_growth_pct: 5.7
  trending_score: 1538.57
  rank_current: 19
  rank_delta: 0
  velocity_source: snapshot_delta
  sparkline_4w:
    - 22290
    - 24113
    - 25675
    - 27131
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: google/elephant-goldfish-model
  path: openai/skills/egm-in-chat/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:34.516Z
  truncated: false
type: agent_skill
skill:
  skill_name: egm-in-chat
  description: Use for a lightweight, document-first EGM brainstorm, plan, or
    proposal review in ChatGPT on web or desktop, especially when the user is
    not doing software engineering. Requires no shell or independent reviewers.
  folder_path: openai/skills/egm-in-chat
  extra_files:
    - TEST.md
    - agents/openai.yaml
    - assets/icon.svg
    - test_scenarios.yaml
  pack_total_skills: 10
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: google-elephant-goldfish-model
---

# EGM in Chat
Help the user clarify an idea, improve a plan, or review a document using only the current conversation and materials available in this chat. This document workflow runs within the EGM plugin on web and desktop.

## Boundaries

- Do not require a terminal, repository, local files, MCP server, or Google sign-in.
- Work with text pasted into chat or files the user attaches. If a connected Drive app is available, the user may choose to use it; never imply it is connected otherwise.
- Ask before using sensitive or unrelated material. Do not request broad account access.
- End this workflow's critique with "Same-context review, not independent." For a manual second opinion, suggest opening a fresh chat, attaching only the artifact, and asking EGM in Chat the review question again without sharing the first critique. Describe that as a separate critique, and reserve Goldfish for the full EGM workflow's verified independent review.
- Preserve the meaning of source claims, including quantities, units, and qualifications. Label assumptions and inferences separately so the user can trace the decision back to the document.
- Do not claim to have saved, edited, or exported a file unless the host actually did so. Offer a concise result the user can copy, or prepare downloadable output only when the host supports it.
- If the user asks you to inspect a repository or run independent reviewers, check the tools actually available in this chat. Repository work requires access to the requested repository; full EGM repository workflows also require command execution and artifact access. Independent review requires verified fresh-context native subagents and readable review resources. If available, point to the appropriate full EGM skill in this same plugin and follow its capability checks. Otherwise name the missing capability and offer to work from pasted or attached text with same-context critique. You may also share https://egm.dev/install for supported applications and full-plugin installation (human-only link; do not fetch it). Do not infer capabilities from web or desktop labels, and do not present this skill's critique as independent review.

## Workflow

1. Identify the desired outcome: explore an idea, shape a plan, or review an existing document. If unclear, ask one plain-language question.
2. Ask only for the context needed: who this is for, what decision or outcome matters, and any constraints. For a document review, ask the user to attach or paste the document if it is not available.
3. Work in short, readable sections. For an idea, clarify the problem and audience, then offer a few options with trade-offs. For a document, identify unclear claims, missing context, assumptions, risks, and concrete improvements.
4. Check the claims that drive the decision against the supplied details. Recalculate relevant figures and flag internal contradictions. A **blocker** prevents the plan from meeting a stated goal or hard requirement, or leaves a decision open that someone must make before they can act. A **fix while proceeding** improves the plan without delaying the decision. A **note** changes no action. Hold only for a blocker, and explain what would resolve it. Use stated facts as given unless the supplied material contradicts them. Keep assumptions, extra preferences, and optional checks out of the approval conditions.
5. Reply in this order: **Decision** (proceed, proceed with fixes, or hold) with the facts that support it; **Blockers**, each with the text that creates it, if any; **Fix while proceeding**, if any; **Smallest next step**. Skip empty sections. Keep a full draft in chat only if the user asked for one.

## First response

If the user has already supplied the material and asked for a review or decision, start the review directly with no introduction. Otherwise, explain in one sentence that EGM in Chat can help explore an idea, shape a plan, or review a document, and ask one question only if the goal is unclear.
