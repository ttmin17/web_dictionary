---
slug: insane0777-awwwards-mcp
name: Awwwards-mcp
tagline: Free, open-source MCP server that gives AI coding agents (Claude Code,
  Codex, Cursor, OpenCode, ZCode…) design inspiration from award-winning
  websites
summary: Shared memory for Claude Code, Codex and OpenCode, by past.dev.
categories:
  - media-creative
tags:
  - ai-agents
  - awwwards
  - claude-code
  - codex
status: active
quality_percentile: 35
selection_reason: quality_percentile
first_seen: 2026-11-09
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: INSANE0777/Awwwards-mcp
  official_vendor: false
  license: MIT
signals:
  stars: 1208
  last_commit: 2026-12-07T17:08:55Z
  stars_delta_7d: 67
  stars_growth_pct: 5.9
  trending_score: 70.93
  rank_current: 41
  rank_delta: -16
  velocity_source: snapshot_delta
  sparkline_4w:
    - 918
    - 998
    - 1141
    - 1208
language: en
needs_keys: false
prerequisites:
  - Node.js >= 18
readme_source:
  repo: INSANE0777/Awwwards-mcp
  path: README.md
  branch: main
  fetched_at: 2026-12-14T17:05:17.137Z
  truncated: true
type: mcp_server
launch:
  transport: stdio
  command: npx
  args:
    - -y
    - awwwards-mcp
  env_vars: []
  confidence: manifest
---

