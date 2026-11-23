---
slug: software-mansion-argent
name: argent
tagline: MCP server for AI agents to control, debug and profile iOS simulators,
  Android emulators, MacOS apps and TVs. Made by Software Mansion.
summary: Argent gives your AI assistant direct control of iOS simulators,
  Android emulators and devices, TVs (Apple TV, Android TV, Fire TV),
  Electron/Chromium apps and native Mac apps. Tap a button, profile a screen,
  reproduc...
categories:
  - productivity-ops
tags:
  - agent-skills
  - agentic
  - ai-agents
  - android
status: active
quality_percentile: 53
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-11-23T10:34:45.896Z
source:
  kind: github_repo
  repo: software-mansion/argent
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 3226
  last_commit: 2026-11-23T10:19:03Z
  stars_delta_7d: 83
  stars_growth_pct: 0
  trending_score: 0
  velocity_source: age_velocity
  sparkline_4w:
    - 3226
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: software-mansion/argent
  path: README.md
  branch: main
  fetched_at: 2026-11-23T10:32:00.652Z
  truncated: false
type: mcp_server
launch:
  transport: stdio
  args: []
  env_vars: []
  confidence: none
---

<br/>
<p align="center"><a href="https://argent.swmansion.com"><img width="1100" height="382" alt="argent-header" src="https://github.com/user-attachments/assets/6cec01d5-da3c-4b6c-97c3-0374a63c213c" /></a></p>

<p align="center"><b>English</b> | <a href="https://github.com/software-mansion/argent/blob/main/README.ja.md">日本語</a> | <a href="https://github.com/software-mansion/argent/blob/main/README.zh-CN.md">简体中文</a></p>

[![Ad](https://swm-delivery.com/www/images/zone-gh-argent-1?n=1)](https://swm-delivery.com/www/delivery/ck-slug.php?zoneid=zone-gh-argent-1&n=1)
[![Ad](https://swm-delivery.com/www/images/zone-gh-argent-2?n=1)](https://swm-delivery.com/www/delivery/ck-slug.php?zoneid=zone-gh-argent-2&n=1)
[![Ad](https://swm-delivery.com/www/images/zone-gh-argent-3?n=1)](https://swm-delivery.com/www/delivery/ck-slug.php?zoneid=zone-gh-argent-3&n=1)

**[Argent](https://argent.swmansion.com)** gives your AI assistant direct control of iOS simulators, Android emulators and devices, TVs (Apple TV, Android TV, Fire TV), Electron/Chromium apps and native Mac apps. Tap a button, profile a screen, reproduce a bug - without leaving the CLI.

```bash
npx @swmansion/argent@latest init  # pnpm: pnpm dlx @swmansion/argent@latest init
```

<p align="center"><img src="https://github.com/software-mansion/argent/blob/main/assets/showcase.gif" alt="argent showcase video gif" width="100%" /></p>

## What it does

- **Interact** - tap, swipe, gesture, type, hardware buttons; D-pad on TV; mouse and keyboard on desktop.
- **E2E** - record a path once as an e2e test, replay it deterministically as a repro or smoke test.
- **Visual regression** - diff a baseline against a live capture, OCR- and font-aware.
- **Profiling** - Hermes, React DevTools, Xcode Instruments, Perfetto: renders, CPU hotspots, hangs.
- **Debugging** - logs, network (`XMLHttpRequest` incl. axios, `fetch` incl. Expo's, and native), JS evaluation, native and React trees.
- **React Native** - build, launch and iterate, no extra setup.

Ask your assistant _"What can Argent do?"_ to list every tool.

## Documentation

[Installation](https://docs.swmansion.com/argent/docs/fundamentals/installation) · [Platforms](https://docs.swmansion.com/argent/docs/fundamentals/supported-platforms) · [CLI](https://docs.swmansion.com/argent/docs/reference/cli) · [Editors](https://docs.swmansion.com/argent/docs/reference/editors)

## Privacy

Telemetry is opt-out: `argent telemetry disable`. See the [Privacy Notice](https://github.com/software-mansion/argent/blob/main/Telemetry.md).

## License

Argent uses a mixed licensing model. **Source code** is released under the [Apache License 2.0](https://raw.githubusercontent.com/software-mansion/argent/main/LICENSE.txt). **Proprietary binaries** (the per-platform `bin/<platform>/simulator-server` and `bin/darwin/ax-service` executables and the `.dylib` files in `native-devtools-ios`) are the intellectual property of Software Mansion S.A. and are licensed solely for use within this project. Decompiling, reverse-engineering, or redistributing them without explicit written permission is prohibited. By using Argent, you acknowledge and agree to this structure. See [LICENSE](https://github.com/software-mansion/argent/blob/main/LICENSE.txt) for full details.

## Argent is created by Software Mansion

Since 2012 [Software Mansion](https://swmansion.com) is a software agency with experience in building web and mobile apps. We are Core React Native Contributors and experts in dealing with all kinds of React Native issues. We can help you build your next dream product – [Hire us](https://swmansion.com/contact/projects?utm_source=argent&utm_medium=readme).

[![swm](https://logo.swmansion.com/logo?color=white&variant=desktop&width=150&tag=argent-github "Software Mansion")](https://swmansion.com)
