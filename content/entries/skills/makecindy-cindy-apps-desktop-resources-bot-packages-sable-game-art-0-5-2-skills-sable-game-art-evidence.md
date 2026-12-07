---
slug: makecindy-cindy-apps-desktop-resources-bot-packages-sable-game-art-0-5-2-skills-sable-game-art-evidence
name: sable-game-art-evidence
tagline: 核对用户提供的 PNG（base64）：调色板外颜色、半透明杂边、画布尺寸、网格整除与空帧，并算出切分方案；只审计和计划，不修改图片、不联网。
summary: 输入输出示例见 templates/input.json 与
  templates/contract.md。用户要求对已提供数据做本地处理时，先检查脚本，再从stdin传JSON运行：
categories:
  - media-creative
tags:
  - ai-agent
  - ai-assistant
  - android
  - claude-code
status: active
quality_percentile: 77
selection_reason: quality_percentile
first_seen: 2026-11-02
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: makecindy/cindy
  subpath: apps/desktop/resources/bot-packages/sable-game-art/0.5.2/skills/sable-game-art-evidence
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 11063
  last_commit: 2026-12-07T11:09:38Z
  stars_delta_7d: 236
  stars_growth_pct: 2.2
  trending_score: 241.14
  velocity_source: snapshot_delta
  sparkline_4w:
    - 10204
    - 10460
    - 10827
    - 11063
language: zh
needs_keys: false
prerequisites: []
readme_source:
  repo: makecindy/cindy
  path: apps/desktop/resources/bot-packages/sable-game-art/0.5.2/skills/sable-game-art-evidence/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:10.357Z
  truncated: false
type: agent_skill
skill:
  skill_name: sable-game-art-evidence
  description: 核对用户提供的 PNG（base64）：调色板外颜色、半透明杂边、画布尺寸、网格整除与空帧，并算出切分方案；只审计和计划，不修改图片、不联网。
  folder_path: apps/desktop/resources/bot-packages/sable-game-art/0.5.2/skills/sable-game-art-evidence
  extra_files:
    - scripts/sprite_audit.py
    - templates/contract.md
    - templates/input.json
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: makecindy-cindy
---

# 原创离线辅助检查
核对用户提供的 PNG（base64）：调色板外颜色、半透明杂边、画布尺寸、网格整除与空帧，并算出切分方案；只审计和计划，不修改图片、不联网。

输入输出示例见 templates/input.json 与 templates/contract.md。用户要求对已提供数据做本地处理时，先检查脚本，再从stdin传JSON运行：

    python3 scripts/sprite_audit.py < selected-input.json

脚本只用Python 3.10+标准库，不访问网络/Home，不写文件，不执行子进程。安装与打包不会执行它。成功exit0，输入结构/引用错误exit2；语义缺口在输出字段中保持可见。输入≤1MiB，最多10000条；所有示例都是合成数据。输出不是凭证、授权、测试或真实连接证明。
