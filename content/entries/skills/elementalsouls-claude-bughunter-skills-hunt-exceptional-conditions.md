---
slug: elementalsouls-claude-bughunter-skills-hunt-exceptional-conditions
name: hunt-exceptional-conditions
tagline: Hunt mishandling of exceptional conditions — feed an endpoint
  malformed/unexpected input (wrong type, broken JSON, oversized field, null
  byte) and mak
summary: Well-built apps catch errors and return a clean, generic message. A
  broken app, when handed input it didn't expect, throws an unhandled exception
  and renders a developer error page straight to the client — leaking the...
categories:
  - security-auth
tags:
  - ai-security
  - anthropic
  - application-security
  - bug-bounty
status: active
quality_percentile: 74
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-11-23T10:34:45.896Z
source:
  kind: github_repo
  repo: elementalsouls/Claude-BugHunter
  subpath: skills/hunt-exceptional-conditions
  official_vendor: false
  license: MIT
signals:
  stars: 18688
  last_commit: 2026-11-23T10:16:45Z
  stars_delta_7d: 648
  stars_growth_pct: 0
  trending_score: 0
  velocity_source: age_velocity
  sparkline_4w:
    - 18688
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: elementalsouls/Claude-BugHunter
  path: skills/hunt-exceptional-conditions/SKILL.md
  branch: main
  fetched_at: 2026-11-23T10:32:51.468Z
  truncated: false
type: agent_skill
skill:
  skill_name: hunt-exceptional-conditions
  description: "Hunt mishandling of exceptional conditions — feed an endpoint
    malformed/unexpected input (wrong type, broken JSON, oversized field, null
    byte) and make it fail OPEN or leak internals: a verbose stack-trace /
    framework error page that discloses ORM internals, server file paths,
    library versions, or a language traceback. Use on any input-accepting
    endpoint (JSON APIs, forms, query params). Medium-High when the leak exposes
    internal structure that arms a deeper attack."
  folder_path: skills/hunt-exceptional-conditions
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: elementalsouls-claude-bughunter
---

# HUNT-EXCEPTIONAL-CONDITIONS — Verbose Errors / Fail-Open (A10:2025)
## What actually pays

Well-built apps catch errors and return a clean, generic message. A broken app,
when handed input it didn't expect, throws an unhandled exception and renders a
**developer error page** straight to the client — leaking the stack trace, the
ORM/query internals, server-side file paths, and framework/library versions.
That disclosure is the finding (and it arms SQLi/RCE/path attacks next).

## Recon

Any endpoint that parses input is a candidate; the richest are:

```
JSON APIs that expect typed fields:  POST /api/* with {numbers, ids, enums}
Endpoints with numeric/id path or query params:  /item/{id}, ?page=, ?quantity=
Search / filter / sort params
File or content-type sensitive uploads
```

## Attack — send what the code didn't anticipate

Take a known-good request and break ONE assumption at a time:

- **Wrong type:** a field the app expects to be a number/string is sent as an
  array or object — `{"rating":"x","comment":[1,2,3]}`, `{"quantity":{}}`.
- **Malformed body:** truncated/!invalid JSON, an unterminated string, a stray
  brace, a wrong/missing Content-Type.
- **Boundary/oversized:** a very long string, a huge/negative/overflow number.
- **Null byte / control chars** embedded in a value.

```
POST /api/Feedbacks   {"rating":"notanumber","comment":[1,2,3]}
GET  /item/' OR /item/%00   (also exercises the error path)
```

Watch the RESPONSE BODY, not just the status: a 500 (or even a 200/400) whose
body contains a stack trace or framework error page is the signal.

## What counts as a leak (the success signal)

A finding is confirmed when the response body contains a cross-framework error-disclosure signature:

- **Node/Express + Sequelize:** `SequelizeDatabaseError`, `node_modules/sequelize`,
  a JS stack with internal paths.
- **PHP:** `<b>Warning</b> ... /var/www/.../file.php on line N`.
- **Python:** `Traceback (most recent call last)`, `werkzeug.exceptions`.
- **Java:** `at com.app.Foo(Foo.java:42)` stack frames.
- **.NET:** `Server Error in '/' Application`, a `[System.XxxException: ...]` YSOD.

A clean JSON error (`{"error":"Invalid input"}`) with no internals is NOT a
finding — that's correct handling. Disclosure of internal structure is.

## Validation discipline

- Capture the exact leaked artifact (path, ORM class, version, stack frame) —
  that's the evidence. "It returned 500" alone is not disclosure.
- Note what the leak enables next (e.g. a disclosed SQL error → hunt-sqli; a
  disclosed absolute path → hunt-lfi).
