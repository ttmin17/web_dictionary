---
slug: cheaper-inference-omniroute
name: OmniRoute
tagline: "~11.8B free tokens a month. 505 providers, 76 with free access. 297
  free models. One OpenAI-compatible endpoint. Smart routing, quota-aware
  fallback, "
summary: 11.8B\ free tokens a month. 505 providers, 76 with free access. 297
  distinct free models.
categories:
  - agent-frameworks
tags:
  - a2a
  - ai-agents
  - ai-gateway
  - anthropic
status: active
quality_percentile: 94
selection_reason: quality_percentile
first_seen: 2026-10-26
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: cheaper-inference/OmniRoute
  official_vendor: false
  license: MIT
signals:
  stars: 94046
  last_commit: 2026-12-14T16:45:41Z
  stars_delta_7d: 1333
  stars_growth_pct: 1.4
  trending_score: 1352.17
  rank_current: 8
  rank_delta: -1
  velocity_source: snapshot_delta
  sparkline_4w:
    - 89722
    - 91286
    - 92713
    - 94046
language: en
needs_keys: false
prerequisites:
  - node
readme_source:
  repo: cheaper-inference/OmniRoute
  path: README.md
  branch: release/v3.8.56
  fetched_at: 2026-12-14T17:04:24.370Z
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

