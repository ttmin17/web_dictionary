---
slug: cheaper-inference-omniroute
name: OmniRoute
tagline: "~11.8B free tokens a month. 423 providers, 66 with free access. 284
  free models. One OpenAI-compatible endpoint. Smart routing, quota-aware
  fallback, "
summary: 11.8B\ free tokens a month. 423 providers, 66 with free access. 284
  distinct free models. One OpenAI-compatible endpoint.
categories:
  - agent-frameworks
tags:
  - a2a
  - ai-agents
  - ai-gateway
  - anthropic
status: active
quality_percentile: 95
selection_reason: quality_percentile
first_seen: 2026-10-26
last_updated: 2026-12-07T11:14:56.796Z
source:
  kind: github_repo
  repo: cheaper-inference/OmniRoute
  official_vendor: false
  license: MIT
signals:
  stars: 92713
  last_commit: 2026-12-07T10:49:29Z
  stars_delta_7d: 1427
  stars_growth_pct: 1.6
  trending_score: 1449.31
  rank_current: 7
  rank_delta: 2
  velocity_source: snapshot_delta
  sparkline_4w:
    - 87896
    - 89722
    - 91286
    - 92713
language: en
needs_keys: false
prerequisites:
  - node
readme_source:
  repo: cheaper-inference/OmniRoute
  path: README.md
  branch: release/v3.8.56
  fetched_at: 2026-12-07T11:13:50.771Z
  truncated: true
type: agent_tool
tool:
  subcategory: other
  install_command: npx omniroute
  runtime: node
  execution_mode: local
  has_mcp_support: true
  mcp_launch:
    transport: stdio
    command: npx
    args:
      - -y
      - omniroute
    env_vars: []
    confidence: manifest
---

<div align="center">

# OmniRoute — The Free AI Gateway

**~11.8B\* free tokens a month. 423 providers, 66 with free access. 284 distinct free models. One OpenAI-compatible endpoint.**

OmniRoute puts the free tiers of dozens of AI providers behind a single `/v1` API, along with your paid keys and any custom OpenAI-compatible endpoint. It picks a route for each request and moves to the next provider when one hits its limit. It tracks every quota, so you know what is left, and prompt compression makes each quota last longer. Keys are encrypted on your machine. All of it is free and open source.

