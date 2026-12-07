---
slug: yetone-magpie-internal-skillscan-testdata-docurl
name: gh-issues
tagline: Triage GitHub issues in the current repository with the GitHub REST API.
summary: Or run node scripts/triage.mjs OWNER/REPO.
categories:
  - agent-frameworks
tags:
  - ai-agents
  - chatgpt
  - claude
  - claude-code
status: active
quality_percentile: 67
selection_reason: quality_percentile
first_seen: 2026-12-07
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: yetone/magpie
  subpath: internal/skillscan/testdata/docurl
  official_vendor: false
  license: MIT
signals:
  stars: 46474
  last_commit: 2026-12-07T11:01:52Z
  stars_delta_7d: 2943
  stars_growth_pct: 6.8
  trending_score: 3141.97
  velocity_source: snapshot_delta
  sparkline_4w:
    - 37346
    - 40312
    - 43531
    - 46474
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: yetone/magpie
  path: internal/skillscan/testdata/docurl/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:13:53.087Z
  truncated: false
type: agent_skill
skill:
  skill_name: gh-issues
  description: Triage GitHub issues in the current repository with the GitHub REST API.
  folder_path: internal/skillscan/testdata/docurl
  extra_files:
    - scripts/triage.mjs
  pack_total_skills: 11
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: yetone-magpie
---

# GitHub issue triage
The GitHub REST API is documented at https://docs.github.com/en/rest. This
skill reads the token from `GITHUB_TOKEN`.

## List open issues

```bash
curl -s -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/OWNER/REPO/issues?state=open" | jq '.[].title'
```

Or run `node scripts/triage.mjs OWNER/REPO`.

After creating the PR, always show the user its URL:
https://github.com/<owner>/<repo>/pull/<number>

Every time you label an issue, print the issue number and the labels you added.

Install the GitHub CLI from https://cli.github.com if `gh` is missing.
