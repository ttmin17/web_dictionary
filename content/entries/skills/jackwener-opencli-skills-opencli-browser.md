---
slug: jackwener-opencli-skills-opencli-browser
name: browser
tagline: Drive Chrome with OpenCLI to inspect pages, interact with logged-in
  sites, capture API evidence, and manage native tabs, groups and windows. For
  reusa
summary: "Page commands require --session . Reuse that name across a task;
  different sessions isolate page work. --profile selects a Chrome profile when
  needed. Options can follow command arguments:"
categories:
  - browser-web
tags:
  - agent-browser
  - ai-agent
  - ai-agents
  - ai-tools
status: active
quality_percentile: 84
selection_reason: quality_percentile
first_seen: 2026-10-19
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: jackwener/OpenCLI
  subpath: skills/opencli-browser
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 33444
  last_commit: 2026-12-14T01:22:58Z
  stars_delta_7d: 1500
  stars_growth_pct: 4.7
  trending_score: 1570.44
  velocity_source: snapshot_delta
  sparkline_4w:
    - 31944
    - 33444
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: jackwener/OpenCLI
  path: skills/opencli-browser/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:30.513Z
  truncated: false
type: agent_skill
skill:
  skill_name: browser
  description: Drive Chrome with OpenCLI to inspect pages, interact with logged-in
    sites, capture API evidence, and manage native tabs, groups and windows. For
    reusable adapters, see opencli-adapter-author.
  folder_path: skills/opencli-browser
  extra_files: []
  pack_total_skills: 5
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: jackwener-opencli
---

# Browser tools for agents
Use the capability that fits the task. Discover commands with `opencli list <query>`;
read exact arguments with `opencli browser <command> --help -f json`.
Run `opencli doctor` when diagnosing a connection problem.

## Scope and results

Page commands require `--session <name>`. Reuse that name across a task; different
sessions isolate page work. `--profile <name>` selects a Chrome profile when needed.
Options can follow command arguments:

```sh
opencli browser open https://example.com --session research
opencli browser state --session research
opencli browser click --role button --name Search --session research
opencli browser close --session research
```

Default output is one JSON value: `{ "ok": true, "data": ... }`.
Failures return `{ "ok": false, "error": { "code": "...", "message": "...", "hint": "..." } }`
and a nonzero exit code. Diagnostic logs go to stderr. `network --follow` and
`console --follow` stream one envelope per line. Help, version and shell completion
are inspection/export surfaces; structured help uses `--help -f json`.

Read the returned data and error fields. When `error.outcome` is `unknown`, inspect
the affected state before retrying a write.

## Page targets and interaction

- `state` returns URL and interactive element refs. `--diagnostics` also reports
  page title and available initial-state globals; `--source ax` selects the AX tree.
- `find` locates elements. Interaction targets accept a ref, CSS selector, or
  semantic flags such as `--role`, `--name`, `--label`, `--text`, `--testid`.
- Use `--nth` to resolve deliberate multiple matches. On stale refs, read fresh
  state or locate the element again. Use numeric refs from `state` or `find`.
  Array positions returned by `eval` are unrelated to those refs.
- `fill` replaces a field and verifies its value; `type` types text. Other actions
  include `click`, `select`, `check`, `upload`, `drag`, `keys` and `dialog`.
- `get text|value|attributes|html`, `extract`, `screenshot` and `eval` expose page data.
  `eval` executes JavaScript in the page and can mutate state.
- `wait xhr|selector|text|download` observes an expected condition. Consult help for
  timeouts and matching rules.
- `tab list|new|select|close` manages session tabs. `--tab` accepts the page identity
  returned by these commands; these are different from numeric native Chrome IDs.
- `frames` lists frame targets; `eval --frame` evaluates in a selected frame.

`bind --session research` attaches the current user tab. Bound sessions permit
navigation but block tab creation, selection and closure. `unbind` releases the
binding without closing the user tab. Owned sessions keep leased tabs until
`close` or idle expiry. `--window foreground|background` controls owned windows.

A plain `opencli browser close --session <name>` releases the lease and parks an
idle placeholder tab so the owned container window stays warm for reuse (the default
behavior). When the user explicitly asks to remove the owned tab/window rather than
keeping the reusable container open, opt in with `OPENCLI_CLOSE_OWNED_TAB=1` —
bound user tabs are never closed, only released:

```sh
OPENCLI_CLOSE_OWNED_TAB=1 opencli browser close --session research
```

Older Browser Bridge extensions that predate `close-owned-tab` reject this request
without releasing the lease; if that occurs, fall back to plain
`opencli browser close --session <name>`.

## Incomplete extraction

If results are empty or partial, check the URL and title with
`opencli browser state --diagnostics --session research` using the same session.
Confirm the intended tab before navigating a bound user page. On the right page,
wait for the content or try `state --source ax` for text missing from the DOM view.

The `extract` cursor covers only loaded text. For virtualized grids, use an export
or data API, or verify traversal against a row count or end marker. If you cannot
confirm coverage, report which rows you read and what remains unverified.

## Network and scripts

```sh
opencli browser network --session research
opencli browser network --detail RequestKey --session research
opencli browser network --static --session research
```

`network` returns captured request keys and response shapes. `--detail` reads a
cached request; `--filter` selects shapes; `--raw` exposes response bodies.
`--static` adds Acorn AST candidates from loaded scripts, with source locations,
methods, query/body parameter names and observed request evidence. `EXPR` means
an unresolved expression. Static candidates are not executed or proven APIs.
Check `analysisComplete`, script errors, omitted scripts and `networkSource`.
An empty live capture can reuse a recent cache; reported provenance distinguishes it.

## Native Chrome management

Native calls need no session and do not attach a page:

```sh
opencli browser chrome describe
opencli browser chrome describe tabs.group
opencli browser chrome call tabs.query '[{}]'
opencli browser chrome call tabs.group '[{"tabIds":[123,456],"createProperties":{"windowId":10}}]'
opencli browser chrome call tabGroups.update '[789,{"title":"Research","color":"blue"}]'
```

Use numeric IDs returned by Chrome, replacing the example IDs. `describe` lists
supported methods, signatures, live permissions and official documentation.
Native-created tabs/windows persist. Mutations touching active OpenCLI session
tabs or managed groups return `managed_resource_conflict`; ordinary groups can be
created, renamed, recolored, moved and dissolved with `tabs.ungroup`.
