---
slug: zenstory-ai-drama-skills-maintainers-skills-short-drama-knowhow
name: short-drama-knowhow
tagline: 【仅限仓库维护者显式调用，勿自动触发】在维护者授权的只读隔离会话中研读短剧项目材料与成片，提炼脱敏创作指南、按级验证规则或降级废止旧规则。绝不用于日常短剧创作、未授权取数或媒体生成。
summary: 通过定性研读理解编剧、漫剧团队与导演怎样把剧情构想落成可拍可用的制作文稿与成片，将可复用的创作经验整理成脱敏的公开指南，并及时清理过严或失效的旧教条。
categories:
  - media-creative
tags:
  - agent-skills
  - ai-short-drama
  - ai-video
  - aigc
status: active
quality_percentile: 79
selection_reason: quality_percentile
first_seen: 2026-07-16T16:11:19
last_updated: 2026-11-23T10:34:45.896Z
source:
  kind: github_repo
  repo: zenstory-ai/drama-skills
  subpath: maintainers/skills/short-drama-knowhow
  official_vendor: false
  license: MIT
signals:
  stars: 4816
  last_commit: 2026-11-22T07:28:17Z
  stars_delta_7d: 489
  stars_growth_pct: 11.3
  trending_score: 544.26
  rank_current: 43
  rank_delta: 7
  velocity_source: snapshot_delta
  sparkline_4w:
    - 3812
    - 3980
    - 4327
    - 4816
language: zh
needs_keys: false
prerequisites: []
readme_source:
  repo: zenstory-ai/drama-skills
  path: maintainers/skills/short-drama-knowhow/SKILL.md
  branch: main
  fetched_at: 2026-11-23T10:33:31.056Z
  truncated: false
type: agent_skill
skill:
  skill_name: short-drama-knowhow
  description: 【仅限仓库维护者显式调用，勿自动触发】在维护者授权的只读隔离会话中研读短剧项目材料与成片，提炼脱敏创作指南、按级验证规则或降级废止旧规则。绝不用于日常短剧创作、未授权取数或媒体生成。
  folder_path: maintainers/skills/short-drama-knowhow
  extra_files:
    - agents/openai.yaml
    - references/blind-forward-eval.md
    - references/cards-and-coverage.md
    - references/synthesis-and-promotion.md
  pack_total_skills: 13
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: zenstory-ai-drama-skills
---

# 短剧创作经验提炼与规则维护
> **维护者专用（仅限显式调用）**：本技能仅供仓库维护者主动点名调用，**禁止**任何宿主环境在普通短剧创作、写剧本或审稿请求下自动触发或隐式路由（不要仅依赖宿主配置文件约束）。日常短剧创作请使用公开 `skills/` 目录下的创作者技能。

通过定性研读理解编剧、漫剧团队与导演怎样把剧情构想落成可拍可用的制作文稿与成片，将可复用的创作经验整理成脱敏的公开指南，并及时清理过严或失效的旧教条。

## 授权与范围边界

- 仅在维护者主动调用本技能、且当前会话已提供明确授权的只读访问时，才读取非公开材料；连接方式、凭据、来源名称与内部研究记录只留在维护者指定的隔离工作区，严禁写入本技能目录、公开技能库、待公开草稿或测试样例。未获授权或无法确认只读时立即停止读取，仅用虚构样例演练。
- 在维护者明确授权的只读隔离会话内，除研读立项设定、大纲、剧本、视觉设定、提示词、分镜、剪辑与改稿等文字稿外，允许查看图像、音频、视频媒体以核对真实视听事实；本流程内不发起外部媒体生成任务，公开使用环境下绝不连接任何非公开来源，严禁将任何非公开媒体、原始文件名、项目专有词或原文词句抄出隔离区。

## 核心原则与分级验证

- **定性判断优先（硬门禁 vs 软门禁）**：题材语境、人物动机、信息差、表演细节、镜头意图与模型视听表现由 Agent 结合上下文与成片事实判断；脚本仅将 100% 确定性的机械/安全检查（ID 解析、路径与安全边界、时长算术、下游必需字段、隐私与凭据扫描）设为硬阻断 `ERROR`（`structural_invariant`），其余启发式提示与语义保真一律做成软门禁（`WARNING` 提醒复核或 `reviewed_invariant` 审稿），不拿出现频次或脆弱正则当硬门槛。
- **按规则等级分级验证**：按改动性质与规则等级分别把关：
  - **新增或收紧阻断级规则**（`structural_invariant` / `reviewed_invariant`）：必须完成脱敏核查、界定正反例边界，并按 [blind-forward-eval.md](https://github.com/zenstory-ai/drama-skills/blob/main/maintainers/skills/short-drama-knowhow/references/blind-forward-eval.md) 跑匿名对照样本与独立盲评；重大门禁增删同步记入仓库 `.agents/notes/` 决策笔记。
  - **新增或修订经验建议与风格选项**（`craft_default` / `taste_option`）：完成脱敏核查、写清适用条件与反例边界说明，并通过仓库回归测试即可合入对应阶段参考指南，默认不新增审稿扣分门禁。
  - **降级、收窄或废止过严/失效旧规则**：凭明确反例、真实成片反证或下游模型演进事实即可直接修改落地并通过现有测试，免跑双盲评测。

## 工作流

1. **确认只读授权与隔离区**：记清本轮目标（提炼新做法或清理旧规则）、可读范围与输出位置；涉及非公开项目时先确认只读隔离边界。
2. **研读项目材料与核对视听事实**：顺着立项设定 → 分集大纲 → 剧本 → 视觉设定与连戏记录 → 图片提示词 → 分镜 → 视频提示词 → 剪辑与改稿记录对照梳理，并在授权隔离区内按需核对参考图、音频或成片画面，按 [cards-and-coverage.md](https://github.com/zenstory-ai/drama-skills/blob/main/maintainers/skills/short-drama-knowhow/references/cards-and-coverage.md) 记录五项轻量研究要素。
3. **收紧边界与脱敏改写**：主动排查同题材例外、失灵反例与模型能力变化，按 [synthesis-and-promotion.md](https://github.com/zenstory-ai/drama-skills/blob/main/maintainers/skills/short-drama-knowhow/references/synthesis-and-promotion.md) 抹除来源特征、换全新题材与人物重编虚构示例，写成带适用前提与失效边界的草稿。
4. **按等级验证与合入维护**：按上节分级要求完成脱敏复核、必要的 [blind-forward-eval.md](https://github.com/zenstory-ai/drama-skills/blob/main/maintainers/skills/short-drama-knowhow/references/blind-forward-eval.md) 匿名盲评与仓库回归测试后合入，重大门禁与契约变更同步记入 `.agents/notes/`。