**Created by [Diego Souza](https://github.com/diegosouzapw)**

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/readme-hero.svg" width="100%" alt="OmniRoute — Never stop coding. Every AI tool → 505 providers — 140+ with a free offer — through one endpoint. Claude Code, Codex, Cursor, Cline, Copilot & Antigravity into FREE Claude / GPT / Gemini with auto-fallback. RTK + Caveman stacked compression saves 15–95% tokens (~89% avg) — never hit limits. 505 AI providers · 140+ with a free offer · 22 routing strategies · $0 to start. ~11.8B free tokens a month adding up every catalog row, ended offers included"/>

<br/>

**~11.8B\* free tokens a month. 505 providers, 76 with free access. 297 distinct free models.**

OmniRoute puts the free tiers of dozens of AI providers behind a single `/v1` API, along with your paid keys and any custom OpenAI-compatible or Anthropic endpoint endpoint. It picks a route for each request and moves to the next provider when one hits its limit. It tracks every quota, so you know what is left, and prompt compression makes each quota last longer. All of it is free and open source.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/MainOmniRoute-dark.png">
  <img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/screenshots/MainOmniRoute.png" alt="OmniRoute Dashboard" width="820"/>
</picture>

<a href="https://youtu.be/rBZS48ftpuY" target="_blank">
  <img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/public/images/omniroute-video.jpg" alt="Watch OmniRoute Video" width="820"/>
</a>

[![npm version](https://img.shields.io/npm/v/omniroute?logo=npm&color=e5ac82&labelColor=20211c)](https://www.npmjs.com/package/omniroute)
[![npm downloads per month](https://img.shields.io/npm/dm/omniroute?label=npm%2Fmonth&logo=npm&color=e5ac82&labelColor=20211c)](https://www.npmjs.com/package/omniroute)
[![Docker Hub](https://img.shields.io/docker/v/cheaperinference/omniroute?label=Docker%20Hub&logo=docker&color=e5ac82&labelColor=20211c)](https://hub.docker.com/r/cheaperinference/omniroute)
[![Docker pulls](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fcheaper-inference%2FOmniRoute%2FHEAD%2Fdocs%2Fbadges%2Fdocker-pulls.json&color=e5ac82&labelColor=20211c)](https://hub.docker.com/r/cheaperinference/omniroute)
[![Latest release](https://img.shields.io/github/v/release/cheaper-inference/OmniRoute?label=latest%20release&logo=github&color=e5ac82&labelColor=20211c)](https://github.com/cheaper-inference/OmniRoute/releases/latest)
[![Release asset downloads](https://img.shields.io/github/downloads/cheaper-inference/OmniRoute/total?style=flat&label=release%20asset%20downloads&logo=github&color=e5ac82&labelColor=20211c)](https://github.com/cheaper-inference/OmniRoute/releases)
[![Stars](https://img.shields.io/github/stars/cheaper-inference/OmniRoute?style=flat&logo=github&logoColor=white&label=Stars&color=e5ac82&labelColor=20211c)](https://github.com/cheaper-inference/OmniRoute)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square&color=e5ac82&labelColor=20211c)](https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/LICENSE)

<p align="center">
  <a href="https://www.npmjs.com/package/omniroute"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/npm.svg" height="48" alt="Install OmniRoute with npm"/></a>
  <a href="https://hub.docker.com/r/cheaperinference/omniroute"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/docker.svg" height="48" alt="Run OmniRoute with Docker"/></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/releases/latest"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/macos.svg" height="48" alt="Download OmniRoute for macOS"/></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/releases/latest"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/windows.svg" height="48" alt="Download OmniRoute for Windows"/></a>
  <a href="https://github.com/cheaper-inference/OmniRoute/releases/latest"><img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/assets/badges/linux.svg" height="48" alt="Download OmniRoute for Linux"/></a>
</p>

<br/>

</div>

<a id="free-tokens"></a>
<div align="center">

## ~11.8B\* Free Tokens / Month Across Third-Party Free Tiers

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/free-tier-budget.svg" width="100%" alt="OmniRoute free-tier budget card. ~11.8B free tokens a month adding up every catalog row, ended offers included; ~135M a month counting each shared quota once. Up to ~266M in your first month with one-time signup credits. 34 pools with a published quota and 342 catalog rows with free access behind one endpoint, catalog audited 2026-12-10. The bar shows where the real figure comes from, one segment per pool. Signup credits and free providers without a token cap are listed apart and never added to it. Live used and remaining tokens on /dashboard/free-tiers."/>

</div>

> **Everything here is free. No paywall. Other catalogs charge from US$ 19 a year to US$ 49 for lifetime access to live data. Here everything is free forever**
> <br/>
> <br/> Bring your own provider accounts.** These are third-party free tiers, not a token grant from OmniRoute. Sign up, get credentials where a provider asks for them, and connect the ones you can use. Each provider sets its own limits, availability and terms.
> Animated summary of the live `/dashboard/free-tiers` page. How each figure is counted: **[docs/reference/FREE_TIERS.md#how-we-count](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/reference/FREE_TIERS.md#how-we-count)**.
> <br/> <sub>Catalog last audited on 2026-12-10. The figures move both ways. A provider ends a free tier and the real number drops. A new one lands and it climbs. We publish what the catalog computes, never a rounded-up best case.</sub>

<br/>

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

<p align="center"><b><a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/ROADMAP.md">Roadmap</a></b> · <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/ops/RELEASE_STRATEGY.md">Release strategy</a> · <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/ops/LTS_GO_NO_GO.md">LTS GO/NO-GO checklist</a> · <a href="https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/SECURITY.md#lts-support-window-v39x">LTS support window</a></p>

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

<sub>`auto` needs an eligible route. A fresh installation can have no eligible keyless targets, and a keyless provider may reject third-party clients. Providers marked `tos: avoid`, including Kiro, are excluded from automatic routing by default; connecting an account does not override that setting. See the [Free Tiers Guide](https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/getting-started/FREE-TIERS-GUIDE.md) before choosing a provider.</sub>

<sub>Copy-paste quickstart scripts for **Python, Node.js, PHP and cURL**: [`examples/quickstart/`](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/examples/quickstart/). Step-by-step version: [Quick Start](#quick-start).</sub>

<br/>

<br/>

# The Promise

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/promise-pillars.svg" width="100%" alt="The Promise — One endpoint and 505 providers. Automatic fallback keeps routing while another healthy target is available. Six pillars: resilient fallback across 505 providers · up to 95% token savings on eligible workloads · $0 to start with 140+ providers with a free offer and 57 recurring/keyless free-forever providers · 39 CLI/agent integrations through one config · OpenAI, Claude, Gemini and Responses API compatibility at /v1 · production controls including circuit breakers, TLS stealth, MCP 110 tools, A2A, memory, guardrails, evals and 65,000+ static test declarations across 9,500+ tracked test files."/>

<br/>
<br/>

# Why OmniRoute?

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/why-pain-fix.svg" width="100%" alt="Why OmniRoute — stop juggling 10 dashboards, dead API keys and surprise bills. Ten daily pains vs fixes: quota expiring unused → maximize subscriptions; rate limits mid-coding → 4-tier auto-fallback (Subscription → API → Cheap → Free); tool outputs burning tokens → RTK + Caveman compression (15–95%); expensive APIs → cost-optimized routing that tries lower input-token prices first; every tool its own setup → one endpoint, one dashboard; AI blocked → 3-level proxy + TLS stealth; dead keys → 3-layer resilience (circuit breakers, key cooldown, model lockout); team sharing one subscription → key pools with fair-share quotas; prompts through someone's cloud → local-first with AES-256-GCM encrypted keys; no spend visibility → live analytics (usage, quota, savings, p95 latency)."/>

<div align="center">

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/tier-cascade.svg" width="100%" alt="OmniRoute request flow: your IDE or CLI (Claude Code, Cursor, Cline…) calls one local endpoint (http://localhost:20128/v1); the OmniRoute Smart Router (RTK + Caveman compression, 22 routing strategies, circuit breakers, TLS stealth, MCP, A2A, guardrails) can fall back across 4 provider tiers while an eligible healthy target remains — Tier 1 Subscription, Tier 2 API Key, Tier 3 Cheap and Tier 4 Free."/>

</div>

<br/>

## Available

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

### Or build your own: 22 routing strategies

```bash
omniroute combo create my-pool --strategy fill-first \
  --models "provider-a/model-1,provider-b/model-2"
```

The CLI accepts 15 of 22 strategies. The dashboard and combos API accept all 22.

| Strategy            | Behavior                                                                                                                                                                                    |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `auto`              | Rank candidates live with the 16-factor Auto-Combo scorer.                                                                                                                                  |
| `cache-optimized`   | Prefer the account likely to hold the prompt prefix in cache.                                                                                                                               |
| `context-optimized` | Try the largest known context window first.                                                                                                                                                 |
| `context-relay`     | Keep your order and pass a conversation summary when switching accounts.                                                                                                                    |
| `cost-optimized`    | Sort by catalog input-token price, unknowns last. Final request cost can differ.                                                                                                            |
| `expiry-first`      | Spend quota likely to expire, highest leftover per hour until reset first.                                                                                                                  |
| `fill-first`        | Stay on the first available target until it runs out or fails, then move on.                                                                                                                |
| `fusion`            | Query a panel in parallel and have a judge synthesize one answer.                                                                                                                           |
| `headroom`          | Choose the most free capacity across 5-hour and weekly windows.                                                                                                                             |
| `jev`               | TypeSafe Jev picks which entries in your ranked list run. Turn on `COMBO_JEV_STRATEGY_ENABLED` to send an excerpt per request and use paid TypeSafe calls. With it off, your order applies. |
| `least-used`        | Pick the target with the fewest recorded requests in this combo.                                                                                                                            |
| `lkgp`              | Try the last successful provider first, otherwise keep your order.                                                                                                                          |
| `p2c`               | Sample two targets and pick by success rate and latency.                                                                                                                                    |
| `pipeline`          | Feed each step's output into the next target in sequence and return only the final answer.                                                                                                  |
| `priority`          | Try targets in your order. Session stickiness preserves it.                                                                                                                                 |
| `quota-weighted`    | Skip exhausted accounts and draw by leftover quota and in-flight load.                                                                                                                      |
| `random`            | Shuffle for each request. The same first target can repeat.                                                                                                                                 |
| `reset-aware`       | Score remaining quota and time to reset across session and weekly windows.                                                                                                                  |
| `reset-window`      | Try the account whose quota window resets soonest.                                                                                                                                          |
| `round-robin`       | Rotate in order, three successes per target by default.                                                                                                                                     |
| `strict-random`     | Deal from a shuffled deck so each target leads once before repeats.                                                                                                                         |
| `weighted`          | Draw a first target by weight and keep the rest as fallbacks. The split is statistical. Use `round-robin` for strict rotation.                                                              |

Quota strategies use live data where providers report it, including 5-hour and weekly subscription windows. `fusion` and `pipeline` make multiple upstream calls per request.

The 16-factor scorer uses quota, health, cost, latency, task fit, stability, tier priority, tier affinity, specificity match, context affinity, cache affinity, session availability, reset-window affinity, connection density, quality and reliability. Weights vary by profile. Cache affinity, reset-window affinity and reliability have zero weight by default. [Scoring factors](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/routing/AUTO-COMBO.md#how-it-works-persisted-auto-combos)

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/strategies-grid.svg" width="100%" alt="Animated grid showing how all 22 public OmniRoute combo routing strategies select, order, or chain targets."/>

In a saved combo with `strategy: "auto"`, `config.routerStrategy` selects `rules`, `score`, `cost` (`eco`), `latency` (`fast`), `sla-aware` (`sla`), `lkgp`, `nadir` or `decision`. [Auto router strategies](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/routing/AUTO-COMBO.md#auto-router-strategies)

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/auto-router-strategies.svg" width="100%" alt="Eight auto router strategies with example picks and aliases grouped. Nadir and decision fall back to rules when their deciders are unavailable."/>

### Resilience is built in: 3 independent layers

Failures are handled at three scopes, so one bad model does not take down its account, and one bad account does not take down its provider.

<img src="https://raw.githubusercontent.com/cheaper-inference/OmniRoute/release/v3.8.56/docs/diagrams/resilience-layers.svg" width="100%" alt="OmniRoute resilience: 3 independent self-healing layers, the right layer for the right failure. Layer 1, provider circuit breaker (whole provider): trips only on 408/500/502/503/504, opens after 8 failures for OAuth providers or 12 for API-key providers, resets after 60s or 30s into a HALF-OPEN probe, lazy recovery; while OPEN the combo reroutes to the next provider. Layer 2, connection cooldown (one key or account): base 5s OAuth or 3s API-key, exponential backoff with an anti-thundering-herd guard, success clears the error state; one cooling key is skipped while sibling keys keep serving. Layer 3, model lockout (one model): per-model 429, 404 or access denials lock just that model, never the whole connection. Terminal states (banned, expired, credits exhausted) wait for the operator; they are not cooldowns."/>

#### If a whole provider is down

The **provider circuit breaker** opens after 8 (OAuth) or 12 (API key) failures with status 408, 500, 502, 503 or 504. Combos skip that provider while it is open. After 60 s or 30 s, one probe request decides whether it closes.

#### If one key or account is rate-limited

The **connection cooldown** benches only that connection, with exponential backoff from 5 s (OAuth) or 3 s (API key). Other keys for the same provider keep serving.

#### If one model is refused

The **model lockout** blocks only that model on that connection after a per-model 429, 404 or access denial. Other models on the same connection keep serving.

Banned, expired and out-of-credit connections are terminal states, not cooldowns: they wait for you to fix them.

*(README truncated for display. [Read the full README on GitHub](https://github.com/cheaper-inference/OmniRoute)).*
