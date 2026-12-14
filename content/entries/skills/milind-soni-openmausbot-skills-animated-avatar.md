---
slug: milind-soni-openmausbot-skills-animated-avatar
name: animated-avatar
tagline: Generate a looping mascot-style GIF for a bot's avatar when the person
  asks for one.
summary: The GIF is attached to the reply when the turn ends. To use it as the
  bot's picture, tell the person to download the GIF and choose Upload image in
  the bot's Identity settings. A GIF uses its own loop across the bot's...
categories:
  - cloud-infra
tags:
  - ai-agents
  - claude-code
  - codex
  - computer-use
status: active
quality_percentile: 76
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: milind-soni/OpenMausBot
  subpath: skills/animated-avatar
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 32326
  last_commit: 2026-12-14T16:57:44Z
  stars_delta_7d: 1206
  stars_growth_pct: 3.9
  trending_score: 1252.74
  rank_current: 23
  rank_delta: -9
  velocity_source: snapshot_delta
  sparkline_4w:
    - 27013
    - 29219
    - 31120
    - 32326
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: milind-soni/OpenMausBot
  path: skills/animated-avatar/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:34.651Z
  truncated: false
type: agent_skill
skill:
  skill_name: animated-avatar
  description: Generate a looping mascot-style GIF for a bot's avatar when the
    person asks for one.
  folder_path: skills/animated-avatar
  extra_files:
    - manifest.json
  pack_total_skills: 12
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: milind-soni-openmausbot
---

# Animated avatar
For an explicit animated-avatar request, call `generate_image` with a square GIF and an English prompt. Use the person's visual direction to design an original mascot. Keep the face centered and readable at sidebar size. Ask for a small looping motion, such as a blink or a wave, with stable framing, no flashing, and no text.

```json
{
  "prompt": "Square avatar of a friendly teal owl mascot. Simple background, clear silhouette, centered in a fixed frame with room for a circle crop. Make a seamless loop with a slow blink and a small head tilt. Keep the colors and shape stable throughout.",
  "aspect": "1:1",
  "format": "gif"
}
```

The GIF is attached to the reply when the turn ends. To use it as the bot's picture, tell the person to download the GIF and choose **Upload image** in the bot's **Identity** settings. A GIF uses its own loop across the bot's activity states.

GIF generation requires an OpenAI GPT-Image-2.6 model (Sunburst or Flare). If the tool is missing or reports an unsupported model, explain that requirement. Offer a still image if the person wants one.
