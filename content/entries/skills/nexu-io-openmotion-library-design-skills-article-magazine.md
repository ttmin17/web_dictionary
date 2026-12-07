---
slug: nexu-io-openmotion-library-design-skills-article-magazine
name: article-magazine
tagline: Huashu / huashu-md-html-inspired magazine article layout for turning
  Markdown or notes into a polished long-form HTML essay.
summary: "【模板: 杂志文章】 - 顶部 hero: 大标题 (text-5xl/6xl) + 可选副标题 + 作者 / 阅读时间 / 日期元数据。
  - 正文: 单栏, 最大宽度约 700px, 居中。段落 text-lg leading-relaxed text-neutral-700
  dark:text-neutral-300。 - H2 / H3 标题用 serif 字体, 让正文与标题有视觉对比。 - 引用块使用左侧粗
  accent..."
categories:
  - media-creative
tags:
  - agent-skills
  - ai-agents
  - animation
  - claude-code
status: active
quality_percentile: 89
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: nexu-io/openmotion
  subpath: library/design/skills/article-magazine
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 19030
  last_commit: 2026-12-07T11:10:47Z
  stars_delta_7d: 1294
  stars_growth_pct: 7.3
  trending_score: 1388.41
  velocity_source: snapshot_delta
  sparkline_4w:
    - 10016
    - 15562
    - 17736
    - 19030
language: zh
needs_keys: false
prerequisites: []
readme_source:
  repo: nexu-io/openmotion
  path: library/design/skills/article-magazine/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:05.118Z
  truncated: false
type: agent_skill
skill:
  skill_name: article-magazine
  description: Huashu / huashu-md-html-inspired magazine article layout for
    turning Markdown or notes into a polished long-form HTML essay.
  folder_path: library/design/skills/article-magazine
  extra_files:
    - example.html
    - example.md
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: nexu-io-openmotion
---

【模板: 杂志文章】
- 顶部 hero: 大标题 (text-5xl/6xl) + 可选副标题 + 作者 / 阅读时间 / 日期元数据。
- 正文: 单栏, 最大宽度约 700px, 居中。段落 `text-lg leading-relaxed text-neutral-700 dark:text-neutral-300`。
- H2 / H3 标题用 serif 字体, 让正文与标题有视觉对比。
- 引用块使用左侧粗 accent 色边线 + 斜体。
- 代码块: 圆角 + 深色背景 + 浅色文字, 显示语言标签。
- 列表项使用自定义 bullet（小方块 / accent 圆点）。
- 章节之间用 `<hr>` 分隔, 但样式做成中央居中的小 ornament。
- 文末加一个简单的 "如果觉得有用，欢迎转发" 行动卡片。
