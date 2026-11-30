---
slug: milind-soni-openmausbot-skills-connected-app-pages
name: connected-app-pages
tagline: Build a page shown with show_html that reads from, or acts on, the
  person's connected apps (Gmail, Calendar, Notion, GitHub and others) or their
  own M
summary: "Name every tool the page calls in uses, exactly, one entry each. No
  wildcards, at most 8 apps and 24 tools:"
categories:
  - cloud-infra
tags:
  - ai-agents
  - claude-code
  - codex
  - computer-use
status: active
quality_percentile: 79
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-11-30T11:22:32.587Z
source:
  kind: github_repo
  repo: milind-soni/OpenMausBot
  subpath: skills/connected-app-pages
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 29219
  last_commit: 2026-11-30T11:13:33Z
  stars_delta_7d: 2206
  stars_growth_pct: 8.2
  trending_score: 2386.15
  rank_current: 15
  rank_delta: -7
  velocity_source: snapshot_delta
  sparkline_4w:
    - 18995
    - 23784
    - 27013
    - 29219
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: milind-soni/OpenMausBot
  path: skills/connected-app-pages/SKILL.md
  branch: main
  fetched_at: 2026-11-30T11:21:13.324Z
  truncated: false
type: agent_skill
skill:
  skill_name: connected-app-pages
  description: Build a page shown with show_html that reads from, or acts on, the
    person's connected apps (Gmail, Calendar, Notion, GitHub and others) or
    their own MCP tools, through tools the page declares. Use when the person
    asks for a mini app, a tool or a page over their own mail, calendar, tasks
    or other connected data.
  folder_path: skills/connected-app-pages
  extra_files:
    - manifest.json
  pack_total_skills: 8
  is_pack_primary: true
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: milind-soni-openmausbot
---

# Pages that use connected apps
A page shown with `show_html` can call connected-app tools itself, after it loads and when the person clicks, with no
turn of yours in between. It runs with the person's own connection and your own access to that app: nothing is put in
the page. So the same page works for anyone who opens it with their own accounts, and a page someone shares never
carries an account.

## Declare each tool

Name every tool the page calls in `uses`, exactly, one entry each. No wildcards, at most 8 apps and 24 tools:

- a connected app's tool: `"gmail:GMAIL_FETCH_EMAILS"` (the app's name, a colon, the tool's exact name);
- an MCP tool the person added: `"mcp:notes:search"` (the word mcp, its name in Settings, the tool).

Use the exact tool names you would call yourself; check one you have not used. `uses` can also hold `"data"` and
`"state"`. A replacement without `uses` keeps what the page declared; one with `uses` replaces all of it.

## Call them from the page

- `await mausbot.connectors.list()`: each declared app with `connected` true or false, its `label` and its `tools`.
  Show "Connect Gmail in Apps" (with the label) for one that is not connected, instead of calling it.
- `await mausbot.connectors.call("gmail", "GMAIL_FETCH_EMAILS", { max_results: 10 })`: the tool's answer, the same
  data you would get. A very large answer comes back cut to its first items. Pass values as arguments only.

A tool whose own listing marks it read-only runs on load. Any other tool (sends, labels, moves, deletes, creates) runs
only from a click handler, and only when you are at Full access: below it, or when you ask before sending, the call is
refused with a sentence that says to ask you in the chat. When an app's listing does not mark its reads, even a read
needs a click and Full access: load on a button then. Each call is checked against your access to that app as it is
now, recorded, and limited: about 30 calls a minute per page, a minute each, 64 KB of arguments. A call that is
refused rejects with a plain sentence: show it in the page.

## Example: recent mail, with one button that changes something

```html
<button id="load">Show my inbox</button><ul id="list"></ul><p id="note"></p>

```

Show it with `uses: ["gmail:GMAIL_FETCH_EMAILS", "gmail:GMAIL_CREATE_EMAIL_DRAFT"]`. The draft button works only at
Full access; say so in one line when you are not. The arguments are the tool's own, as you would send them. A published page cannot call connected apps: keep these pages in the chat.
In a room, pages cannot call them either.
