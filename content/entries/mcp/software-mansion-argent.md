---
slug: software-mansion-argent
name: argent
tagline: AI agent toolkit for developing and testing iOS, Android, web, macOS,
  and TV apps. Drive UI, run E2E tests, and profile apps on simulators,
  emulators,
summary: Argent is an agent-optimized toolset for verifying, inspecting, and
  diagnosing mobile, web, and desktop apps. It gives your coding agent fingers
  to tap through the app and efficient tools to inspect and profile it. Us...
categories:
  - productivity-ops
tags:
  - agent-skills
  - agentic
  - ai-agents
  - android
status: active
quality_percentile: 49
selection_reason: quality_percentile
first_seen: 2026-11-23
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: software-mansion/argent
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 3368
  last_commit: 2026-12-14T16:52:18Z
  stars_delta_7d: 67
  stars_growth_pct: 2
  trending_score: 68.36
  rank_current: 42
  rank_delta: 19
  velocity_source: snapshot_delta
  sparkline_4w:
    - 3226
    - 3270
    - 3301
    - 3368
language: en
needs_keys: false
prerequisites:
  - Node.js >= 18
readme_source:
  repo: software-mansion/argent
  path: README.md
  branch: main
  fetched_at: 2026-12-14T17:04:03.013Z
  truncated: false
type: mcp_server
launch:
  transport: stdio
  command: npx
  args:
    - -y
    - argent@latest
  env_vars: []
  confidence: readme
---

<p align="center"><b>English</b> | <a href="https://github.com/software-mansion/argent/blob/main/README.ja.md">日本語</a> | <a href="https://github.com/software-mansion/argent/blob/main/README.zh-CN.md">简体中文</a></p>

<p align="center"><a href="https://glama.ai/mcp/servers/software-mansion/argent"><img alt="software-mansion/argent MCP server" src="https://glama.ai/mcp/servers/software-mansion/argent/badges/score.svg" /></a></p>

**[Argent](https://argent.swmansion.com)** is an agent-optimized toolset for verifying, inspecting, and diagnosing mobile, web, and desktop apps. It gives your coding agent fingers to tap through the app and efficient tools to inspect and profile it. Use it to check if a change works or to track down a bug, with faster actions and less context spent along the way.

Argent works across mobile, web, desktop, and TV ([see supported platforms](https://docs.swmansion.com/argent/docs/fundamentals/supported-platforms/)). It supports native apps and frameworks like React Native, Expo, and Flutter. Connect it to agents like Claude Code, Codex, and Cursor via MCP or CLI:

```bash
npx argent@latest init  # pnpm: pnpm dlx argent@latest init
```

![Argent in action](https://raw.githubusercontent.com/software-mansion/argent/main/assets/showcase.gif)

## What it does

- **Interaction:** Tap, swipe, pinch, rotate, type, and press hardware buttons. Use a D-pad on TVs or a mouse and keyboard in desktop apps.
- **End-to-end testing:** Record a sequence of actions once, then replay it deterministically to reproduce a bug or run a smoke test.
- **Visual regression:** Compare a screenshot with a stored baseline using OCR- and font-aware checks.
- **Profiling:** Inspect renders, find CPU hotspots, and diagnose hangs with Hermes, React DevTools, Xcode Instruments, and Perfetto.
- **Debugging:** Read logs, evaluate JavaScript, and inspect native and React component trees. Inspect native network traffic. For JavaScript requests, inspect calls made through `XMLHttpRequest` (including Axios) or `fetch` (including Expo’s implementation).
- **React Native:** Build, launch, and iterate on your app without extra setup.

For a list of tools, ask your agent: “What can Argent do?”

## Documentation

[Installation](https://docs.swmansion.com/argent/docs/fundamentals/installation/) · [Platforms](https://docs.swmansion.com/argent/docs/fundamentals/supported-platforms/) · [CLI](https://docs.swmansion.com/argent/docs/reference/cli/) · [Editors](https://docs.swmansion.com/argent/docs/reference/editors/)

## Privacy

Telemetry is enabled by default. To turn it off, run `argent telemetry disable`. See the [Privacy Notice](https://github.com/software-mansion/argent/blob/main/Telemetry.md).

## License

Argent uses a mixed licensing model. **Source code** is released under the [Apache License 2.0](https://github.com/software-mansion/argent/blob/main/LICENSE.txt). **Proprietary binaries** (the per-platform `bin/<platform>/simulator-server` and `bin/darwin/ax-service` executables and the `.dylib` files in `native-devtools-ios`) are the intellectual property of Software Mansion S.A. and are licensed solely for use within this project. Decompiling, reverse-engineering, or redistributing them without explicit written permission is prohibited. By using Argent, you acknowledge and agree to this structure. See [the license](https://github.com/software-mansion/argent/blob/main/LICENSE.txt) for full details.

## Argent is created by Software Mansion

Founded in 2012, [Software Mansion](https://swmansion.com) is a software agency with experience in building web and mobile apps. We are core React Native contributors and experts in dealing with all kinds of React Native issues. We can help you build your next dream product. [Hire us.](https://swmansion.com/contact/projects?utm_source=argent&utm_medium=readme)

[![Software Mansion](https://logo.swmansion.com/logo?color=white&variant=desktop&width=150&tag=argent-github "Software Mansion")](https://swmansion.com)
