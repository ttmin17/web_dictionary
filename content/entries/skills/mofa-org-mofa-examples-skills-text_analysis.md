---
slug: mofa-org-mofa-examples-skills-text_analysis
name: text_analysis
tagline: Analyze text for sentiment, entities, keywords, and linguistic patterns
summary: "Use this skill when you need to: - Analyze text sentiment
  (positive/negative/neutral) - Extract named entities (people, places,
  organizations) - Identify keywords and phrases - Perform text classification -
  Summarize..."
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
  subpath: examples/skills/text_analysis
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 305
  last_commit: 2026-11-21T04:28:30Z
  stars_delta_7d: 1
  stars_growth_pct: 0.3
  trending_score: 1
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
  path: examples/skills/text_analysis/SKILL.md
  branch: main
  fetched_at: 2026-12-07T11:14:55.381Z
  truncated: false
type: agent_skill
skill:
  skill_name: text_analysis
  description: Analyze text for sentiment, entities, keywords, and linguistic patterns
  folder_path: examples/skills/text_analysis
  extra_files:
    - analyze.py
  pack_total_skills: 3
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: mofa-org-mofa
---

# Text Analysis Skill
This skill provides natural language processing capabilities for text analysis.

## When to Use

Use this skill when you need to:
- Analyze text sentiment (positive/negative/neutral)
- Extract named entities (people, places, organizations)
- Identify keywords and phrases
- Perform text classification
- Summarize long documents

## Analysis Types

### Sentiment Analysis
Determines the emotional tone of text:
- **Positive**: Expresses satisfaction, happiness, approval
- **Negative**: Expresses dissatisfaction, sadness, disapproval
- **Neutral**: Factual or informational content

### Entity Extraction
Identifies and categorizes:
- **People**: Person names
- **Places**: Locations, addresses
- **Organizations**: Companies, institutions
- **Dates**: Temporal expressions
- **Numbers**: Quantities, measurements

### Keyword Analysis
Extracts important terms and phrases:
- TF-IDF scoring
- Phrase frequency
- Collocation detection

## Code Tools

@code: python analyze.py --input {input} - Perform various text analyses

## Example Usage

```
Analyze the sentiment of this customer review: "The product exceeded my expectations!"
Result: Positive sentiment detected (confidence: 0.95)
```

```
Extract entities from: "Apple Inc. was founded by Steve Jobs in Cupertino, California."
Entities:
- Organization: Apple Inc.
- Person: Steve Jobs
- Location: Cupertino, California
```
