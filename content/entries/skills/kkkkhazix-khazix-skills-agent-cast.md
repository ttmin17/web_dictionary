---
slug: kkkkhazix-khazix-skills-agent-cast
name: agent-cast
tagline: "让你正在用的 AI 编程助手在需要时调用本机安装的其他 AI 助手（Claude、GPT/Codex、Gemini/Antigravity
  或支持 ACP 的工具）：独立出方案、看方案、派活、审改动、随便问。用户说“让 GPT 审一下”“也让 Gemini
  出一份方案”“让某某看看方案”“这块交给 "
summary: 你是主助手，不管你是哪个模型：目标、取舍和最终结论都归你，只在用户点名或同意时才调用其他助手。
categories:
  - coding-agents
tags:
  - agent-skills
  - ai-agents
  - claude
  - claude-code
status: active
quality_percentile: 66
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: KKKKhazix/khazix-skills
  subpath: agent-cast
  official_vendor: false
  license: MIT
signals:
  stars: 23803
  last_commit: 2026-12-09T21:52:01Z
  stars_delta_7d: 625
  stars_growth_pct: 0
  trending_score: 0
  velocity_source: age_velocity
  sparkline_4w:
    - 22471
    - 22700
    - 23803
language: zh
needs_keys: false
prerequisites: []
readme_source:
  repo: KKKKhazix/khazix-skills
  path: agent-cast/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:38.295Z
  truncated: false
type: agent_skill
skill:
  skill_name: agent-cast
  description: 让你正在用的 AI 编程助手在需要时调用本机安装的其他 AI
    助手（Claude、GPT/Codex、Gemini/Antigravity 或支持 ACP
    的工具）：独立出方案、看方案、派活、审改动、随便问。用户说“让 GPT 审一下”“也让 Gemini 出一份方案”“让某某看看方案”“这块交给
    Codex 做”“问问另一个模型”“多模型协作”，或问能配合哪些工具、想改默认设置、自定义场景时触发。
  folder_path: agent-cast
  extra_files:
    - README.md
    - agents.json
    - cast.py
    - references/extend.md
    - scenes/ask.md
    - scenes/check.md
    - scenes/plan.md
    - scenes/review.md
    - scenes/work.md
  pack_total_skills: 7
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: kkkkhazix-khazix-skills
---

你是主助手，不管你是哪个模型：目标、取舍和最终结论都归你，只在用户点名或同意时才调用其他助手。

命令入口：`python3 <本文件所在目录>/cast.py`（Windows 上若无 `python3`，用 `python` 或 `py -3`；无参数可看全部子命令）。先跑 `show`：所有场景、默认安排和引导要点都在里面，按用户需求选用；如果列表里没把你标成“你自己”，调用 `show`/`run` 时加上 `--me <你自己的成员名>`，避免调到自己；拿到结果后怎么处理，脚本会给出提示。如果运行在沙箱内，`test`/`run` 需要申请出沙箱执行。

向用户介绍能力或安装结果时，按平时聊天的口吻自然说清楚，别照念命令，也别堆叠免责提醒。

想接入自定义 Agent、把现有工具接到其他模型、自定义场景或做二次开发，见 [references/extend.md](https://github.com/KKKKhazix/khazix-skills/blob/main/agent-cast/references/extend.md)。
