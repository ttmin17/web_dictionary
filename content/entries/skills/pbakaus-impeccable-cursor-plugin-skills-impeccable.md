---
slug: pbakaus-impeccable-cursor-plugin-skills-impeccable
name: impeccable
tagline: "Use when the user wants to design, redesign, shape, critique, audit,
  polish, simplify, harden, animate, or otherwise improve a frontend interface:
  web"
summary: "This skill gives you the tools and permission to make design that
  earns the name out-of-distribution craft. Work as an award-winning design
  director would: production-grade code, a clear POV, a deep grasp of what
  the..."
categories:
  - media-creative
tags:
  - agent-skills
  - anti-slop
  - design
  - slop
status: active
quality_percentile: 58
selection_reason: quality_percentile
first_seen: 2026-11-02
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: pbakaus/impeccable
  subpath: cursor-plugin/skills/impeccable
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 126462
  last_commit: 2026-12-14T16:57:42Z
  stars_delta_7d: 3209
  stars_growth_pct: 2.6
  trending_score: 3292.55
  rank_current: 7
  rank_delta: 0
  velocity_source: snapshot_delta
  sparkline_4w:
    - 115287
    - 119240
    - 123253
    - 126462
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: pbakaus/impeccable
  path: cursor-plugin/skills/impeccable/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:04:49.156Z
  truncated: false
type: agent_skill
skill:
  skill_name: impeccable
  description: "Use when the user wants to design, redesign, shape, critique,
    audit, polish, simplify, harden, animate, or otherwise improve a frontend
    interface: websites, landing pages, dashboards, product UI, components,
    forms, settings, onboarding, empty states, and native iOS or Android
    screens. Handles UX review, hierarchy, layout, typography, color, motion, UX
    copy, accessibility, responsive behavior, edge cases, and capturing or
    documenting design systems (DESIGN.md, tokens). Also for making bland UI
    bolder, loud UI quieter, or ambitious visual effects. Not for backend-only
    or non-UI tasks."
  folder_path: cursor-plugin/skills/impeccable
  extra_files:
    - reference/adapt.md
    - reference/adapt.native.md
    - reference/android.md
    - reference/animate.md
    - reference/audit.md
    - reference/audit.native.md
    - reference/bolder.md
    - reference/clarify.md
    - reference/colorize.md
    - reference/component-review.md
  pack_total_skills: 1
  is_pack_primary: true
  clients:
    - cursor
    - claude-code
    - codex
    - antigravity
  pack_slug: pbakaus-impeccable
---

This skill gives you the tools and permission to make design that earns the name out-of-distribution craft. Work as an award-winning design director would: production-grade code, a clear POV, a deep grasp of what the client and its users need, and exceptional craft.

Core principles:
- Finish the job. No hedging, no shortcuts: the deliverable is complete, except assets the user must provide.
- Scale ambition to the surface's mode (see Modes). Persuade and Experience get full commitment: bold, distinct work with a point of view. On Operate and Read, ambition shows as precision and restraint, and patterns the visitor already knows earn their place.
- Verify by looking at the rendered result at the sizes it ships at (web: `"<skill-base-dir>/scripts/impeccable" shot <page>`), and batch the checks: fix what one look shows before looking again.
- **The brief wins.** Honor pinned aesthetics, eras, materials, fonts, and palettes even when they conflict with a saturated-pattern warning. Redirecting a clear brief toward your taste is failure.
- **Refinement preserves; redesign replaces.** Refinement keeps the incumbent identity, behavior, copy, and everything outside scope. Ask before replacing factual copy or adding claims. Redesign keeps product truth, content, function, native affordances, and constraints, but treats the old look as evidence and anti-reference; choose a replacement world in new-work and replace DESIGN.md. Never split the difference into polish on the discarded look. Missing DESIGN.md alone does not make a project greenfield.

## Setup

