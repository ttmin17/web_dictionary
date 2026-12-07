---
slug: makecindy-cindy-apps-desktop-resources-bot-packages-apple-search-ads-review-0-5-2-skills-apple-search-ads-review-evidence
name: apple-search-ads-review-evidence
tagline: 按广告组汇总用户导出的搜索词数据并对照每次安装成本目标，归并重复词，列出否定词和精确词候选；缺项保持未知，不联网、不估算、不操作广告账户。
summary: 输入输出示例见 templates/input.json 与
  templates/contract.md。用户要求对已提供数据做本地处理时，先检查脚本，再从stdin传JSON运行：
categories:
  - productivity-ops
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
  subpath: apps/desktop/resources/bot-packages/apple-search-ads-review/0.5.2/skills/apple-search-ads-review-evidence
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
  path: apps/desktop/resources/bot-packages/apple-search-ads-review/0.5.2/skills/apple-search-ads-review-evidence/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:10.356Z
  truncated: false
type: agent_skill
skill:
  skill_name: apple-search-ads-review-evidence
  description: 按广告组汇总用户导出的搜索词数据并对照每次安装成本目标，归并重复词，列出否定词和精确词候选；缺项保持未知，不联网、不估算、不操作广告账户。
  folder_path: apps/desktop/resources/bot-packages/apple-search-ads-review/0.5.2/skills/apple-search-ads-review-evidence
  extra_files:
    - scripts/asa_terms.py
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
按广告组汇总用户导出的搜索词数据并对照每次安装成本目标，归并重复词，列出否定词和精确词候选；缺项保持未知，不联网、不估算、不操作广告账户。

输入输出示例见 templates/input.json 与 templates/contract.md。用户要求对已提供数据做本地处理时，先检查脚本，再从stdin传JSON运行：

    python3 scripts/asa_terms.py < selected-input.json

脚本只用Python 3.10+标准库，不访问网络/Home，不写文件，不执行子进程。安装与打包不会执行它。成功exit0，输入结构/引用错误exit2；语义缺口在输出字段中保持可见。输入≤1MiB，最多10000条；所有示例都是合成数据。输出不是凭证、授权、测试或真实连接证明。