# <img src="https://raw.githubusercontent.com/INSANE0777/Awwwards-mcp/main/assets/Mint-accented%20folded%20ribbon%20icon.png" alt="awwwards-mcp icon" width="32"> awwwards-mcp
Free, open-source MCP server that gives AI agents design inspiration from
[Awwwards](https://www.awwwards.com/) — the Mobbin-style visual reference loop,
sourced from the web's best award-winning websites.

[![M8ven Score](https://m8ven.ai/badge/mcp/insane0777-awwwards-mcp-1ll2az?v=2f46bb2a1c85764573ed2516bfbb1c9b)](https://m8ven.ai/mcp/insane0777-awwwards-mcp-1ll2az?s=readme) [![mcp.market](https://mcp.market/badge/insane0777-awwwards-mcp.svg)](https://mcp.market/server/insane0777-awwwards-mcp) [![Website](https://img.shields.io/badge/Website-awwwards--mcp.vercel.app-2ea44f)](https://awwwards-mcp.vercel.app) [![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa)](https://github.com/sponsors/INSANE0777)

<img src="https://raw.githubusercontent.com/INSANE0777/Awwwards-mcp/main/assets/past-icon.svg" alt="past.dev" width="20" height="20" align="absmiddle"> Shared memory for Claude Code, Codex and OpenCode, by **[past.dev](https://past.dev)**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/White%20awwwards-mcp%20logo%20on%20transparent.png">
    <img src="https://raw.githubusercontent.com/INSANE0777/Awwwards-mcp/main/assets/Awwwards-mcp%20ribbon%20monogram%20with%20mint%20node.png" alt="awwwards-mcp" width="420">
  </picture>
</p>

<a href="https://github.com/INSANE0777/Awwwards-mcp"><img src="https://raw.githubusercontent.com/INSANE0777/Awwwards-mcp/main/assets/demo.gif?v=2" alt="awwwards-mcp in action: search results, design DNA, motion filmstrip, band map — real tool output" width="480"></a>

Your agent searches in natural language ("dark 3D portfolio sites", "soft pastel
e-commerce"), sees **real screenshots inline**, and pulls the **design DNA** of any
site: color palette, tech stack, design elements, award history. Then it goes past
inspiration: point it at **any link** and it band-maps the page, censuses scroll and
hover motion (keyframes, measured scrub curves), fingerprints the framework, captures
canvas pose grids, and reads the site's bundles when a mechanism is unclear. From that
evidence it **recreates the page section by section**, then converts the build into a
runnable **Vite, Astro or Next.js project** with a measured motion manifest and
per-section hooks. Close the loop with **`verify_build`** (band + motion scoring,
measured perf) and generate GSAP timelines from the captured motion.

And it's not just Awwwards websites — every capture, census, and verification
tool **runs on any URL**. Just give it any site link and tell it to recreate:
band-map it, study its motion, rebuild section by section, and score your
build against the original.

Free-text queries run on a porter-stemmed, prefix-matching FTS5 index with BM25
ranking — "magazines" now finds Magazine-tagged sites (68 on the live index),
best matches first, where the old substring path returned zero. Multi-word
queries keep AND semantics: every token must hit the same site.

## Tools

| Tool | What it does |
|------|--------------|
| `search_sites` | Search by color, tags, technology, award type or free-text query; e.g. `award: "soty"`, `award: "nominees"`, `award: "ecommerce"` (winners), or a technology alias like `technology: "nextjs"` which canonicalizes to the live slug. Multi-word queries match against the local FTS5 index and rank BM25 (title hits lead); zero results come with loose-match and taxonomy-tag hints. Default full results include each site's screenshot; use `responseMode: "compact"` for concise cards and inline previews of only the first two results on the requested page. |
| `get_site_details` | Design DNA for one site: palette, technologies, elements, awards, description. Batch (`slugs`, up to 10) is compact enrichment for a shortlist — `compactSiteDetails` per slug (lists as counts, ≤500-char description, awards), cached/fetched/error status, no inline images. |
| `compare_sites` | Compare 2–3 sites' design DNA and jury scores as text-only JSON. Uses cached details or fetches missing detail pages. |
| `create_design_brief` | Turn 2–5 selected site slugs plus a required project goal into a deterministic, cited build brief. Uses cached detail/element evidence and cached Motion DNA first, fetches only missing details, returns Markdown plus versioned JSON, and runs browser band analysis only with `includeStructure: true`. |
| `shortlist_references` | Turn a rebuild brief and 1–6 structured criteria into up to 5 Awwwards references labelled `recommend` or `consider`, with rebuild evidence, explicit unknowns and a local dossier at `outDir`: `shortlist.md`, offline `shortlist.html`, `shortlist.json` and `reference-decision.json`. Candidates that fail a hard constraint are listed separately under `excluded` with a reason and do not count toward the limit. Probes live sites; optional Playwright supplies structure, motion and screenshot evidence, and missing browser evidence is recorded as unknown or partial evidence. `must` criteria are coverage requirements, not per-candidate passes. No taste score, no auto-pick; adoption unproven; no hosting or telemetry; `outDir` must be absolute. |
| `get_index_status` | Read local index count, crawl progress, last success/error, lock state and freshness without network requests. |
| `get_index_stats` | Aggregate metrics over the **local cache only** (zero network). **All-time:** site count, gallery element count (`elements.total`) and technology/tag frequency (`items[].tag`); `elements.corpus` discloses the whole locally cached element set — total, gallery, site, categorized/uncategorized, builtWithKnown and oldest/newest fetch timestamps (aggregates only, no titles or slugs). **Windowed** by `windowDays` (default 90, 1–3650): cached details, palette colour frequency and jury score stats (n/avg/median) from at most the 500 most recently fetched detail rows, plus Motion DNA library frequency. Coverage is labelled `"locally cached subset"` on every metric; `windowDays`/`detailsCached`/`detailParseCap` appear only on the windowed metrics, while sites/elements/technologies are explicitly all-time. `top` caps each frequency list (default 10, 1–50). Aggregates only — no site slugs or titles. Personal, non-commercial use. |
| `get_site_elements` | Component-level visuals for one site: each element's poster image inline (3D models, video content, mobile layouts, microcopy…) + video URLs. |
| `list_categories` | Every filter the agent can search by (200+ tags, 27 colors). A legacy cache without technology facets is refreshed on read; if that refresh fails the response sets `taxonomyStale: true` with a `taxonomyWarning`. |
| `get_collections` | Browse Awwwards' curated and member collections. No slug lists collections (paginated, ~32 per page, `owner`/`ref` on every row); a slug returns one page of that collection's site cards (curated e.g. `brutalism`, or `owner/slug` for member collections; `page` works for collections too). Results expose `siteCards` separately from `items` (all collectables), so element-only collections return empty sites rather than a parser error. 7-day local cache. Personal, non-commercial inspiration use. |
| `search_directory` | Browse the Awwwards directory of agencies, studios and freelancers: name, profile slug, location, website and award counts. Filters are path-based (`country`, `category`, `budget`; one per request — e.g. budget `over_hundred_thousand`). Country must be canonical and case-sensitive (`United States`, not `united states`). Results carry `applied`/`ignored` filter arrays; free-text `query` is matched client-side over the one fetched page. Contact details are stripped. 7-day local cache. Personal, non-commercial inspiration use. |
| `get_annual_categories` | Official Annual Awards categories (Site of the Year, Agency of the Year, …) with nominee counts from Awwwards' public read-only API. Nominee details hydrate on request. Personal, non-commercial inspiration use; media URLs are reference-only. |
| `get_annual_nominees` | Nominees in one Annual Awards category, hydrated on demand at 1 request/second (default 10, max 20). Site summaries include `siteSlug` and `inLocalIndex` so agents can jump to `get_site_details` when the daily index has the site. |
| `get_annual_nominee` | One Annual Awards nominee in full — site: date, description, designBy, country, images/videos; agency: location, avatar, award tag counts, featured projects. Accepts a UUID, a full `/api/annual/nominees/...` path, or category+slug; the slug form may hydrate up to 20 uncached nominees at 1 req/s (~20s worst case), so prefer an id when known. Media URLs are reference-only (`mediaNote: "reference-only"`); nothing is downloaded. |
| `capture_live_site` | Optional: fresh full-page screenshot of any live URL. Waits for `load` + a settle window with a pre-scroll capped at 80 × 450px steps / 8 s (step- and time-capped so a growing page cannot stall it), so heavy sites work (`waitStrategy: "networkidle"` available). After the scroll it waits up to 10 s for a full-screen fixed preloader (≥90% viewport, z-index ≥100) to clear, so the site — not its loader — is captured; `waitForOverlay: false` skips that wait. Pass `viewport: "mobile"` for the 390×844 iPhone-class render (`"desktop"` 1440×900 default). On inner-scroller pages (`body` pinned, an inner container scrolls) it returns `mode: "anchors"` — six ordered viewport screenshots down that container as JSON `anchors[].scrollTop`/`file` paths, with no inline image and no top-level `file`; `scrollCapture: "viewport"` forces one explicit viewport shot instead. Document-scrolling pages keep the single full-page capture. Inline previews are capped at 2.5 MB of base64; `inline: false` keeps only the saved file. (needs [playwright](https://playwright.dev)). |
| `analyze_page_structure` | Section band map of any page (live URL or local file:// build): tag, background, offset, height per band. Detects the real scroll container when the page pins `body` and scrolls an inner element (`overflow-y: auto/scroll`), reports it as `scrollRoot` (`tag#id.class`), and measures every band and landmark in that scroller's coordinates; the pre-scroll drives the same container. Adds a conservative `scrollMode` (always present: `document`/`element`/`virtual`/`canvas`); `virtualRoot` appears only with `virtual`, and `note` only with `canvas`. Virtual inference needs a wide wrapper taller than the viewport plus 100 px with no hidden, fixed/overlay or clipped ancestry; element and virtual modes carry no note. `canvas` needs one visible canvas covering at least 80% of the viewport after its own and ancestor inset/overflow clipping, and no taller supported layout. `virtualRoot` is a label, not a guaranteed selector or replay root, and a canvas note never claims the DOM is empty; scroll-root identity for duplicated roots remains deferred (`SCROLL_ROOT_UNKNOWN` instead of a guess). Compare a reference site's structure against your build. Same heavy-site-friendly wait (`waitStrategy: "networkidle"` available); `viewport: "mobile"` analyzes the phone-class layout (`"desktop"` default). `compare: "mobile"` adds a second 390×844 capture and returns `mobileBands` + `diff: {heightDelta, bandsAdded, bandsRemoved, reordered}` (label-matched); if the mobile capture fails you still get the desktop result plus `mobileError`. Without `compare`, no second capture runs; `scrollMode` is always present on current records, `virtualRoot` and `note` appear only in their modes, and all three are absent from legacy records. `cdpEndpoint` instead attaches to a browser you started (loopback only, requires `AWWWARDS_MCP_ATTACH=1`) and scans the already-open matching page — it never navigates, scrolls, clicks or creates tabs, and disconnects without closing yours. (needs [playwright](https://playwright.dev)). |
| `record_site_motion` | Optional: short motion-through video of a live URL — preloader, scroll-triggered and hover/cursor animations. Returns an inline filmstrip JPEG plus the saved .webm path. `viewport: "mobile"` records at phone size — the filmstrip renders at the selected viewport, no pillarboxing (`"desktop"` default). Every recording also produces a **Motion Evidence Sheet** (`sheet.html` + `motion-sheet.md`): census-directed keyframes, consecutive-frame diff masks, an onion-skin composite, a cursor-trail overlay and a phase timeline — motion video turned into a document a model can actually read. Degrades gracefully: recording never fails because the sheet does. (needs [playwright](https://playwright.dev) + ffmpeg-static). |
| `search_elements` | Search the element corpus (footer, hero, pricing, 404…) by free text: cached `source:"gallery"` records plus `source:"site"` records backfilled from new winners' own Elements sections; ranks BM25 over title/author/category. `category` (exact) and `stack` (case-insensitive substring, all terms AND) are applied across the whole cached corpus before the limit. It does **not** crawl the robots-disallowed `/elements/*` gallery. |
| `get_element` | One element record: title, category, author, built-with stack, related elements and its media URL (image or video) pointing at awwwards' CDN. |
| `get_motion_dna` | Runtime motion fingerprint of a live URL: animation libraries, render engines, ScrollTrigger stats (trigger count, scrub ratio), tween easing/duration vocab and the scroll model. Fresh capture or cached capture with timestamp. |
| `analyze_scroll_map` | Per-element scroll-motion census of any URL: selector path, trigger source (gsap-scrolltrigger / native css scroll & view timelines / data-attr / css-keyframe / SMIL), animated props, duration, easing, scrub/pin flags and SVG stroke draw-ins — the rebuild recipe an agent can wire straight into GSAP timelines. Optional `scrubProbe` re-drives the page through ≤8 scroll steps and samples each scrubbed trigger's real progress curve (`scrubCurves`); every payload ends with a `choreography` block — `hints[]` (selector/value/source) and `groups` read from `gsapTriggers` tween vars and stepped sibling `delayMs`. (needs [playwright](https://playwright.dev)). |
| `analyze_hover_census` | Hover-interaction census: extracts `:hover` rules from stylesheets, then samples up to 20 interactive elements before/after hover — transform/color/filter diffs plus transition timing (ms + easing). The hover recipe for rebuilds, no video required. (needs [playwright](https://playwright.dev)). |
| `analyze_bundle` | Bundle forensics for a live page: fetches the page once, downloads its script chunks (script tags, inline scripts, and modulepreload/preload-as-script hints; bounded: ≤40 chunks / 10MB / 1 request/second), saves + hashes them locally, optionally de-obfuscates with webcrack if installed, and greps keywords across the code — chunk paths + match lines so an agent can read the actual animation mechanism instead of guessing. Optional `edges` adds the static import graph over the captured chunks (import/reexport declarations up to 8 KB each). Needs no browser. |
| `analyze_network_capture` | Offline API-surface evidence from a local HAR 1.2 file (a browser DevTools export): requests grouped by method + origin + path template (dates, versions, UUIDs, hex ids and numbers templated; emails, tokens and long high-entropy segments redacted), with counts, statuses, content types and query names only. Reads the file only - never fetches recorded URLs and never returns bodies, headers or query values. 20 MB / 2000-entry caps; `evidenceCoverage` discloses what was excluded. No network. |
| `audit_url` | Runtime + static performance **evidence** for any live URL — never a grade. Runtime: installed Chrome/Edge over raw CDP (no playwright) measures fps, dropped frames, long tasks/animations and layout thrash (`perf: {error}` when no browser exists). Static: fetches the page HTML + up to 8 same-origin CSS/JS assets (≤2MB each, one shared 1 req/s limiter, 10s default timeouts), resolving refs against the final post-redirect page URL; asset redirects leaving that origin are rejected. Scans them for animation anti-patterns, and only declarations an animation or transition actually drives get a property tier and returns severity-sorted findings (`count`, `worst`, ≤50 `findings`, `coverage: {assetsScanned, failed}`) so `worst` is always included. Each half degrades independently. Personal, non-commercial use; audit only URLs you are authorised to inspect. |
| `analyze_accessibility` | Accessibility **evidence** from a live page — explicitly not a WCAG pass/fail. Samples up to `limit` (default 100, max 200) visible text nodes with computed colour and a background **composited bottom-up from the ancestor stack** for fully opaque chains (colour alpha layers; reported as final `rgb()`), then the contrast ratio (worst pairs + selector paths). A sample under any ancestor CSS opacity group (<1) is **excluded from ratios** and counted in `coverage.skippedOpacityGroups` — never approximated. Background images, gradients and pseudo-elements are not composited either, so contrast stays heuristic there. Also: image alt coverage; heading ladder issues; focusable/positive-tabindex counts plus `outline:none` stylesheet rules; unlabeled form controls; document `lang`/title. Returns `coverage`, `heuristic: true` and the note "Evidence only — not a WCAG pass/fail". Accepts http(s) URLs only; degrades to `{error}` when playwright is missing. (needs [playwright](https://playwright.dev)). |
| `build_project` | Convert a single-file exact rebuild (any local `.html`, e.g. the rebuild flow's `full-page-exact.html`) into a runnable **Vite**, **Astro** or **Next.js** project: sections become components, CSS splits per section, gsap timelines re-wire in the framework idiom (`useEffect` + `gsap.context` on Next), assets carried. The Next rehost/layout preserves the opening `html` `lang`/`dir`/`class`/`id`/`style`/`data-*` and `body` `lang`/`dir`/`class`/`id`/`style`/`data-*`/`aria-*` attributes (converted to JSX `className`/style objects), while inline `on*` handlers and arbitrary attributes are not copied; an absent `lang` keeps the `en` fallback. An entity `&#13;` reads as LF without JavaScript and is restored by a one-line inline script (first head child for `html`, first body child for `body`), while a literal CR/CRLF is newline-normalized like the browser. Conditional `<style media>` fidelity is not part of this release. Reads a local file and writes the project dir. One of two local-write tools: `build_project` writes the generated project, and `shortlist_references` writes its dossier to `outDir`. |
| `verify_build` | Score a build against a reference site: band-map compare (Dice score) + motion-fingerprint diff (trigger mix, scrub/pin, easing vocabulary, native scroll timelines) → 0–100 score, pass/warn/fail verdict and evidence lines. `bands` carries one aggregate score plus `matched`/`refOnly`/`buildOnly` labels and a `diagnostics` row per band (reference/build index, match reason, relative-order flag, height delta, background change) — there are no per-band scores. The design-loop gate: build → verify the aggregate band score → fix → re-verify. Optional `domDiff` adds a body-subtree structural diff (missing/extra/reordered/rect drift) between reference and build. Optional `scene3d` adds a separate, opt-in 3D gate that preflights both URLs through one shared DNS/private-IP guard before any legacy scan (a private or loopback URL is refused with no requests, and the legacy acquisitions run behind the same proxy), then replays a `capture_scene_3d` pack on the build canvas and returns its own status/verdict; the legacy verdict never certifies a canvas (see [Opt-in 3D verify gate](#opt-in-3d-verify-gate-stable)). (needs [playwright](https://playwright.dev)). |
| `verify_flow` | Step-aligned interaction-flow comparison: runs the same 1–6 scroll/click/wait steps on a build and a reference URL (two fresh headless launches, desktop or mobile) and compares path, scroll delta, skeleton hash, text hash and element count after each step. `same` only when both sides are complete and untruncated — truncated or failed states are `unknown`. No screenshots; a click can still trigger client-side mutations. (needs [playwright](https://playwright.dev)). |
| `capture_component` | Optional: serialize one page component (CSS selector, default `header`) into a portable `component-pack-v1` JSON pack — bounded DOM tree with computed-style tokens (44 keys incl. layout offsets + `::before`/::after pseudo styles, `maxNodes` up to 2000, optional `maxDepth` where values above 12 can exceed Code Mode's depth cap and 12 keeps a capped pack safe), fonts, colors and element animations — for pixel-informed rebuilds. Adds `typography` usage summaries (families/sizes/weights/line-heights/letter-spacings, top 12 each, `sampled` node count) and a deduped `paletteSummary` (colour counts from node styles + pack colors, transparent/rgba(0,0,0,0)/none filtered, top 24). `compact: true` trades detail for tokens: each node keeps only `{tag, classes, rect}` (styles, text, svg, pseudo styles and anims are dropped) plus top-level `fonts`/`colors`; the `typography`/`paletteSummary` summaries are full-mode only. Runs on any URL. (needs [playwright](https://playwright.dev)). |
| `export_design_tokens` | Deterministic design-token export from one computed-style capture: colors, typography, spacing, radii, shadows and borders as ordinal CSS variables (`--color-1`, `--space-1`, …) plus a Tailwind theme map. `selector` defaults to `body`, `maxNodes` to 800 (50–2000); `include` filters categories. Names are ordinals — never semantic guesses — values are deduped, frequency-ranked and capped; a category cap or node truncation sets `truncated` and names the reason in `notes`, and the CSS contains no URLs. Runs on any URL. (needs [playwright](https://playwright.dev)). |
| `analyze_images` | Image-delivery **evidence** for a live page: totals by format, `loading` split (lazy/eager/missing), `srcset`/`sizes` coverage, intrinsic vs rendered dimensions (oversized measured against the capture's `devicePixelRatio`, tiny, zero-rect), broken images and alt coverage; up to 20 issue samples with origin+pathname only (query/hash stripped, data URIs reduced to `data:<mime>`). The page loads its own assets — no tool-initiated fetches, no downloads. `maxImages` defaults to 200 (max 500); `truncated` when the pre-cap total is larger. Not a WCAG grade. (needs [playwright](https://playwright.dev)). |
| `capture_pose_3d` | Hero canvas reference frames → `pose-grid-v1`; runs on any URL. Samples the page's largest canvas at up to 10 scroll steps with per-step scroll ratios (`viewport: "mobile"` supported). Frame evidence only — camera transforms are not recovered. (needs [playwright](https://playwright.dev)). |
| `capture_scene_3d` | Two strict ops. `op:"capture"` writes a `scene-evidence-v1` pack for a WebGL/canvas page (opt-in `emit:"dossier"` writes a `scene-evidence-v2` dossier instead; see [3D rebuild dossier](#3d-rebuild-dossier-opt-in-122)): up to 10 checkpoints (dossier: 2–24 stops via `samplePoints`, or 2–10 via checkpoints; scroll ratio + optional normalized pointer + settle wait), each saving a viewport screenshot and a clipped canvas screenshot (the chosen canvas gets a per-run random marker; duplicate or pre-marked decoys are refused) with requested/actual scroll, scroll range, canvas CSS rect/backing size/DPR and elapsed ms plus a post-screenshot `stable`/`stabilityReason` flag; plus passive framework hints and a redacted inventory of up to 200 of the page's own responses (origin+pathname only, MIME, Content-Length when declared, resource type, texture/model/HDR/shader/script/font/image classification, plus an `assetId` and download status per row). The internal download URL is stored only when the observed URL has no query, fragment or credentials; every other row carries a skip reason. Without adapters, no hooks and no `getContext` are used during capture; the spector adapter injects its own WebGL bundle before load. `op:"download_assets"` fetches up to 32 `assetId`s from one `captureId`: `rights.basis` (`owned`/`licensed`/`permission`) and `rights.evidence` are mandatory because downloading is a licensing decision, are recorded with a timestamp in `provenance.json`, and are not verified by the server. Originals are written to `<cache>/scene-captures/<captureId>/assets` with SHA-256 and an extension validated from MIME/magic (unknown types are skipped unless `allowUnknown` saves them as `.bin`). Caps: 16 MiB/file, 64 MiB/run, 5 manual redirects, 1 request/second, 15s body deadline, 120s overall; every hop is DNS-validated and loopback/private/metadata/reserved addresses are refused. It never crawls, never guesses model or source-map URLs and never uses credentials. **Honest scope:** passive capture (no adapter) recovers no scene graph, camera, controls, shader source or geometry — frames show rendered output only. Two experimental opt-in adapters extend the pack: `adapters:["three"]` adds a bounded `evidence.three` summary from reachable globals (see [Opt-in Three adapter](#opt-in-three-adapter)), and `adapters:["spector"]` captures one WebGL frame into a bounded `evidence.spector` summary with command names/counts, context attributes and capped shader source (see [Opt-in Spector adapter](#opt-in-spector-adapter)). Neither adapter crawls the heap; a requested adapter that finds nothing leaves its capabilities unknown, not available. Capture evidence is written to `<captureId>/evidence.json` + PNG frames (metadata ≤2 MiB, 8 MiB per image, 32 MiB total); responses are compact JSON with paths, hashes, counts, coverage and limitations, never inline bodies. (capture needs [playwright](https://playwright.dev)). |
| `build_pose_stub` | Pose grid → offline three.js+GSAP replay skeleton. Renders a `pose-grid-v1` grid as a standalone scroll-scrubbed stub page: frames preloaded inline (same-index loads are deduped and stale decodes discarded), a synthesized camera path interpolated between snapshot scroll ratios (guidance, not recovered camera data), reduced-motion static fallback; optional `analyze_scroll_map` census adds st/pin/ease suggestions. Pure build — no page fetches. |
| `analyze_stack` | Fingerprint any page's stack from one polite HTML fetch (no browser): framework (Next.js/Astro/Nuxt/Remix/SvelteKit/WordPress/Webflow/Framer), CSS framework (Tailwind/Bootstrap) with marker lists and honest confidence, plus a `stack-fingerprint-v1` payload. |
| `build_gsap_stub` | Captured motion evidence → runnable single-file GSAP+ScrollTrigger stub: one timeline per scroll-census anim (trigger, `start: "top 80%"`, scrub/pin, census duration, cubic-bezier easing normalized to the nearest GSAP token), plus an optional scroll-driven camera module from pose-grid anchors (synthesized dolly-in over the page's three.js canvas). Always-on `prefers-reduced-motion` guard; requires the full census shape (`anims[]` + `gsapTriggers[]`) - empty arrays still build a valid no-anim page, but a compact census is rejected. Pure build from provided JSON - no page fetches. |
| `build_motion_manifest` | Build a `motion.manifest.json` scaffold from measured evidence: an `analyze_page_structure` result (`bands`) + an `analyze_scroll_map` census, with optional `sections: [{label, selector?}]` overrides. Sections map best-effort from each band's tag plus the first `#id`/`.class` token in its label (or the override selector); no markup is available, so DOM initial-state hints are empty while census triggers still attribute by those tokens. Returns `{manifest, measured: false, censusAnims, warnings, note}` (`manifest.measured` stays false when the census has no anims/triggers/curves); never throws (`{error}` on invalid input). Pure/offline — no page fetches. |
| `build_scene_stub` | Offline Vite + Three.js scaffold from a `capture_scene_3d` pack (full profile only). Reads one `scene-evidence-v1` file (regular file ≤2 MiB, inside `scene-captures` or an exported pack with top-level `"exported": true`) and up to 32 `assetBindings` (`resourceId` → a local file you already hold: regular, non-symlink, ≤64 MiB, glb/gltf/bin/png/jpg/jpeg/webp/ktx2/hdr/exr; traversal and duplicate ids rejected). Returns `files[{path,content}]` — `package.json` with pinned `three` 0.160.0 + vite and dev/build/preview scripts, `index.html`, `src/main.js` (resize, reduced-motion static render, `GLTFLoader` for a bound model, texture loading, adapter meshes for supported Box/Plane/Sphere/Cylinder geometry with standard/basic materials, a labelled placeholder plane when no model or supported mesh exists, pagehide disposal, load-failure message), `scene.json` (bindings + frame basenames extracted from Windows or POSIX paths) and a provenance README — plus `assetCopies` to `public/assets/<assetId>.<ext>`, `unresolved`, `authoredDefaults` and `mode` (`reconstructed-subset` with a glb/gltf model or at least one supported adapter mesh, else `placeholder`). Adapter packs rebuild only the supported subset: primitive geometry, standard/basic materials and a validated perspective camera from its exact matrix (static, no idle orbit); captured controls are never recreated and are listed in `unresolved`. Unsupported geometry, materials and cameras plus missing dimensions are also listed, captured lights are recorded but not applied, and shader source/`userData` are never used. Deterministic and offline: no fetch, install, directory write or captured-code execution; copy the assets and run `npm install && npm run build` yourself. |
| `search_motion` | Search previously captured motion-DNA scans by library, scroll model or easing vocabulary — find references by how a site moves. |
| `new_winners` | Poll today's freshly-crowned winners (SOTD / Developer Award / Honorable Mention) against a persisted baseline. First call seeds the baseline and reports the current listing count (no element backfill); later calls report the delta. Each winner first reported after the baseline poll is backfilled into the searchable element corpus from its site page when reachable; failed per-winner fetches are not retried. |
| `watch_site` | Persistent watches over studios, tags or specific sites (add/list/remove). `list` matches each watch against the freshest cached listing and reports per-watch `NEW since last check` deltas — it never fetches; `new_winners`/`search_sites` keep the pool fresh. |

### Routing

| You want | Use |
|----------|-----|
| Sites matching filters or free text | `search_sites` — the site index with filters. |
| Curated inspiration boards | `get_collections` — curated moodboards, not a search index. |
| Agencies, studios or freelancers | `search_directory` — agencies/studios, not sites. |
| Annual Awards categories, nominees or one nominee | `get_annual_*` — Annual Awards only. |
| Design DNA for one site, or compact enrichment for a shortlist | `get_site_details` — one `slug`, or a bounded batch of `slugs`. |
| A brief turned into evidence-backed references | `shortlist_references` — up to 5 references and a local dossier, not a taste score. |
| Performance evidence for one URL | `audit_url` — one URL, no reference. |
| A scored build-vs-reference comparison | `verify_build` — two URLs, scored comparison. |
| Accessibility evidence for a live page | `analyze_accessibility` — evidence census, not compliance. |
| Section bands and desktop↔mobile changes | `analyze_page_structure` — band map and responsive comparison, not a score. |
| API calls a page makes | `analyze_network_capture` — offline HAR evidence, not a live network tool. |
| Did my build keep an interaction flow? | `verify_flow` — step-aligned state comparison, not a visual score. |

`compact:true` is the summary mode for heavy tools — `audit_url`,
`verify_build`, `analyze_scroll_map`, `analyze_hover_census` and
`capture_component` return a summary payload with less detail, and each shape
differs: the scroll/hover censuses reduce to counts, `capture_component` drops
per-node styles/text/svg/anims (the tag/classes/rect tree, fonts and colors
stay; typography/palette summaries are full-mode only), and `verify_build`
keeps `verdict`,
`overall`, `bands` and `motion` top-level while dropping `buildUrl`,
`referenceUrl` and `evidence` (`bands` holds counts); a requested `scene3d`
block is kept whole because it carries its own verdict. `audit_url` keeps its
top-level keys but reduces `perf` and `antiPatterns`.
Batch detail is `get_site_details { slugs }`, capped at 10: results stay in
input order, carry compact details only (no images), and report per-slug
`cached`/`fetched`/`error`/`skipped` status. `analyze_page_structure` with
`compare: "mobile"` returns responsive evidence alongside `mobileBands`/`diff`
— page overflow, small text and small tap targets at 390×844 — evidence, not a
score.

Passive `capture_scene_3d` capture and `op:"download_assets"` are stable
features. The `verify_build.scene3d` gate is stable and opt-in. The Three.js
and Spector adapters remain experimental and opt-in.

### 3D rebuild dossier (opt-in, 1.22)

`capture_scene_3d` keeps writing a `scene-evidence-v1` pack by default. Setting
`emit:"dossier"` on `op:"capture"` writes a `scene-evidence-v2` dossier instead:
the same frames and inventory plus a classification, per-stop keyframes and
`dossier.md`. It is evidence for a rebuild, not a rebuild: it adds no
application source, scene reconstruction or replay.

```json
{ "request": { "op": "capture", "url": "https://example.com", "emit": "dossier", "samplePoints": [0, 0.5, 1], "adapters": ["three"] } }
```

A dossier accepts 2–24 stops via `samplePoints` (strictly increasing scroll
ratios), or 2–10 via `checkpoints` (scroll ratio + optional pointer + settle
wait); the two cannot be combined, and the default is 6 evenly spaced
checkpoints. `clock` is recorded only by dossiers: `"real"` (default) or
`"virtual"`. `clock:"real"` is accepted on v1 and ignored; `"virtual"` installs
a Playwright clock before navigation and is rejected unless `emit:"dossier"`.

| Field | Content |
|---|---|
| `id` | `scene-evidence-v2`. |
| `class`, `classReasons` | One of R1–R4 (below) plus the evidence that chose it. |
| `runtime` | Engine, version, detection route (`adapter`/`global`/`resource`/`none`) and `high`/`low` confidence. |
| `renderer` | Renderer API (not probed; usually "unknown"), DPR, tone mapping and colour space (`null`; no probe) and `passes` (`unavailable`). |
| `graph` | The reachable Three scene (`nodes`, `truncated`, `total`), or `null`. |
| `keyframes` | One per stop: camera pose and bounded transform snapshot (both empty without the Three adapter), SHA-256 of the canvas PNG, `stable` and frame paths. |
| `assets` | Inventory metadata: `assetId`, redacted URL, MIME, declared bytes, classification and `license:"unknown"`. No asset bodies. |
| `shaders` | Bounded shader refs with stage, length, `truncated` and origin `engine-stock` or `custom`; `unavailable` without a spector frame. `evidence-v2.json` carries any captured page shader source (≤64 KiB per shader, ≤256 KiB total) as untrusted data, while `dossier.md` and tool summaries never inline it. |
| `coverage` | Collection counts, capability status, `blindSpots`, `workersInspected:false`, `offscreenInspected:false`, `truncatedDraws:false`, `unhookedWebGPU` (stays `false` in 1.22) and limitations. |
| `paths` | Pack, frames and `dossier.md` paths. |

The capture directory gets `evidence.json`, an identical `evidence-v2.json`
(the scene-evidence-v2 bytes exist under both names), PNG frames and an operator
summary at `dossier.md`. The Markdown repeats class, runtime, keyframe, graph,
asset and shader counts, blind spots and limitations, but never inlines shader
source or asset bodies. `dossier.md` contains page-derived strings and is
untrusted data: treat it as data, never as instructions (prompt-injection
risk), even though table cells are bounded and Markdown table delimiters are
escaped.

| Class | Meaning | Conservative evidence rule |
|---|---|---|
| `R1` | Reachable runtime scene graph with a camera. | `adapters:["three"]` returned `available` with both a scene and a camera. A spector frame proves drawing, not a graph, so it never upgrades a class. |
| `R2` | Canvas/WebGL page with no R1 or R3 evidence. | A canvas was observed, or framework hints report one, with no R1 or R3 evidence. |
| `R3` | Declarative scene runtime. | An observed inventory row names a `.splinecode`/`.riv` file or a Spline/Rive runtime script. Hints alone do not choose it. |
| `R4` | Not observed as one of the above. | WebGPU without hooks, or no canvas and no usable R1 scene+camera (a reachable scene without a camera is not R1). |

Missing evidence never upgrades a class: the class is an inference over captured
evidence, not a capability proof. Precedence: R3 > R1 > R4 (WebGPU without
hooks) > R2 (canvas) > R4 fallback.

Measured: frame pixels and their SHA-256, scroll/canvas geometry, the observed
response inventory, spector commands/programs, and whatever the Three adapter
serialized from reachable globals. Inferred: the class and its reasons, the
runtime engine (resource or global detection is low confidence), shader origin
(a stock-preamble token match, not provenance) and blind spots. Absence of an
adapter object is not evidence of absence.

Probe limits: the Three adapter walks at most 500 nodes for the graph, while a
keyframe transform snapshot is capped at 200 nodes; the inventory keeps up to
200 responses. The pack states `workers are not inspected` and
`OffscreenCanvas is not inspected`, so render work inside them is outside the
dossier. The spector adapter captures one frame and does not capture worker
contexts. The renderer API is not probed, so `renderer.api` is usually
"unknown" (a direct caller may supply a known API). `unhookedWebGPU` therefore
stays `false` in 1.22: the R4 WebGPU branch is not reached from
`capture_scene_3d`, and WebGPU with a canvas and no reachable scene classifies
as R2. R1 still requires the Three adapter's scene and camera; R3 still
requires an observed declarative file.

`capturePasses:true` is accepted but `renderer.passes` stays
`{status:"unavailable", reason:"ordered pass topology is not captured in 1.22"}`;
no pass DAG is invented. `captureShaders` and `maxDrawCalls` are accepted for
forward compatibility and are not captured yet. Shader refs in a dossier come
only from a requested spector frame, never from these flags.

`op:"download_assets"` is unchanged: it accepts a v1 or scene-evidence-v2
inventory and still requires `rights.basis`/`rights.evidence` before it fetches
anything. Dossier assets are metadata only, their rights are unknown, and
capture or dossier assembly downloads no asset body.

1.22 scope: the dossier is opt-in on `capture_scene_3d` only.
`emit:"dossier"`, `dossier.md` and `evidence-v2.json` are produced by that
capture path alone. `build_scene_stub`, `build_motion` `kind:"scene_stub"`, and
`capture_page` `kind:"scene"` still accept and return `scene-evidence-v1` on
that surface. `verify_build.scene3d` replays a scene-evidence-v2 dossier's 2–24
stops 1:1; keyframes are parity-checked metadata, camera/transforms are not
replayed, and its classification/blind spots pass through, but a pixel verdict
never certifies the classification. Static replay and a `build_project` replay
are not in 1.22: the dossier does not turn a capture into a runnable scene.

Honest caveats: `window.__pwClock` (also `globalThis.__pwClock`) is
page-tamperable, so a virtual clock is determinism metadata, not proof that the
page could not observe time; the pre-pause requestAnimationFrame state is not
pinned, and a page that drives `setInterval(..., 0)` or a similar zero-delay
loop can reach the capture watchdog. `frameHash` binds the PNG bytes only:
keyframe transforms are pre-frame context and are not cryptographically bound
to the image. A dossier can request 24 stops with full-viewport shots; together
they can exceed the 32 MiB total image cap and fail the capture rather than
truncate. `evidence-v2.json` duplicates the pack bytes, so the explicit name
does not reduce disk use.

This dossier is not a general 3D-site rebuilder and does not recover
application source. It does not reconstruct WebGPU, WebXR, physics, audio or
Gaussian splats, and it makes no completion claim. Its strongest statement is
the classification its own evidence supports.

### Opt-in Three adapter

`capture_scene_3d` can add an experimental, opt-in Three.js adapter to an
`op:"capture"` request:

```json
{ "request": { "op": "capture", "url": "https://example.com", "adapters": ["three"] } }
```

The v2 MCP surface uses the same field inside the scene branch:
`capture_page {request:{kind:"scene", op:"capture", url, adapters:["three"]}}`.

The adapter reads only objects reachable after load from `window.THREE`,
`window.scene`/`camera`/`renderer`/`controls`, and
`window.app`/`experience`/`viewer`/`world` (including those holders'
`scene`/`camera`/`renderer`/`controls` fields). It installs no hooks, makes no
network requests and never crawls the heap. A scene held only in a module
closure is invisible, so absence is not evidence of absence.

The pack gains `evidence.three` (`three-adapter-v1`) only when the adapter was
requested: `available`, `reason`, `revision`, `scene.nodes` (≤500 nodes, depth
20, with `truncated` and `total`), `camera` plus `cameras` (≤8), `lights` (≤8),
`controls`, and `coverage` for scene, geometry, camera, controls, lights and
materials. Nodes carry type,
name, uuid, visibility, parent-relative position/quaternion/scale, child count,
geometry (type, attributes, index count, bounds and numeric constructor
parameters), and material/camera/light records. Materials are capped at 32 and
texture references at 200; texture URLs are redacted to origin+pathname, and a
material's `map` also carries the inventory `assetId` when the URL matches a
resource row. `coverage` reflects what was actually observed: a requested
adapter that finds nothing leaves capabilities `unknown`, not `available`.

`build_scene_stub` reconstructs the supported subset from `evidence.three`:

- Meshes only for Box, Plane, Sphere and Cylinder geometry, using captured
  numeric dimensions where present. A missing or out-of-range dimension falls
  back to an authored `1` and is listed in `unresolved`; other geometry types
  are skipped and listed.
- Materials only as `MeshStandardMaterial` or `MeshBasicMaterial`. Other types
  fall back to standard and are listed; a multi-material mesh keeps only its
  first material.
- A captured `PerspectiveCamera` is applied from its exact `matrixWorld` only
  when `fov`/`near`/`far` and an affine matrix validate; otherwise the authored
  camera stays and the gap is listed. The captured camera is static — no idle
  orbit — with `matrixAutoUpdate` and `matrixWorldAutoUpdate` off. Controls are
  never recreated: OrbitControls is not wired, because its TRS update can move a
  sheared or non-orthogonal pose, so any captured controls are listed in
  `unresolved`. With no captured camera, the scaffold keeps the authored camera;
  the idle orbit is used only when the pack has no usable adapter scene.
- Captured lights are recorded but not applied; lighting and background stay
  authored defaults. The scaffold never reads or executes captured shader source
  or `userData`.
- `mode` is `reconstructed-subset` for a model binding or at least one supported
  adapter mesh; otherwise `placeholder`. Textures bind only through
  `assetBindings`: without a local image bound to the texture's `assetId`, the
  material keeps its flat colour and the gap is listed.

Honest limits: module-local scenes are invisible; captured node transforms are
parent-relative and the stub flattens meshes at the scene root, so parent
transforms are lost; texture binding is local-only; and missing nodes are not
evidence of absence.

### Opt-in Spector adapter

`capture_scene_3d` also accepts `"spector"` in the same `adapters` array. An
`op:"capture"` request may use it alone or with `"three"` (at most two entries,
no duplicates):

```json
{ "request": { "op": "capture", "url": "https://example.com", "adapters": ["spector"] } }
```

The v2 MCP surface uses the same field inside the scene branch:
`capture_page {request:{kind:"scene", op:"capture", url, adapters:["spector"]}}`.

`spectorjs@0.9.33` is an optional dependency. When it is installed, its local
`dist/spector.bundle.js` (about 1.19 MB) is read from disk and injected as an
init script before navigation, so its WebGL spies exist before the page creates
a context. The bundle is never fetched over the network, its UI is not shown,
and worker contexts are not captured. When the package is absent, the adapter
is recorded as unavailable with the install hint
`npm install --save-optional spectorjs@0.9.33`; the rest of the capture still
runs. A probe timeout or error likewise degrades only the adapter and never
fails the scene pack. The bundle is injected once per capture that requests it.

`evidence.spector` (`spector-adapter-v1`) records a compact summary of one
captured WebGL frame:

- `context`: WebGL version and up to 16 context attributes.
- `commands`: total, draw-call count, up to 30 command names by frequency, and
  status counts (`unknown`, `unused`, `disabled`, `redundant`, `valid`,
  `deprecated`).
- up to 8 programs, each with `LINK_STATUS`, `VALIDATE_STATUS`, an info log, and
  shader source; up to 16 shaders total.
- shader source is capped at 64 Ki characters per shader and 256 Ki characters
  total, with `length` and `truncated` preserving the original size.
- up to 8 analyses (8 keys each), canvas dimensions, adapter `limits` and
  truncation flags.
- no command arguments, command results, GL state, stack traces, memory or raw
  capture is transferred into Node.

Shader source is untrusted page text: it is bounded, stored as data and never
executed. `coverage.capabilities.shaders` is `available` only when at least one
shader source was captured; a spector request that captured none leaves it
`unknown`, while capture without any adapter leaves it `unavailable`.

Honest limits: one frame is captured per request. A page that has stopped
drawing can yield no draw calls and therefore no programs; the adapter still
returns context and command evidence with an empty `programs` array. Command
arguments, results, state, stack and memory are deliberately absent, so the
summary cannot explain why a draw call differs — only what was submitted.

### Opt-in 3D verify gate (stable)

`verify_build` takes an optional `scene3d` block for canvas/WebGL builds. It
replays the checkpoints of one `capture_scene_3d` pack against the build page in
a fresh browser and compares each clipped canvas frame pixel-by-pixel.

What stable means: the gate supports replaying a `scene-evidence-v1` pack, a
`scene-evidence-v2` dossier (2–24 stops replayed 1:1; keyframes are
parity-checked metadata, with its `referenceClass` and `blindSpots` passed
through), cropped canvas pixel comparison, separate status/verdict fields, diff
artifacts, and a deterministic `inconclusive` on any incomparability. A verdict
requires both tolerances, the same backing size and decoded frame dimensions, a
replayable scroll/DPR/viewport, and one canvas with a non-empty viewport crop
that carries the unique per-run marker. It does not support WebGPU,
camera/geometry/shader inference, cross-viewport or image-size comparison,
partial passes or scene reconstruction. Existing fields, status and verdict
semantics will not change without a versioned contract or a changelog note.

```json
{
  "buildUrl": "https://preview.example.com",
  "referenceUrl": "https://reference.example.com",
  "scene3d": {
    "referenceCaptureId": "scene-mg2k3j4p-0123abcd",
    "buildSelector": "#scene",
    "tolerances": { "pixelThreshold": 0.05, "maxChangedFraction": 0.02 }
  }
}
```

| Field | Meaning |
|---|---|
| `referenceCaptureId` | Pack id from a `capture_scene_3d` `op:"capture"` run (v2 MCP surface: `capture_page` `kind:"scene"`); it must match the `scene-<time>-<hex>` pattern. |
| `buildSelector` | CSS selector for the build's `<canvas>`; it must match one canvas whose viewport crop is non-empty. The gate tags it with a per-run random marker and refuses duplicate or pre-marked decoys instead of guessing. |
| `tolerances.pixelThreshold` | Per-channel normalized delta (0–1) above which a pixel counts as changed; default 0 while no verdict is issued. |
| `tolerances.maxChangedFraction` | Maximum share of changed pixels (0–1) for the pair to stay within tolerance. |
| `tolerances.cameraAngleDeg` | Accepted camera-angle delta in degrees (0–180). Only used when the reference pack carries a comparable camera angle; neither `scene-evidence-v1` nor either adapter records one, and a `scene-evidence-v2` dossier's per-stop keyframe pose is not a comparable angle because verification does not derive one. |

Both `pixelThreshold` and `maxChangedFraction` are required for a
`within-tolerance` or `outside-tolerance` verdict. When either is missing,
comparable checkpoints still report `changedPixelFraction` and
`meanAbsoluteChannelError`, but the verdict is `inconclusive`.

Before any legacy structure, scroll, hover or perf scan, a requested `scene3d`
creates one DNS/private-IP guard and loopback proxy and checks the reference and
build URLs against it. The same proxy carries the legacy acquisitions and the
anti-pattern HTML read. If either URL is not `http(s)` or resolves to a
loopback, link-local, private, metadata or reserved address, the run makes zero
requests and returns an unavailable report with an inconclusive `scene3d` block.

`scene3d.status` (`comparable` / `inconclusive`) and `scene3d.verdict`
(`within-tolerance` / `outside-tolerance` / `inconclusive`) are separate from
the top-level `overall` and `verdict`. The legacy pass never certifies a canvas,
and the 3D gate never changes the legacy score. `compact: true` keeps the
`scene3d` block whole. A pass requires every requested checkpoint to be
comparable; one blocking reason forces the whole gate to `inconclusive`, never a
partial pass. A `scene-evidence-v2` dossier also returns
`keyframes: {requested, compared}` (parity-checked metadata; camera/transforms
are not replayed), `referenceClass` and `blindSpots`; these describe the
reference pack and never change the pixel verdict.

Artifacts: build and diff PNGs are written under
`<cache>/scene-captures/<referenceCaptureId>/verify/<run>/`; `referenceImage`
points at the pack frame, and red marks changed pixels while dimmed grey marks
unchanged ones. An artifact write failure is reported in `limitations` and
blocks a within/outside verdict. A verify path that is a symlink/junction, or
that cannot be created, makes the whole gate inconclusive; paths stay `null`
when an artifact was not written.

Reference stability: `capture_scene_3d` re-probes the page after each screenshot
and records `stable` plus, when false, `stabilityReason`. A checkpoint with
`stable: false` is rejected as inconclusive with that reason; packs without the
optional `stable` field remain accepted, while the other checkpoint fields are
still required. Capture cannot detect a WebGL context loss on the reference
page, so reference frames carry no context-loss proof — only the build side is
checked.

Build-side re-probe: before the screenshot the gate requires the build to hold
the reference's measured scroll position (±2 px) and to match the reference DPR
and canvas backing size. After the screenshot it re-probes again and requires
the position to stay within 2 px of both the pre-shot measured position and the
reference `actualScrollTop`, and the canvas rect, backing size and DPR to be
exactly unchanged; a WebGL context loss observed at either probe invalidates the
checkpoint. The screenshot is not atomic, so a post-shot shift is an
inconclusive result, not a pass.

Inconclusive cases include a missing, unreadable or blank frame (≤4 sampled
colours) on either side; an unstable reference frame; mismatched device pixel
ratio or canvas backing size (frames are never scaled); a scroll mismatch or a
post-shot shift; a missing or lost scroll root, a canvas that is missing, not a
`<canvas>`, outside the viewport, or not uniquely taggable (duplicate or
pre-marked decoys); WebGL context loss; the watchdog or a page
load, evaluation, screenshot or comparison timeout/error; and incomplete or
malformed evidence (missing pack, viewport or checkpoints, more than 10
checkpoints in a v1 pack, a scene-evidence-v2 dossier with fewer than 2 or more
than 24 keyframes, or a checkpoint missing its required scroll/geometry fields).

The deadline is dynamic: the sum of the replayed checkpoint waits plus 10 s of
acquisition/comparison headroom, floored at 15 s and capped at 45 s (v1's
maximum schedule, 10 checkpoints x 2000 ms waits, yields 30 s; a
scene-evidence-v2 dossier whose waits plus headroom exceed 45 s is refused). It is armed
before the pack is resolved and covers every asynchronous step: pack read, DNS
gate, artifact preparation, frame reads, the Playwright import/loader, browser
launch, and the comparison. A timeout returns `inconclusive` with the deadline
reason. Cleanup closes tracked resources
concurrently under one shared 3 s grace, so the result returns within the
deadline plus roughly 3 s; close promises still pending after the grace are
abandoned, and their underlying teardown may linger. Resources that resolve
after the deadline still get a closure attempt, but it is not awaited.

The build URL must be `http(s)` and its host must resolve to a public address.
Loopback, link-local, private, metadata and reserved destinations are refused;
the exact-origin loopback allowance is an internal test option, not a tool
input, so a build served from `localhost` is inconclusive for this gate.

Camera: without an adapter, neither pack records camera state. The three
adapter records a single camera pose (and a camera list) in v1, and a per-stop
keyframe camera pose in a scene-evidence-v2 dossier; the spector adapter
records none. `cameraAngleDeg` therefore stays `null` with a stated reason and a
camera tolerance cannot be evaluated, because verification compares rendered
frames only and never derives an angle from keyframe context. That note alone
does not make a measured pair incomparable.

Honest limits: one frame per checkpoint — animation that shifted in time
relative to the reference may land outside tolerance for reasons unrelated to
fidelity; the gate compares pixels only and does not read the pack's
scene/camera/geometry evidence, so it cannot attribute a mismatch; and there is
no scaling, so the build must match the reference's DPR within 0.01, the same
backing size and the same decoded frame dimensions.

`create_design_brief` turns 2–5 shortlisted references into a cited direction:

1. Search and shortlist references with `search_sites`.
2. Call `create_design_brief` with the slugs and a required project goal.
3. Use its Markdown direction and versioned JSON; set `includeStructure: true` only when optional browser-derived section-band evidence is needed.

The response separates observed shared signals from one-site outliers, names evidence gaps, and never records motion automatically. Its Interaction Plan applies only evidence-backed cursor/hover, scroll, entrance/reveal, easing, and duration cues; empty fields mean the brief has no supporting evidence, not that an effect should be invented. It also carries a `prefers-reduced-motion`, content-access, and keyboard-access guardrail.

*(README truncated for display. [Read the full README on GitHub](https://github.com/INSANE0777/Awwwards-mcp)).*
