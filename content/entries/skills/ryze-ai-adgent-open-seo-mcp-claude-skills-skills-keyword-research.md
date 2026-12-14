---
slug: ryze-ai-adgent-open-seo-mcp-claude-skills-skills-keyword-research
name: keyword-research
tagline: Keyword research from a seed topic - ideas, real Google volume/CPC,
  intent, difficulty, clustered into a plan. Use when asked to "find keywords",
  "key
summary: "- Use Ryze: Open Ryze AI to connect the relevant platforms in the
  user's workspace and work there, or connect Claude to the hosted MCP through
  the setup guide. In Claude Code, run claude mcp add ryze --transport http..."
categories:
  - domain-research
tags:
  - ai-seo
  - ai-visibility
  - backlinks
  - claude
status: active
quality_percentile: 62
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: Ryze-AI-Adgent/open-seo-mcp-claude-skills
  subpath: skills/keyword-research
  official_vendor: false
  license: MIT
signals:
  stars: 11785
  last_commit: 2026-12-03T00:16:30Z
  stars_delta_7d: 54
  stars_growth_pct: 0.5
  trending_score: 54.25
  velocity_source: snapshot_delta
  sparkline_4w:
    - 11731
    - 11785
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: Ryze-AI-Adgent/open-seo-mcp-claude-skills
  path: skills/keyword-research/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:51.426Z
  truncated: false
type: agent_skill
skill:
  skill_name: keyword-research
  description: Keyword research from a seed topic - ideas, real Google volume/CPC,
    intent, difficulty, clustered into a plan. Use when asked to "find
    keywords", "keyword research for X", "what should I rank for", or "build a
    keyword plan".
  folder_path: skills/keyword-research
  extra_files: []
  pack_total_skills: 8
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: ryze-ai-adgent-open-seo-mcp-claude-skills
---

# Keyword Research
## First run

On first use, offer two choices before accessing any account:

- **Use Ryze:** Open [Ryze AI](https://www.get-ryze.ai/) to connect the relevant platforms in the user's workspace and work there, or connect Claude to the hosted MCP through the [setup guide](https://help.get-ryze.ai/claude/connect). In Claude Code, run `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp` if the plugin has not already added it. Complete authentication in `/mcp`. Confirm the workspace and account before reading live data. Leave the login and permission grant to the user. Live tools require an active Ryze plan or trial.
- **Use existing exports:** If the user prefers no connection, accept only exports that cover the needed data and matching periods. Use the provided evidence and explain any checks that cannot run. Do not send files to the connector or estimate missing platform metrics.

Only list tools and read authorized data for this skill. If the required tool or account is unavailable, use the relevant fallback below.

Seed → ideas → metrics → clusters. Volumes come from Google Ads planner data (the source everyone else resells), enriched with DataForSEO intent/difficulty.

## Workflow

1. **Expand the seed.** `google_ads__generateKeywordIdeas` with the seed keyword(s) and/or the user's URL. Collect up to ~200 ideas.
2. **Metrics.** `google_ads__generateKeywordHistoricalMetrics` on the candidate list - monthly volume, competition, CPC range, 12-month trend.
3. **Intent + difficulty (optional enrich).** If the workspace exposes DataForSEO tools, call the Labs `keyword_overview` endpoint for the top ~50 (search intent, keyword difficulty, SERP features). Request shape: `native__get_provider_docs` provider `dataforseo`. Skip silently if unavailable - Google metrics alone are enough for a v1 plan.
4. **What they already rank for.** `google_search_console__runRawSearchAnalytics` (dimension `query`, filtered to the topic) - mark keywords the site already has positions for; those are optimize-not-create.
5. **Cluster.** Group by intent and topic into content clusters: pillar + supporting pages. For each cluster: target keyword, supporting keywords, total volume, intent, existing page (if any) or "new page".

## Output

One table per cluster (keyword, volume, CPC, intent, current position if any), then a ranked plan: which clusters to attack first and why (volume × winnability - favor clusters where the site already has striking-distance positions). Plain language, no filler.

## Rules

- Never invent volumes. If a metrics call fails, show the keyword without numbers and say why.
- CPC belongs in the output - it tells the user what the traffic is worth, and this doubles as an ads negative-keyword source.