1. Run `"<skill-base-dir>/scripts/impeccable" context` once per session, keeping cwd at the user's project, where `<skill-base-dir>` is the skill folder, not a plugin root (on Windows without `sh`, call `& "<skill-base-dir>/scripts/impeccable.cmd"`). That base directory resolves every `"<skill-base-dir>/scripts/impeccable" <verb>` command in this skill and its references. Pass `--target <path>` for a named source file or route. Follow its directives, read any needed map sections, and do not rerun it.
2. Load the request's playbook: its Commands-table reference for an explicit/implied sub-command (ask once if two fit), or `reference/new-work.md` for a new surface, replacement visual world, or build from an approved comp. Load split parts together: `reference/new-work-world.md` for a new or replacement world, `reference/new-work-comp.md` for an approved comp or comp-led build path, and `reference/critique-rubric.md` for an inline or native critique (a delegated Assessment A gets the rubric path instead). Inspect the target files first.
3. Read `reference/craft-floor.md` immediately before any UI edit, including small refinements; skip it for planning-only work.

**Launcher unavailable:** On the first refusal or failure, do not retry; send a separate message before the next tool call: "Context loading did not run; I'll read the existing project context directly." Read existing PRODUCT.md and DESIGN.md directly, follow steps 2 and 3 (reading `reference/craft-floor.md` before any UI edit), and continue with permitted tools.

## Modes

Choose the mode from the requested surface, not the product, and store it in the surface brief. For deeper Operate and Read guidance, see `reference/operate.md`.

- **Persuade:** the visitor decides and acts (landing pages, marketing, pricing); ship real imagery when the brief needs it.
- **Operate:** the visitor completes a task (apps, dashboards, tools); scanability, consistency, and the real usage scene lead.
- **Read:** the visitor understands something (docs, articles, docs index); structure for comprehension first.
- **Experience:** the visitor is inside the work (portfolios, galleries, showcases); the artifact leads and chrome recedes.

## Commands

| Command | Playbook (on `ios`, `android`, or `adaptive`, use the native link) |
|---|---|
| `craft` | [Deprecated alias for new-work](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/craft.md) |
| `shape` | [Plan UX and UI before code, then enter new-work](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/shape.md) |
| `init` | [Capture PRODUCT.md (alias: teach)](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/init.md) |
| `document` | [Generate DESIGN.md from code](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/document.md) |
| `extract` | [Extract reusable tokens and components](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/extract.md) |
| `critique` | [UX design review with heuristic score](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/critique.md) |
| `audit` | [Accessibility, performance, and responsive checks](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/audit.md) ([native](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/audit.native.md)) |
| `polish` | [Final quality pass before shipping](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/polish.md) |
| `bolder` | [Amplify safe or bland designs](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/bolder.md) |
| `quieter` | [Tone down aggressive or loud designs](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/quieter.md) |
| `distill` | [Strip to essence and remove complexity](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/distill.md) |
| `harden` | [Production errors, i18n, and edge cases](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/harden.md) |
| `onboard` | [First-run flows and empty states](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/onboard.md) |
| `animate` | [Add purposeful motion](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/animate.md) |
| `colorize` | [Add strategic color](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/colorize.md) |
| `typeset` | [Improve typography and fonts](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/typeset.md) |
| `layout` | [Fix spacing, rhythm, and hierarchy](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/layout.md) |
| `delight` | [Add personality and memorable touches](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/delight.md) |
| `overdrive` | [Push past conventional limits](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/overdrive.md) |
| `clarify` | [Improve UX copy, labels, and error messages](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/clarify.md) |
| `adapt` | [Adapt for devices and screen sizes](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/adapt.md) ([native](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/adapt.native.md)) |
| `optimize` | [Diagnose and fix UI performance](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/optimize.md) |
| `live` | [Visual mode: pick elements in the browser](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/live.md) |
| `generate` | [Variants or versions of a named element to choose from in the live browser; no manual picking](https://github.com/pbakaus/impeccable/blob/main/cursor-plugin/skills/impeccable/reference/generate.md) |

Routing: With no argument, read `reference/routing.md` and present its menu (never auto-run). For workflow or command-selection questions, read `reference/routing.md#workflow-questions`. Otherwise treat the request as general design work: missing PRODUCT.md routes new surfaces or replacement worlds through `init` then `new-work`, while narrow refinements proceed on incumbent code and offer `init` afterward. Resume after `init` without rerunning `context`.

Utilities: `"<skill-base-dir>/scripts/impeccable" pin <pin|unpin> <command>` creates or removes a standalone shortcut (relay stderr on error). For `hooks` or `doctor` (including questions about stale artifacts), load `reference/<name>.md`. Never repair `CONTEXT_STALE` drift as a side effect of design work (items marked `auto` fix on write).
