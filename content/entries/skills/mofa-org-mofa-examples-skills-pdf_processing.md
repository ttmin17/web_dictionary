---
slug: mofa-org-mofa-examples-skills-pdf_processing
name: pdf_processing
tagline: Process and manipulate PDF documents, including text extraction, form
  filling, and metadata editing
summary: "Use this skill when you need to: - Extract text or data from PDF files
  - Fill out PDF forms - Edit PDF metadata - Analyze PDF structure"
categories:
  - agent-frameworks
tags:
  - agent-framework
  - ai-agents
  - billing
  - llm
status: active
quality_percentile: 56
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: mofa-org/mofa
  subpath: examples/skills/pdf_processing
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 305
  last_commit: 2026-11-21T04:28:30Z
  stars_delta_7d: 1
  stars_growth_pct: 0.3
  trending_score: 1
  rank_current: 133
  rank_delta: 0
  velocity_source: snapshot_delta
  sparkline_4w:
    - 300
    - 304
    - 305
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: mofa-org/mofa
  path: examples/skills/pdf_processing/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:55.381Z
  truncated: false
type: agent_skill
skill:
  skill_name: pdf_processing
  description: Process and manipulate PDF documents, including text extraction,
    form filling, and metadata editing
  folder_path: examples/skills/pdf_processing
  extra_files:
    - extract_fields.py
    - forms.md
  pack_total_skills: 3
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: mofa-org-mofa
---

# PDF Processing Skill
This skill provides comprehensive capabilities for working with PDF documents.

## When to Use

Use this skill when you need to:
- Extract text or data from PDF files
- Fill out PDF forms
- Edit PDF metadata
- Analyze PDF structure

## Text Extraction

For basic text extraction:
1. Provide the PDF file path
2. Specify extraction options (plain text, structured data)

## Form Filling

For form-specific operations, see @include: forms.md

## Code Tools

This skill includes the following executable tools:
- @code: python extract_fields.py - Extract form fields from a PDF

## Example Usage

To extract text from a PDF:
```
Use the pdf_processing skill to extract all text from the document.
```

To fill a form:
```
Use the pdf_processing skill and load forms.md for detailed instructions.
```
