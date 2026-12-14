---
slug: ryze-ai-adgent-open-seo-mcp-claude-skills-skills-backlink-check
name: backlink-check
tagline: 'Backlink profile for any domain - referring domains, authority,
  anchors, new/lost links, and a side-by-side vs a competitor. Use when asked
  "check my '
summary: "- Use Ryze: Open Ryze AI to connect the relevant platforms in the
  user's workspace and work there, or connect Claude to the hosted MCP through
  the setup guide. In Claude Code, run claude mcp add ryze --transport http..."
categories:
  - browser-web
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
  subpath: skills/backlink-check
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
  path: skills/backlink-check/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:03:51.426Z
  truncated: false
type: agent_skill
skill:
  skill_name: backlink-check
  description: Backlink profile for any domain - referring domains, authority,
    anchors, new/lost links, and a side-by-side vs a competitor. Use when asked
    "check my backlinks", "backlink profile of X", "who links to them", or "link
    gap vs competitor".
  folder_path: skills/backlink-check
  extra_files: []
  pack_total_skills: 8
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: ryze-ai-adgent-open-seo-mcp-claude-skills
---

# Backlink Check
## First run

On first use, offer two choices before accessing any account:

- **Use Ryze:** Open [Ryze AI](https://www.get-ryze.ai/) to connect the relevant platforms in the user's workspace and work there, or connect Claude to the hosted MCP through the [setup guide](https://help.get-ryze.ai/claude/connect). In Claude Code, run `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp` if the plugin has not already added it. Complete authentication in `/mcp`. Confirm the workspace and account before reading live data. Leave the login and permission grant to the user. Live tools require an active Ryze plan or trial.
- **Use existing exports:** If the user prefers no connection, accept only exports that cover the needed data and matching periods. Use the provided evidence and explain any checks that cannot run. Do not send files to the connector or estimate missing platform metrics.

Only list tools and read authorized data for this skill. If the required tool or account is unavailable, use the relevant fallback below.

## Workflow

1. **Source.** Use the workspace's DataForSEO Backlinks tools (`native__get_provider_docs`, provider `dataforseo`, for exact request shapes): `summary` for the profile, `referring_domains` for the domain list, `anchors` for anchor distribution. If DataForSEO backlinks aren't exposed, fall back to a connected `ahrefs` or `semrush` provider; if neither, stop and say which connection is missing - never fabricate link counts.
2. **Target profile.** Pull summary + top ~100 referring domains by rank for the user's domain: total backlinks, referring domains, dofollow share, authority distribution.
3. **Competitor (if named).** Same pulls for the competitor. Compute the **link gap**: strong domains linking to them but not to the user - that's the outreach list.
4. **Quality read.** Flag: spammy anchor patterns (exact-match commercial anchors at scale), link velocity spikes, a profile dominated by low-authority domains.
5. **Traffic cross-check (own site only).** `google_analytics__runRawReport` - referral sessions by source; note which linking domains actually send visitors.

## Output

Verdict first (profile strength in one paragraph, and the gap vs the competitor if asked), then: profile summary table, top referring domains, anchor distribution, and - when a competitor was given - the link-gap outreach list (domain, authority, page linking to competitor). All third-party numbers labeled as index estimates.