[![npm version](https://img.shields.io/npm/v/omniroute?logo=npm&color=e5ac82&labelColor=20211c)](https://www.npmjs.com/package/omniroute)
[![Docker Hub](https://img.shields.io/docker/v/cheaperinference/omniroute?label=Docker%20Hub&logo=docker&color=e5ac82&labelColor=20211c)](https://hub.docker.com/r/cheaperinference/omniroute)
[![Latest release](https://img.shields.io/github/v/release/cheaper-inference/OmniRoute?label=latest%20release&logo=github&color=e5ac82&labelColor=20211c)](https://github.com/cheaper-inference/OmniRoute/releases/latest)
[![Stars](https://img.shields.io/github/stars/cheaper-inference/OmniRoute?style=flat&logo=github&logoColor=white&label=Stars&color=e5ac82&labelColor=20211c)](https://github.com/cheaper-inference/OmniRoute)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square&color=e5ac82&labelColor=20211c)](https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/LICENSE)

<p align="center">
  <a href="https://www.npmjs.com/package/omniroute"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/npm.svg" height="48" alt="Install OmniRoute with npm"/></a>
  <a href="https://hub.docker.com/r/cheaperinference/omniroute"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/docker.svg" height="48" alt="Run OmniRoute with Docker"/></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/releases/latest"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/macos.svg" height="48" alt="Download OmniRoute for macOS"/></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/releases/latest"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/windows.svg" height="48" alt="Download OmniRoute for Windows"/></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/releases/latest"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/linux.svg" height="48" alt="Download OmniRoute for Linux"/></a>
</p>

**[omniroute.online](https://omniroute.online)** · the free catalog today has 323 catalog rows with free access and 30 pools with a published quota

<sub>\* Sum of every row in the catalog, ended offers included, the way free-tier catalogs count. Counting each shared quota once, one account per provider reaches about ~116M a month today. [How we count →](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/reference/FREE_TIERS.md#how-we-count)</sub>

**Created by [Diego Souza](https://github.com/diegosouzapw)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/MainOmniRoute-dark.png">
  <img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/screenshots/MainOmniRoute.png" alt="OmniRoute Dashboard" width="820"/>
</picture>

<br/>
<br/>

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/readme-hero.svg" width="100%" alt="OmniRoute — Never stop coding. Every AI tool → 423 providers — 140+ with a free offer — through one endpoint. Claude Code, Codex, Cursor, Cline, Copilot & Antigravity into FREE Claude / GPT / Gemini with auto-fallback. RTK + Caveman stacked compression saves 15–95% tokens (~89% avg) — never hit limits. 423 AI providers · 140+ with a free offer · 22 routing strategies · $0 to start. ~11.8B free tokens a month adding up every catalog row, ended offers included; ~116M a month counting each shared quota once."/>

</div>

<a id="free-tokens"></a>
<div align="center">

## ~11.8B\* Free Tokens / Month Across Third-Party Free Tiers

</div>

> **Everything here is free. No paywall.**<br/>
> ★ [Like it? Star us on GitHub](https://github.com/cheaper-inference/OmniRoute)

Other catalogs charge from US$ 19 a year to US$ 49 for lifetime access to live data. Here everything is free. <sub>Prices checked on 2026-11-18.</sub>

> **Bring your own provider accounts.** These are third-party free tiers, not a token grant from OmniRoute. Sign up, get credentials where a provider asks for them, and connect the ones you can use. Each provider sets its own limits, availability and terms.
>
> Stacking free tiers by hand means dozens of SDKs, dozens of rate limits and no clear idea of what you have left. OmniRoute keeps 323 catalog rows with free access and computes the real figure from 30 pools with a published quota, each shared pool counted once. Quotas that only open after a regional identity check (today, ModelScope) are shown apart, +~7M behind regional identity verification, and never added to the real figure. What is left shows up on the dashboard (`/dashboard/free-tiers`).

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/free-tier-budget.svg" width="100%" alt="OmniRoute free-tier budget card. ~11.8B free tokens a month adding up every catalog row, ended offers included; ~116M a month counting each shared quota once. Up to ~246M in your first month with one-time signup credits. 30 pools with a published quota and 323 catalog rows with free access behind one endpoint, catalog audited 2026-12-06. The bar shows where the real figure comes from, one segment per pool. Signup credits and free providers without a token cap are listed apart and never added to it. Live used and remaining tokens on /dashboard/free-tiers."/>

<sub>\* Sum of every row in the catalog, ended offers included, the way free-tier catalogs count. Counting each shared quota once, one account per provider reaches about ~116M a month today. [How we count →](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/reference/FREE_TIERS.md#how-we-count)</sub>

> Animated summary of the live `/dashboard/free-tiers` page. How each figure is counted: **[docs/reference/FREE_TIERS.md#how-we-count](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/reference/FREE_TIERS.md#how-we-count)**.
>
> <sub>Catalog last audited on 2026-12-06. The figures move both ways. A provider ends a free tier and the real number drops. A new one lands and it climbs. We publish what the catalog computes, never a rounded-up best case.</sub>

<br/>

<div align="center">

### Join the community

**👋 Follow the maintainer — get new providers, releases & tips first:**

[![Follow Diego on LinkedIn](https://img.shields.io/badge/Follow_Diego_on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&color=e5ac82&labelColor=20211c)](https://www.linkedin.com/in/diegosouzapw/)
[![Follow @diegosouzapw on GitHub](https://img.shields.io/github/followers/diegosouzapw?style=for-the-badge&logo=github&logoColor=white&label=Follow%20on%20GitHub&color=e5ac82&labelColor=20211c)](https://github.com/diegosouzapw)

[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white&color=e5ac82&labelColor=20211c)](https://discord.gg/U47eFqAXCn)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white&color=e5ac82&labelColor=20211c)](https://t.me/omnirouteOficial)
[![WhatsApp Global](https://img.shields.io/badge/WhatsApp_Global-25D366?style=for-the-badge&logo=whatsapp&logoColor=white&color=e5ac82&labelColor=20211c)](https://chat.whatsapp.com/FvuCbrpZmQ6I85n2vW5QIC?s=cl&p=a&mlu=4)
[![WhatsApp Brasil](https://img.shields.io/badge/WhatsApp_Brasil-25D366?style=for-the-badge&logo=whatsapp&logoColor=white&color=e5ac82&labelColor=20211c)](https://chat.whatsapp.com/KWgatljAjmbELQory59Oti?s=cl&p=a&mlu=4)
[![Website](https://img.shields.io/badge/Website-omniroute.online-blue?logo=google-chrome&logoColor=white&color=e5ac82&labelColor=20211c)](https://omniroute.online)

**Questions, provider tips, roadmap & support → [Discord](https://discord.gg/U47eFqAXCn) · [Telegram](https://t.me/omnirouteOficial) · WhatsApp [🌍 Global](https://chat.whatsapp.com/FvuCbrpZmQ6I85n2vW5QIC?s=cl&p=a&mlu=4) / [🇧🇷 Brasil](https://chat.whatsapp.com/KWgatljAjmbELQory59Oti?s=cl&p=a&mlu=4) / [📢 Official Channel](https://whatsapp.com/channel/0029VbDwC7A3wtb5PN6a5t2R) / [Portal](https://portal.sthub.com.br/communities/groups/st-hub/channels/Omniroute-World-8kRjmK)**

[![Stars](https://img.shields.io/github/stars/cheaper-inference/OmniRoute?style=flat&logo=github&logoColor=white&label=Stars&color=e5ac82&labelColor=20211c)](https://github.com/cheaper-inference/OmniRoute)
<a href="https://trendshift.io/repositories/23589" target="_blank"><img src="https://trendshift.io/api/badge/repositories/23589" alt="cheaper-inference%2FOmniRoute | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>
[![Star History Rank](https://api.star-history.com/badge?repo=cheaper-inference/OmniRoute&theme=dark)](https://www.star-history.com/cheaper-inference/omniroute)
[![olud.ai](https://olud.ai/badge.php?tool=diegosouzapw-omniroute)](https://olud.ai/project/diegosouzapw-omniroute.html)
[![GitHub rank](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fwww.omniroute.online%2Fdata%2Franking-badges.json&query=%24.values.globalRank&label=GitHub%20rank&logo=github&logoColor=white&color=e5ac82&labelColor=20211c)](https://www.omniroute.online/community/#ranking)
[![Open-source LLM gateways](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fwww.omniroute.online%2Fdata%2Franking-badges.json&query=%24.values.nichePosition&label=Open-source%20LLM%20gateways&color=e5ac82&labelColor=20211c)](https://www.omniroute.online/community/#ranking)

<a href="https://www.omniroute.online/community/#ranking"><img src="https://www.omniroute.online/data/ranking-card.svg" width="100%" alt="OmniRoute star ranking: the top five open-source LLM gateways by GitHub stars, with only OmniRoute named. Updated daily from the GitHub API."/></a>

</div>

<br/>

## The Gateway Keeps Growing

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/readme-lts-rail.svg" width="100%" alt="The OmniRoute release rail. Prepare window: v3.8.50 to v3.8.53 (registry, decomposition, headless mode) and v3.8.54 (release infrastructure, last prepare release). Validate window, fixes, docs, translations and provider updates only: v3.8.55 characterization tests and boundaries, v3.8.56 canary and performance baseline, v3.8.57 security and compliance sweep, v3.8.58 dry run of the 3.9.0 cut, v3.8.59 final freeze and GO/NO-GO. Then v3.9.0 LTS: the stable/v3 line, with v4 opening on develop. There is no v3.8.60."/>

<table>
  <tr>
    <td align="center" width="25%"><b>412</b><br/><sub>providers</sub></td>
    <td align="center" width="25%"><b>1,614</b><br/><sub>unique chat model IDs</sub></td>
    <td align="center" width="25%"><b>130+</b><br/><sub>providers flagged with a free offer</sub></td>
    <td align="center" width="25%"><b>22</b><br/><sub>public routing strategies</sub></td>
  </tr>
  <tr>
    <td colspan="4" align="center"><sub>Chat counts measured in v3.8.55 (5 December 2026): 1,614 IDs across 3,335 provider/model pairs. The free-offer label follows the catalog audit below.</sub></td>
  </tr>
</table>

Provider and model totals for v3.8.55 to v3.8.59 are measured when each release is cut. There are no targets.

<p align="center"><b><a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/ROADMAP.md">Roadmap</a></b> · <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/ops/RELEASE_STRATEGY.md">Release strategy</a> · <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/ops/LTS_GO_NO_GO.md">LTS GO/NO-GO checklist</a> · <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/SECURITY.md#lts-support-window-v39x">LTS support window</a></p>

<br/>

## Available

<div align="center">

[![npm version](https://img.shields.io/npm/v/omniroute?logo=npm&color=e5ac82&labelColor=20211c)](https://www.npmjs.com/package/omniroute)
[![npm downloads per month](https://img.shields.io/npm/dm/omniroute?label=npm%2Fmonth&logo=npm&color=e5ac82&labelColor=20211c)](https://www.npmjs.com/package/omniroute)
[![Latest release](https://img.shields.io/github/v/release/cheaper-inference/OmniRoute?label=latest%20release&logo=github&color=e5ac82&labelColor=20211c)](https://github.com/cheaper-inference/OmniRoute/releases/latest)
[![Docker Hub](https://img.shields.io/docker/v/cheaperinference/omniroute?label=Docker%20Hub&logo=docker&color=e5ac82&labelColor=20211c)](https://hub.docker.com/r/cheaperinference/omniroute)
[![Docker pulls](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fcheaper-inference%2FOmniRoute%2FHEAD%2Fdocs%2Fbadges%2Fdocker-pulls.json&color=e5ac82&labelColor=20211c)](https://hub.docker.com/r/cheaperinference/omniroute)
[![Release asset downloads](https://img.shields.io/github/downloads/cheaper-inference/OmniRoute/total?style=flat&label=release%20asset%20downloads&logo=github&color=e5ac82&labelColor=20211c)](https://github.com/cheaper-inference/OmniRoute/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square&color=e5ac82&labelColor=20211c)](https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/LICENSE)

</div>

Every section of this README, grouped by what you want to do.

| Goal                    | Sections                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Start**               | [Install, connect, first request](#install-connect-a-provider-then-route-through-one-endpoint) · [Quick Start](#quick-start) · [More install methods](#more-install-methods--docker-source-pnpm-arch) · [Free-tier token budget](#free-tokens) · [Languages](#languages)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Understand**          | [The Promise](#the-promise) · [Why OmniRoute?](#why-omniroute) · [What sets OmniRoute apart](#what-sets-omniroute-apart) · [The gateway keeps growing](#the-gateway-keeps-growing) · [What's new](#whats-new)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Route**               | [Combos](#combos-the-flagship) · [Zero-config `auto`](#zero-config-just-use-auto) · [22 routing strategies](#routing-strategies) · [Resilience layers](#resilience-is-built-in-3-independent-layers) · [OmniRoute Radar](#omniroute-radar)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Providers and tools** | [AI providers](#ai-providers) · [Every major lab](#every-major-lab--through-one-endpoint) · [Free every day or month](#free-every-day-or-month) · [Trials and signup credits](#trial-and-signup-credits) · [Compatible CLIs and coding agents](#compatible-clis--coding-agents)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Run it**              | [Where OmniRoute runs](#where-omniroute-runs) · [OmniCopilot for VS Code](#omnicopilot-omniroute-inside-vs-codes-native-copilot-chat) · [OmniRouteTray for macOS](#omniroutetray-omniroute-in-the-macos-menu-bar) · [Private and local-first](#private--local-first)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **CLI and protocols**   | [Full CLI, MCP and A2A](#full-cli-mcp-and-a2a) · [The CLI](#a-real-cli-not-just-start) · [Remote mode](#remote-mode-the-cli-on-your-laptop-omniroute-on-a-server) · [Connect an agent](#connect-an-agent)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Save tokens**         | [Compression overview](#save-1595-tokens--automatically) · [How it works](#how-it-works--pipeline-architecture--savings-math) · [The 13-engine stack](#engine-stack) · [Output styles and per-request control](#beyond-the-engines--output-styles-the-adaptive-dial--per-request-control)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **See it**              | [OmniRoute in action](#omniroute-in-action) · [Video guides](#video-guides)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Reference**           | [Tech stack](#tech-stack) · [Documentation](#documentation) · [New users](#if-you-are-new-to-omniroute) · [Operators](#if-you-are-deploying-or-operating-a-server) · [Routing docs](#if-you-want-to-control-how-requests-are-routed) · [Spend and quota](#if-you-want-to-track-spend-and-quota) · [Provider guides](#if-you-are-connecting-a-specific-provider) · [Tokens and context](#if-you-want-to-save-tokens-or-add-context) · [Coding tools and CLI](#if-you-use-a-coding-tool-or-the-omniroute-cli) · [API](#if-you-are-building-against-the-api) · [Extensions and traffic](#if-you-want-to-extend-omniroute-or-watch-its-traffic) · [Upstream proxies](#if-you-route-upstream-traffic-through-proxies) · [Security review](#if-you-are-reviewing-security) · [Code](#if-you-want-to-understand-the-code) · [Contributing](#if-you-want-to-contribute) · [Asset notes](#if-you-are-looking-for-asset-notes) |
| **Community**           | [Community and help](#community--help) · [Join the community](#join-the-community) · [Top contributors](#top-contributors) · [By merged pull requests](#external-contributors-by-merged-pull-requests) · [By GitHub-attributed commits](#github-attributed-commits) · [All contributors](#1200-contributors) · [How to contribute](#how-to-contribute) · [Releasing a new version](#releasing-a-new-version) · [Stars](#stars) · [StarMapper](#starmapper)                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Support and credits** | [Support OmniRoute](#support-omniroute) · [Sponsors](#sponsors) · [Open Source Friends](#supported-by-our-open-source-friends) · [License](#license)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Acknowledgments**     | [Overview](#acknowledgments) · [Lineage and gateway](#lineage--gateway) · [Compression engines](#context--token-compression--engines) · [Compact formats and code-aware tooling](#compact-formats-token-research--code-aware-tooling) · [Memory and RAG](#memory--rag) · [Traffic inspection and MITM](#traffic-inspection-mitm--transparent-proxy) · [Model data, observability and UI](#model-data-observability--ui) · [Security](#security) · [Complementary tools](#complementary-tools)                                                                                                                                                                                                                                                                                                                                                                                                                        |

<a id="languages"></a>

<div align="center">
  <b>🌐 In 67 languages</b>
  <br/><br/>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/us.svg" width="30" alt="English (en)" title="English (en)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/pt-BR/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/br.svg" width="30" alt="Português — Brasil (pt-BR)" title="Português — Brasil (pt-BR)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/pt/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/pt.svg" width="30" alt="Português (pt)" title="Português (pt)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/es/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/es.svg" width="30" alt="Español (es)" title="Español (es)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/fr/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/fr.svg" width="30" alt="Français (fr)" title="Français (fr)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/it/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/it.svg" width="30" alt="Italiano (it)" title="Italiano (it)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/de/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/de.svg" width="30" alt="Deutsch (de)" title="Deutsch (de)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/nl/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/nl.svg" width="30" alt="Nederlands (nl)" title="Nederlands (nl)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ru/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ru.svg" width="30" alt="Русский (ru)" title="Русский (ru)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/uk-UA/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ua.svg" width="30" alt="Українська (uk-UA)" title="Українська (uk-UA)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/pl/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/pl.svg" width="30" alt="Polski (pl)" title="Polski (pl)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/cs/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/cz.svg" width="30" alt="Čeština (cs)" title="Čeština (cs)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/sk/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/sk.svg" width="30" alt="Slovenčina (sk)" title="Slovenčina (sk)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ro/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ro.svg" width="30" alt="Română (ro)" title="Română (ro)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/hu/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/hu.svg" width="30" alt="Magyar (hu)" title="Magyar (hu)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/bg/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/bg.svg" width="30" alt="Български (bg)" title="Български (bg)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/da/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/dk.svg" width="30" alt="Dansk (da)" title="Dansk (da)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/fi/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/fi.svg" width="30" alt="Suomi (fi)" title="Suomi (fi)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/no/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/no.svg" width="30" alt="Norsk (no)" title="Norsk (no)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/sv/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/se.svg" width="30" alt="Svenska (sv)" title="Svenska (sv)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/zh-CN/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/cn.svg" width="30" alt="中文 — 简体 (zh-CN)" title="中文 — 简体 (zh-CN)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/zh-TW/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/tw.svg" width="30" alt="中文 — 繁體 (zh-TW)" title="中文 — 繁體 (zh-TW)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ja/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/jp.svg" width="30" alt="日本語 (ja)" title="日本語 (ja)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ko/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/kr.svg" width="30" alt="한국어 (ko)" title="한국어 (ko)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/th/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/th.svg" width="30" alt="ไทย (th)" title="ไทย (th)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/vi/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/vn.svg" width="30" alt="Tiếng Việt (vi)" title="Tiếng Việt (vi)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/id/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/id.svg" width="30" alt="Bahasa Indonesia (id)" title="Bahasa Indonesia (id)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ms/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/my.svg" width="30" alt="Bahasa Melayu (ms)" title="Bahasa Melayu (ms)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/phi/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ph.svg" width="30" alt="Filipino (phi)" title="Filipino (phi)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/hi/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="हिन्दी (hi)" title="हिन्दी (hi)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/gu/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="ગુજરાતી (gu)" title="ગુજરાતી (gu)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/mr/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="मराठी (mr)" title="मराठी (mr)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ta/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="தமிழ் (ta)" title="தமிழ் (ta)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/te/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="తెలుగు (te)" title="తెలుగు (te)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/bn/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/bd.svg" width="30" alt="বাংলা (bn)" title="বাংলা (bn)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ur/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/pk.svg" width="30" alt="اردو (ur)" title="اردو (ur)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/fa/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ir.svg" width="30" alt="فارسی (fa)" title="فارسی (fa)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ar/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/sa.svg" width="30" alt="العربية (ar)" title="العربية (ar)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/he/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/il.svg" width="30" alt="עברית (he)" title="עברית (he)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/tr/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/tr.svg" width="30" alt="Türkçe (tr)" title="Türkçe (tr)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/az/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/az.svg" width="30" alt="Azərbaycan (az)" title="Azərbaycan (az)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/sw/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/tz.svg" width="30" alt="Kiswahili (sw)" title="Kiswahili (sw)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/el/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/gr.svg" width="30" alt="Ελληνικά (el)" title="Ελληνικά (el)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/hr/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/hr.svg" width="30" alt="Hrvatski (hr)" title="Hrvatski (hr)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/sr/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/rs.svg" width="30" alt="Српски (sr)" title="Српски (sr)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/lt/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/lt.svg" width="30" alt="Lietuvių (lt)" title="Lietuvių (lt)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/et/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ee.svg" width="30" alt="Eesti (et)" title="Eesti (et)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/lv/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/lv.svg" width="30" alt="Latviešu (lv)" title="Latviešu (lv)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/sl/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/si.svg" width="30" alt="Slovenščina (sl)" title="Slovenščina (sl)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/mt/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/mt.svg" width="30" alt="Malti (mt)" title="Malti (mt)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ga/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ie.svg" width="30" alt="Gaeilge (ga)" title="Gaeilge (ga)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/kn/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="ಕನ್ನಡ (kn)" title="ಕನ್ನಡ (kn)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ml/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="മലയാളം (ml)" title="മലയാളം (ml)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/or/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="ଓଡ଼ିଆ (or)" title="ଓଡ଼ିଆ (or)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/pa/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/in.svg" width="30" alt="ਪੰਜਾਬੀ (pa)" title="ਪੰਜਾਬੀ (pa)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ne/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/np.svg" width="30" alt="नेपाली (ne)" title="नेपाली (ne)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/si/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/lk.svg" width="30" alt="සිංහල (si)" title="සිංහල (si)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/my/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/mm.svg" width="30" alt="မြန်မာ (my)" title="မြန်မာ (my)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/km/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/kh.svg" width="30" alt="ខ្មែរ (km)" title="ខ្មែរ (km)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ha/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ng.svg" width="30" alt="Hausa (ha)" title="Hausa (ha)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/yo/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ng.svg" width="30" alt="Yorùbá (yo)" title="Yorùbá (yo)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ig/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ng.svg" width="30" alt="Igbo (ig)" title="Igbo (ig)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/am/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/et.svg" width="30" alt="አማርኛ (am)" title="አማርኛ (am)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/uz/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/uz.svg" width="30" alt="Oʻzbekcha (uz)" title="Oʻzbekcha (uz)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/ka/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ge.svg" width="30" alt="ქართული (ka)" title="ქართული (ka)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/hy/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/am.svg" width="30" alt="Հայերեն (hy)" title="Հայերեն (hy)"></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/i18n/bs/README.md"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/flags/ba.svg" width="30" alt="Bosanski (bs)" title="Bosanski (bs)"></a>
</div>

<br/>
<br/>

<a id="first-run"></a>

## Install, connect a provider, then route through one endpoint

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/works-zero-config.svg" width="100%" alt="Four steps to use OmniRoute. Install with npm install -g omniroute, run omniroute, connect a provider and create an API key in the dashboard, then call http://localhost:20128/v1 with model auto."/>

```bash
# After connecting a provider, create your OmniRoute key in Dashboard → API Keys:
curl http://localhost:20128/v1/chat/completions \
  -H "Authorization: Bearer YOUR_OMNIROUTE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Hello!"}]}'
```

<sub>`auto` needs an eligible route. A fresh installation can have no eligible keyless targets, and a keyless provider may reject third-party clients. Providers marked `tos: avoid`, including Kiro, are excluded from automatic routing by default; connecting an account does not override that setting. See the [Free Tiers Guide](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/getting-started/FREE-TIERS-GUIDE.md) before choosing a provider.</sub>

<sub>Copy-paste quickstart scripts for **Python, Node.js, PHP and cURL**: [`examples/quickstart/`](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/examples/quickstart/). Step-by-step version: [Quick Start](#quick-start).</sub>

<br/>

<br/>

# The Promise

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/promise-pillars.svg" width="100%" alt="The Promise — One endpoint and 423 providers. Automatic fallback keeps routing while another healthy target is available. Six pillars: resilient fallback across 423 providers · up to 95% token savings on eligible workloads · $0 to start with 140+ providers with a free offer and 54 recurring/keyless free-forever providers · 39 CLI/agent integrations through one config · OpenAI, Claude, Gemini and Responses API compatibility at /v1 · production controls including circuit breakers, TLS stealth, MCP 110 tools, A2A, memory, guardrails, evals and 65,000+ static test declarations across 9,500+ tracked test files."/>

<br/>
<br/>

# Why OmniRoute?

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/why-pain-fix.svg" width="100%" alt="Why OmniRoute — stop juggling 10 dashboards, dead API keys and surprise bills. Ten daily pains vs fixes: quota expiring unused → maximize subscriptions; rate limits mid-coding → 4-tier auto-fallback (Subscription → API → Cheap → Free); tool outputs burning tokens → RTK + Caveman compression (15–95%); expensive APIs → cost-optimized routing that tries lower input-token prices first; every tool its own setup → one endpoint, one dashboard; AI blocked → 3-level proxy + TLS stealth; dead keys → 3-layer resilience (circuit breakers, key cooldown, model lockout); team sharing one subscription → key pools with fair-share quotas; prompts through someone's cloud → local-first with AES-256-GCM encrypted keys; no spend visibility → live analytics (usage, quota, savings, p95 latency)."/>

<div align="center">

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/tier-cascade.svg" width="100%" alt="OmniRoute request flow: your IDE or CLI (Claude Code, Cursor, Cline…) calls one local endpoint (http://localhost:20128/v1); the OmniRoute Smart Router (RTK + Caveman compression, 22 routing strategies, circuit breakers, TLS stealth, MCP, A2A, guardrails) can fall back across 4 provider tiers while an eligible healthy target remains — Tier 1 Subscription, Tier 2 API Key, Tier 3 Cheap and Tier 4 Free."/>

</div>

<br/>

<div align="center">

## Supported by our Open Source Friends

</div>

<p align="center">
  <a href="https://platform.kimi.ai?track_id=track-8197581fdd7d4139a0f562e4a03c3798&aff=omniroute">
    <img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/public/sponsors/kimi-k3-banner.png" width="100%" alt="Kimi K3 — Open Frontier Intelligence · 2.8T parameters · 1M-token context"/>
  </a>
</p>

> **Want to join as an Open Source Friend?** These are the companies that back open source and help keep OmniRoute moving — and we say publicly where every token they give us goes. Reach out: [diegosouza.pw@outlook.com](mailto:diegosouza.pw@outlook.com)

<table>
  <tr>
    <td align="center" width="150">
      <a href="https://platform.kimi.ai?track_id=track-8197581fdd7d4139a0f562e4a03c3798&aff=omniroute">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="public/providers/kimi-logomark-dark.svg">
          <img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/public/providers/kimi-logomark-light.svg" width="64" alt="Kimi (Moonshot AI)"/>
        </picture>
      </a>
      <br/><b>Kimi</b><br/><sub>Moonshot AI</sub><br/><br/>
      <img src="https://img.shields.io/badge/Founding_Friend-1783FF?style=flat-square" alt="Founding Open Source Friend"/>
    </td>
    <td>
      Thanks to <b>Kimi (Moonshot AI)</b>, our founding Open Source Friend, for backing this project! Kimi is the AI lab behind the open-weight K2 and K3 model families — <b>Kimi K3</b> delivers a 1M-token context window, native vision and frontier-level coding at a fraction of closed-model prices, and works out of the box with Claude Code, Codex and every coding tool OmniRoute serves.
      <br/><br/>
      <b>What Kimi's support powers:</b> Kimi's API credits power OmniRoute's AI-validated release pipeline — the <i>merge validation powered by Kimi K3</i> stage that reviews every pull request before it ships — plus day-to-day feature development. First-class Kimi support ships on both rails: the direct <a href="https://platform.kimi.ai?track_id=track-8197581fdd7d4139a0f562e4a03c3798&aff=omniroute">Kimi API</a> (<code>kimi-k3</code>) and the <a href="https://www.kimi.ai/code?aff=omniroute">Kimi Code coding plan</a> (OAuth and API key). OmniRoute is also the first Brazilian open-source project in Kimi's support program. <a href="https://platform.kimi.ai?track_id=track-8197581fdd7d4139a0f562e4a03c3798&aff=omniroute"><b>Get a Kimi API key with 15% extra credits →</b></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="150">
      <a href="https://cheaperinference.com/?utm_source=omniroute">
        <img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/public/providers/cli-generic.svg" width="64" alt="Cheaper Inference"/>
      </a>
      <br/><b>Cheaper Inference</b><br/><sub>cheaperinference.com</sub><br/><br/>
      <img src="https://img.shields.io/badge/Open_Source_Friend-31f889?style=flat-square&labelColor=04170d" alt="Open Source Friend"/>
    </td>
    <td>
      Thanks to <b>Cheaper Inference</b>, an OmniRoute Open Source Friend, for backing this project! Cheaper Inference is a cost-ranked gateway that resells 42 frontier models — Claude, GPT-5.x, Gemini, Kimi K3, GLM, DeepSeek, Grok and MiniMax — behind one OpenAI-compatible endpoint, routing each request to the cheapest eligible provider without ever charging above the model maker's list price.
      <br/><br/>
      <b>First-class support in OmniRoute:</b> Chat Completions, the native <code>/v1/responses</code> endpoint, vision, tool calling and 3 image models (<code>grok-imagine</code>, <code>nano-banana-pro</code>, <code>nano-banana-2</code>, reachable as <code>cheaperinference/&lt;model&gt;</code>). <a href="https://cheaperinference.com/?utm_source=omniroute"><b>Get an API key →</b></a>
    </td>
  </tr>
</table>

<sub>Links tagged <code>aff=omniroute</code> are partner links. They fund the project at no extra cost to you.</sub>

<br/>

<details open>
<summary><sub><b>🎟️ Affiliates Promo</b> — free signup coupons from providers we don't sponsor (click to expand)</sub></summary>

<sub><i>This section is for referral/coupon codes only. Sponsored partnerships live in <b>🤝 Supported by our Open Source Friends</b> above. OmniRoute has no sponsorship or partnership with the providers listed here — these are public coupons anyone can use.</i></sub>

<table>
  <tr>
    <td align="center" width="120">
      <a href="https://agentrouter.org/register?aff=70LM">
        <img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/public/providers/cli-generic.svg" width="32" alt="AgentRouter"/>
      </a>
      <br/><sub><b>AgentRouter</b></sub><br/><sub>agentrouter.org</sub>
    </td>
    <td>
      <sub><b><a href="https://agentrouter.org/register?aff=70LM">AgentRouter</a></b> — Referral link (official site: <a href="https://agentrouter.org">agentrouter.org</a>) · <b>daily $25 check-in credit</b>, and sign-ups with an invite code get $50 more (checked 2026-11-28; free server, expect higher latency — best for testing, not production). First-class support in OmniRoute since <b>v3.8.50</b>: Chat Completions, the Anthropic-compatible wire format and the OpenAI-compatible path. Its public model list currently shows <code>gpt-6.1-sol</code> and <code>gpt-5.6-sol</code>. <b><a href="https://agentrouter.org/register?aff=70LM">Sign up →</a></b></sub>
      <br/><br/>
      <sub>⚠️ <i>Affiliate link — OmniRoute has no sponsorship or partnership with this provider.</i></sub>
    </td>
  </tr>
</table>

<sub>Know another provider with a generous free signup coupon that benefits OmniRoute users? Open an issue and we'll add it here.</sub>

</details>

<br/>

## Combos: the flagship

1. **Start with `auto`.** Set the model in your OpenAI-compatible client. OmniRoute builds a virtual combo from connected providers and scores candidates live.
2. **Save a combo for more control.** Choose a name, target list and strategy, then use that name as the model. The strategy sets which target goes first and how the rest are tried.

A combo routes across models automatically. On quota exhaustion, provider failure or model lockout, it tries the next eligible, healthy target.

### Zero-config: just use `auto`

```bash
curl http://localhost:20128/v1/chat/completions \
  -H "Authorization: Bearer <your-omniroute-key>" \
  -H "Content-Type: application/json" \
  -d '{"model": "auto", "messages": [{"role": "user", "content": "Hello"}]}'
```

Variants tune the weights. Last-known-good routing stays with the last successful provider until it fails, then rescores. `auto/fast` and `auto/cheap` express preferences without guaranteeing the fastest or cheapest model.

| Model ID            | Behavior                                                                                                                                                                                                                                                |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `auto`              | Balanced default weights.                                                                                                                                                                                                                               |
| `auto/fast`         | Favors low latency and provider health.                                                                                                                                                                                                                 |
| `auto/cheap`        | Favors lower catalog prices.                                                                                                                                                                                                                            |
| `auto/coding`       | Quality-first weights for code generation.                                                                                                                                                                                                              |
| `auto/smart`        | Quality-first weights with 10% exploration (default 5%).                                                                                                                                                                                                |
| `auto/lkgp`         | Explicit last-known-good routing with the same weights as `auto`.                                                                                                                                                                                       |
| `auto/subscription` | Uses only live-verified plan quota. Returns HTTP 503 when none is available and avoids billed fallback.                                                                                                                                                 |
| `auto/thrifty`      | Plan → keyless → free → cheap → premium. May reach billed models and returns to the plan when quota and cooldown allow.                                                                                                                                 |
| `auto/offline`      | Favors quota and rate-limit headroom. Requests still go to your providers.                                                                                                                                                                              |
| `auto/chaos`        | One model per provider in parallel, up to five by default or ten when configured. One upstream call per model. Returns the top-ranked reply or the last successful panel reply if the top model fails. Use `fusion` to synthesize replies with a judge. |

Category and optional tier examples include `auto/coding:fast`, `auto/coding:free`, `auto/reasoning:pro` and `auto/vision`. If no connected candidate matches, the request returns HTTP 503 and the pool stays narrow. [Auto-Combo guide](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/routing/AUTO-COMBO.md) · [Subscription-first routing](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/routing/SUBSCRIPTION_LADDER.md)

<a id="routing-strategies"></a>

*(README truncated for display. [Read the full README on GitHub](https://github.com/cheaper-inference/OmniRoute)).*
