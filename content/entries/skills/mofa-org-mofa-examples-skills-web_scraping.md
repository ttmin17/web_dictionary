---
slug: mofa-org-mofa-examples-skills-web_scraping
name: web_scraping
tagline: Extract data from web pages, including HTML parsing, API interaction,
  and data export
summary: "Use this skill when you need to: - Scrape data from websites -
  Interact with REST APIs - Parse HTML content - Export scraped data to various
  formats"
categories:
  - agent-frameworks
tags:
  - agent-framework
  - ai-agents
  - billing
  - llm
status: active
quality_percentile: 65
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: mofa-org/mofa
  subpath: examples/skills/web_scraping
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 304
  last_commit: 2026-11-21T04:28:30Z
  stars_delta_7d: 4
  stars_growth_pct: 1.3
  trending_score: 4.05
  velocity_source: snapshot_delta
  sparkline_4w:
    - 300
    - 304
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: mofa-org/mofa
  path: examples/skills/web_scraping/SKILL.md
  branch: main
  fetched_at: 2026-11-30T11:22:31.362Z
  truncated: false
type: agent_skill
skill:
  skill_name: web_scraping
  description: Extract data from web pages, including HTML parsing, API
    interaction, and data export
  folder_path: examples/skills/web_scraping
  extra_files:
    - scraper.py
  pack_total_skills: 3
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: mofa-org-mofa
---

# Web Scraping Skill
This skill enables web scraping and data extraction capabilities.

## When to Use

Use this skill when you need to:
- Scrape data from websites
- Interact with REST APIs
- Parse HTML content
- Export scraped data to various formats

## Scraping Methods

### Static HTML Scraping
For static websites, use CSS selectors to extract data.

### Dynamic Content
For JavaScript-heavy sites, use browser automation.

### API Access
For structured data access, prefer REST or GraphQL APIs.

## Code Tools

This skill includes:
- @code: python scraper.py --input {input} - Generic web scraper
- @code: bash fetch.sh {url} - Simple HTTP fetcher

## Best Practices

1. **Check robots.txt**: Always respect site scraping policies
2. **Rate limiting**: Add delays between requests to avoid overwhelming servers
3. **User-Agent**: Identify your bot properly
4. **Error handling**: Gracefully handle network errors and timeouts

## Example

To scrape a webpage:
```
Use the web_scraping skill to extract product information from https://example.com/products
```
