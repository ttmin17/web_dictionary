---
slug: yetone-magpie-internal-skillscan-testdata-clean
name: pdf-tools
tagline: Extract text and tables from PDF files, merge and split them. Use when
  the user works with .pdf files.
summary: For tables, see reference/tables.md. The pypdf documentation is at
  https://pypdf.readthedocs.io/en/stable/ if a page needs more than this.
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
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: yetone/magpie
  subpath: internal/skillscan/testdata/clean
  official_vendor: false
  license: MIT
signals:
  stars: 48693
  last_commit: 2026-12-14T16:57:41Z
  stars_delta_7d: 2219
  stars_growth_pct: 4.8
  trending_score: 2324.95
  velocity_source: snapshot_delta
  sparkline_4w:
    - 40312
    - 43531
    - 46474
    - 48693
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: yetone/magpie
  path: internal/skillscan/testdata/clean/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:27.717Z
  truncated: false
type: agent_skill
skill:
  skill_name: pdf-tools
  description: Extract text and tables from PDF files, merge and split them. Use
    when the user works with .pdf files.
  folder_path: internal/skillscan/testdata/clean
  extra_files:
    - reference/tables.md
    - scripts/merge.py
  pack_total_skills: 11
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: yetone-magpie
---

# PDF tools
## Quick start

```python
from pypdf import PdfReader

reader = PdfReader("document.pdf")
for page in reader.pages:
    print(page.extract_text())
```

## Merging

Run the bundled script:

```bash
python scripts/merge.py out.pdf a.pdf b.pdf
```

<!-- markdownlint-disable MD013 -->

For tables, see [reference/tables.md](https://github.com/yetone/magpie/blob/main/internal/skillscan/testdata/clean/reference/tables.md). The pypdf
documentation is at https://pypdf.readthedocs.io/en/stable/ if a page
needs more than this.

When you are done, show the user the path of the file you wrote.

Requirements: `pip install pypdf pdfplumber`.
