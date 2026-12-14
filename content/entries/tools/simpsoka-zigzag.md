---
slug: simpsoka-zigzag
name: zigzag
tagline: Free, open-source embroidery software for Mac and Windows. Turn SVG
  artwork into machine embroidery, edit stitches visually, and create designs
  with A
summary: Visit zigzag.diy · Download for Mac, Windows, Linux or iPad
categories:
  - databases-memory
tags:
  - brother-skitch
  - embroidery
  - embroidery-digitizing
  - embroidery-software
status: active
quality_percentile: 49
selection_reason: quality_percentile
first_seen: 2026-11-30
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: simpsoka/zigzag
  official_vendor: false
  license: Apache-2.0
signals:
  stars: 1450
  last_commit: 2026-12-13T01:30:33Z
  stars_delta_7d: 62
  stars_growth_pct: 4.5
  trending_score: 64.77
  rank_current: 71
  rank_delta: -27
  velocity_source: snapshot_delta
  sparkline_4w:
    - 1278
    - 1388
    - 1450
language: en
needs_keys: false
prerequisites:
  - rust
readme_source:
  repo: simpsoka/zigzag
  path: README.md
  branch: main
  fetched_at: 2026-12-14T17:04:13.421Z
  truncated: true
type: agent_tool
tool:
  subcategory: memory_rag
  install_command: cargo install --git https://github.com/simpsoka/zigzag.git
  runtime: rust
  execution_mode: local
  has_mcp_support: false
---

<img src="https://raw.githubusercontent.com/simpsoka/zigzag/main/packaging/macos/AppIcon-dark.png" alt="ZigZag dark mode app icon" width="160" height="160">

# ZigZag

**[Visit zigzag.diy](https://zigzag.diy/)** · Download for
[Mac](https://github.com/simpsoka/zigzag/releases/latest/download/ZigZag.dmg),
[Windows](https://github.com/simpsoka/zigzag/releases/latest),
[Linux](https://github.com/simpsoka/zigzag/releases/latest) or
[iPad](https://apps.apple.com/us/app/zigzag-embroidery/id6841150393)

ZigZag is a visual embroidery editor built in Rust for performance, with
built-in **MCP (Model Context Protocol)** support so AI agents can create and
edit designs alongside you. Turn SVG artwork into stitches, fine-tune it in
the editor, and export **PES, DST, EXP, JEF, or VP3** for broad compatibility
with embroidery machines—or send designs directly to a **Brother Skitch
(PP1) over Bluetooth**, or to a **Brother or Baby Lock machine with Wireless
LAN over your network**.

Draw in Illustrator, draw in ZigZag, or let an agent draw. The Rust engine
and `zigzag` command-line tool power the same workflow outside the editor.

## See ZigZag in action

https://github.com/user-attachments/assets/94812f25-82f4-429f-85db-5e20c1d5e723

**Stitching on a Brother Skitch (PP1)**

<a href="https://github.com/simpsoka/zigzag/raw/refs/heads/main/packaging/media/skitch-pp1-demo.mp4">
  <img src="https://raw.githubusercontent.com/simpsoka/zigzag/main/packaging/media/skitch-pp1-demo.jpg" alt="Download the video of ZigZag stitching a design on a Brother Skitch PP1" width="320">
</a>

[Download the video (MP4, 1080p)](https://github.com/simpsoka/zigzag/raw/refs/heads/main/packaging/media/skitch-pp1-demo.mp4)
· [Original post on X](https://x.com/simpsoka/status/2115254318161182876).

## Download for Mac

**[Download ZigZag.dmg](https://github.com/simpsoka/zigzag/releases/latest/download/ZigZag.dmg)**

For Apple Silicon and Intel Macs, macOS 11 or later. Open the DMG, then drag
ZigZag into Applications. The release is signed and notarized by Apple.
No Rust installation is needed.

Or with [Homebrew](https://brew.sh):

```sh
brew install --cask simpsoka/zigzag/zigzag
```

To update a Homebrew installation:

```sh
brew upgrade --cask --greedy simpsoka/zigzag/zigzag
```

ZigZag also updates itself: it tells you when there's a newer release and
installs it when you say (ZigZag › Check for Updates…).

## Download for Windows

**[Download ZigZag for Windows](https://github.com/simpsoka/zigzag/releases/latest)**
— the `ZigZag-<version>-x86_64-windows-setup.exe` asset on the latest release.

For 64-bit Windows 10 (version 1709 or later) and Windows 11. Run the
installer: it needs no administrator rights, adds ZigZag to the Start menu
and to *Open with* for SVG and stitch files, and can put `zigzag-cli` on the
PATH. Uninstall it from Settings › Apps. The
`ZigZag-<version>-x86_64-windows.zip` asset holds the same files without an
installer: unzip it and double-click **ZigZag.exe**. Windows SmartScreen may
warn the first time a download runs; click *More info* → *Run anyway*. No
Rust installation is needed.

## Download for Linux

**[Download ZigZag for Linux](https://github.com/simpsoka/zigzag/releases/latest)**
— the `ZigZag-<version>-x86_64-linux.tar.gz` asset on the latest release.

For x86-64 Linux desktops with glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+),
X11 or Wayland, and OpenGL. Extract the archive and run `./zigzag-studio`
inside the extracted folder. It also includes the `zigzag` CLI and
`zigzag-mcp` bridge; no Rust installation is needed. See the included
`README.txt` for runtime dependencies and Bluetooth setup.

[Release notes and checksums](https://github.com/simpsoka/zigzag/releases/latest)
· [Changelog](https://github.com/simpsoka/zigzag/blob/main/CHANGELOG.md)
· [Publishing a release](https://github.com/simpsoka/zigzag/blob/main/RELEASE.md)

## Privacy

ZigZag works without an account, sends no usage statistics or crash reports,
and keeps your designs on your computer unless you share them. It asks GitHub
whether there's a newer release (Settings › General turns that off) and talks
to zigzag.diy only when you sign in, sync or share a design. The details are
in the [privacy policy](https://zigzag.diy/privacy/).

## Code signing policy

- **Mac:** releases are signed with the maintainer's Apple Developer ID and
  notarized by Apple.
- **Windows:** the installer and the three executables are signed in the
  maintainer's name, verified by Microsoft
  ([Azure Artifact Signing](https://learn.microsoft.com/azure/artifact-signing/)).
  Releases up to 0.1.11 were unsigned.

Windows releases are built and signed on GitHub Actions from the tagged
source ([windows-release.yml](https://github.com/simpsoka/zigzag/blob/main/.github/workflows/windows-release.yml)), and
the run fails if any of those files comes out without a valid signature.
Nothing built anywhere else is signed.

## Build

```sh
cargo build --release                        # CLI + MCP bridge, no system deps
cargo build --release --features gui,ble     # + the studio editor and Skitch upload
```

Linux needs the usual X11/Wayland and OpenGL dev libraries for `gui`. libdbus
is vendored for `ble`.

A copy built from source doesn't connect to zigzag.diy (sharing, signing in,
Cloud Designs, the font catalogue, support messages) or look for updates:
only ZigZag's own releases, built with `ZIGZAG_OFFICIAL_BUILD=1`, do.
`ZIGZAG_SERVER` points any build at a server of your own.

## Development

```
zigzag/
  src/svg.rs              SVG import (usvg): fill and stroke parts, transforms, text
  src/document/           editable document; settings saved back into SVG ids,
                          layout edits as SVG transforms, lettering
  src/params.rs           stitch settings tokens + fabric presets
  src/stitch/fill.rs      tatami fill (scanline sections, staggered rows)
  src/stitch/satin.rs     satin columns: two rails, auto-satin, underlays, short stitches, lean
  src/stitch/cat.rs       letters into satin columns by their chordal axis (strokes, joins, mitres)
  src/stitch/columns.rs   shapes that branch or have holes, cut into satin columns (`cut`)
  src/stitch/stroke.rs    running / triple-run stitch
  src/boolean.rs          polygon booleans and offsets (i_overlay)
  src/design.rs           planner: overlap removal, cap order, routing, trims
  src/route.rs            travel out of sight: a way through fills and under what covers
  src/checks.rs           digitizing checks (sizes, widths, lettering, hoop, travel in sight)
  src/machine/profile.rs  machine profiles: hoops and file format, built in (profiles.json) or your own
  src/formats/            PES (+PEC), DST, EXP, JEF, VP3, Skitch PEN writers;
                          PES/PEC/DST/EXP/JEF/VP3/CSE readers; preview; worksheet;
                          ZigZag's stitch-plan file (plan.rs)
  src/machine/            Skitch Bluetooth protocol (+ btleplug client, `ble` feature),
                          Brother Wireless LAN send (wlan.rs, over the system's curl)
  src/studio/             editor (egui on OpenGL via glow) + MCP server (`gui` feature)
  src/mcp_bridge.rs       stdio ↔ HTTP bridge for MCP clients that launch a command
```

Run the studio's tests with `cargo test --features gui` (plain `cargo test`
skips them).

- **Letter census:** `tools/census/census.sh NAME` sets every letter and digit of about 50 popular fonts of every kind of type (`tools/census/fonts.txt`) as a satin and counts how many come out clean on every measure (no filled parts, stitches off the letter, extra cuts, travel in sight, bare cloth, off-square stitches, seams or satin piled three deep), with trims and letters sewn in one piece. It takes about half a minute; `quick` sweeps every 8th installed family and `full` all of them. Each process is stopped past 2 GB. `ZIGZAG_FONT_SIZE=11` sets letters about 8 mm tall. `tools/census/summary.py` compares runs in `target/census/`. To try a change, `tools/census/try.sh [VAR=VALUE …]` runs the popular fonts at 8 and 15 mm as sewn and with the settings given, in one go, and shows each against the last try (results for code that hasn't changed are kept). `tools/census/letter.sh FAMILY CHAR [8|15] [VAR=VALUE …]` plans one letter and says where each trim is and why (`ZIGZAG_TRIMS=1` does that for any `zigzag convert`); `tools/census/trims.py` sorts a census's trims that way, for a census run with `ZIGZAG_TRIMS=1`. `tools/census/sheet.py OUT.png [8|15] FAMILY=CHARS …` draws letters' stitches in a few settings side by side over their outlines, to judge by eye; `tools/census/judged.txt` is a set judged that way and `tools/census/judge.py` checks the census's faults against it (the census counts stitches crowded into one place, the narrow end of a fan, and needle points outside the letter, but judges fans poorly). They build with the `trial` profile: as fast as release, but an edit rebuilds in seconds.

- **App icons:** the embroidered icons live in `packaging/macos/AppIcon.png`
  (light) and `packaging/macos/AppIcon-dark.png` (dark). The Mac build
  regenerates both `.icns` files; `bash packaging/macos/make-icons.sh` does it
  separately. Finder and the unopened app use the light icon; while the studio
  runs, its Dock icon follows the app's theme.
- **Screenshots and videos:** start the studio with `ZIGZAG_CAPTURE=<folder>`
  and ⌃⌥⌘S saves the window as a full-resolution PNG; ⌃⌥⌘R starts and stops
  recording it. `packaging/media/encode.sh <folder>/take-001 demo` turns a
  recording into `demo.mp4` and `demo.gif` (needs ffmpeg).

## Stitch types

| Type | What it does | Works on |
|---|---|---|
| **Fill** (tatami) | Staggered rows, any angle, with underlay (edge walk + rows) and pull compensation | Filled shapes |
| **Satin** | Zigzag column between two rails, with center/contour/zigzag underlay, pull compensation and short stitches on tight curves; plain, S-stitch or zig-zag top stitching; an even zigzag (each step shared between the stitch over and the stitch back; `even=0` for one straight across and one stepping); stitches square across or leaning (`lean=8`); several threads across the column (multicolor satin) | Strokes (any width); Ink/Stitch-style two-rail paths with rungs (open rails or closed ones, a ring; the rails are the pair every rung crosses, or the ones `rails=1+2` names); **filled shapes**: rings use inner/outer outline, bars and crescents split at their tips, letters and other shapes that branch or have a counter are read as strokes by their chordal axis (the middle line of the triangulated outline: a P a stem and a bowl, a T a bar and a stem), cut into columns where the branches part, corners squared, one stroke run on and the other ended against it (the default, Corners: Cut; also what a shape that can't be read as strokes is, a square or a dot); or, with `cut=0` (Corners: Auto), read as strokes by their chordal axis, each stroke a column with its stitches square across it, corners mitred and a stroke cut off at a slant ended along the cut, unless a corner is too sharp to mitre cleanly (the point of a V) or a join can't be read clearly, when it's cut (`mitred`, Corners: Mitred, mitres every corner); or `border` follows the outline |
| **Run** | Running stitch, single or triple (bean) | Strokes and outlines |
| **Contour** | Rows that follow the outline inward, or one spiral out from the center (Ink/Stitch's circular fill) | Filled shapes |
| **Blanket** | E-stitch: a line with prongs into the shape | Edges, appliqué |
| **Appliqué** | Placement line → stop → tack-down → stop → satin cover | Filled shapes |
| **Manual** | Every path point is a needle point | Imported machine files, pen tool |
| **Meander** | One wandering line through the shape, quilting style: light and soft | Filled shapes |
| **Ripple** | Open running-stitch rows following the outline, or one spiral | Filled shapes |
| **Cross-stitch** | A grid of X's, sewn as rows of half-crosses out and back | Filled shapes |
| **Tartan** | Woven stripes in several threads (a mirrored sett you edit in the panel), each thread its own color block | Filled shapes |

Satins wider than 7 mm are **auto-split** (shorter, staggered stitches) and
use **auto spacing** (narrow columns more open, wide ones denser).

Planner features:
- **Remove overlaps:** fill hidden under later objects isn't sewn (keeps 0.5 mm of overlap).
- **Cap order:** center-out, bottom-up, grouped by color, still respecting layering.
- **Routing:** travel stitches stay out of sight: straight across where a straight line stays inside the fill, otherwise round the inside of its outline (Ink/Stitch's underpath), otherwise any way through the fill (round its holes, through its necks), under a satin that's about to be sewn, or under whatever is sewn later on top. An object's last piece is sewn toward the end the next object can be reached from. So satin lettering sewn stroke by stroke needs cuts only between letters when each stroke is followed by one that covers the way to it (a T's stem before its bar; an E's bars before its stem). A fill in separate parts is sewn part by part, each part's underlay and top together. So a fill with cut-outs, or a dither in scattered blocks under another color, is sewn with few or no cuts. Trims only where none of that works (up to 50 mm of travel).
- **Sewing control per object:** a start and an end point (where the thread comes in and leaves, so the next object is close), trim after, stop after (to lay foam or trim appliqué). What's left to cut is the document's Connect bar (Object › Simplify Design…): drag it to sew across gaps up to N mm (between objects, or the parts of one) with running stitches instead of cuts. Those stitches show, so the window counts the cuts saved as you drag and the canvas lights up what would be sewn.
- **Fabric presets:** standard, light woven, thin cotton cap, structured cap, knit, performance knit, towel and high pile, leather and vinyl.
- **Checks:** narrow fills, wide/narrow satins, small lettering, tiny gaps, fully covered objects, hoop fit.
- **Group colors:** reorder to cut thread changes without breaking layering.

## Mac app

On a Mac with [Rust](https://rustup.rs) and the Xcode command line tools
(`xcode-select --install`):

```sh
packaging/macos/make-app.sh --install    # builds ZigZag.app and copies it to /Applications
packaging/macos/make-app.sh --dmg        # also makes dist/ZigZag-<version>.dmg to share
packaging/macos/make-app.sh --universal  # one app for Apple Silicon and Intel Macs
packaging/macos/make-app.sh --release    # the DMG to publish: universal, signed, notarized
```

`--release` signs with your Developer ID and has Apple notarize the app and
the DMG, so it opens on any Mac without warnings. Once, beforehand: add a
*Developer ID Application* certificate (Xcode › Settings › Accounts › Manage
Certificates › +), make an app-specific password at account.apple.com, and
save the notarization credentials in your keychain:

```sh
xcrun notarytool store-credentials zigzag-notary --apple-id YOUR_APPLE_ID --team-id YOUR_TEAM_ID
```

The app bundles the studio, the `zigzag` command-line tool and the MCP
bridge. To use the command line from anywhere:
`ln -s /Applications/ZigZag.app/Contents/MacOS/zigzag /usr/local/bin/zigzag`.
For Claude Desktop, point the MCP config at
`/Applications/ZigZag.app/Contents/MacOS/zigzag-mcp`.

Without `--release` the app is signed ad hoc, not notarized. It opens normally on the Mac that
built it. On another Mac, macOS blocks it the first time: open System
Settings › Privacy & Security and click Open Anyway (on macOS 14 and earlier,
right-click the app and choose Open instead). macOS asks for Bluetooth
permission the first time you send to the Skitch.

## Studio

![ZigZag](https://raw.githubusercontent.com/simpsoka/zigzag/main/examples/studio.png)

```sh
zigzag-studio [design.svg|logo.png ...] [--new-window] [--mcp-port 7878 | --no-mcp | --mcp-stdio]
```

Laid out like Illustrator, styled like a Mac app:
- **Tools** down the left edge: Select (V), Direct Selection (A), Hand (H), Pen (P): click for corners, drag for curves (Option breaks the handles, Shift keeps 45°, Space moves the point being placed); while drawing, Option lends it the Anchor Point tool (drag a segment to bend it, a handle to move it alone, click a smooth point for a corner) and ⌘ lends Direct Selection (drag a point or handle, then keep drawing), and on a selected path Option-drag bends a segment too. Illustrator's Pen group is behind it: Add Anchor Point (+) clicks a point onto an outline without changing its shape, Delete Anchor Point (-) clicks one out (Option swaps the two while held), and Anchor Point (Shift+C) converts points between smooth and corner and drags one handle alone. Satin Column (Shift+P) is in the group too: it draws a satin as a ladder (see Satin columns and their rungs, below). Press and hold the Pen (or right-click it) for the group's flyout, Option-click it to step through the group, or tear the group off into a toolbar of its own with the strip at the flyout's edge; the Shape tools work the same way. Brush (B), with VectorCraft's path clean-up tools in its group: Smooth (drag along a path to take the wobble out: fewer points, smoother curves; Smoothness in the bar above), Path Eraser (drag across a path to cut that part away) and Join (scrub between two open ends to join them, or an open path's two ends to close it). Shapes (M rectangle, L ellipse, \\ line; hold or right-click for polygon and star), Rotate (Shift+R; R alone is the Run stitch), Fill Angle (G), Measure (I), Text (T). Below them, the selection's thread swatch: click it for the thread color picker.
- **Curves, the Illustrator way:** the Pen clicks corners and click-drags curves (Option while dragging breaks the handle for a sharp turn; Shift keeps points and handles at 45°; hold Space to move the point you're placing). Click the last point to make it a corner, or drag from it to start the next curve in a new direction. Click the first point to close a shape; Enter, Esc, ⌘-click or another tool ends a line and keeps it. With a path selected, the Pen continues it from an open end, adds a point on its outline, deletes a point you click, and Option-click turns a point corner ↔ smooth (Option-drag pulls out new handles). While drawing, click another open path's end to join the two into one. The cursor shows what a click will do. Direct Selection drags points and handles of any shape from your SVG (circles and rects become paths); dragging a curve bends it under the pointer (Option-drag bends a straight one; a plain drag moves it); Delete removes points, arrows nudge them. Shift-click another object to select it too (again to let go of it), and a drag on any of them moves them all together.
- **Smart guides while drawing** (View › Smart Guides, ⌘U): Pen points, shape corners and dragged points land on other objects' anchors and centers, where two outlines cross, on an outline, on 45° rays from the last point (level and upright handles too), or in line with any of those, with a magenta label saying which ("anchor", "intersect", "path", "align"…). With Shift, a point keeps its 45° angle and slides into line with the nearest target.
- **Direction lines and connections, told apart and out of the way:** a selected fill's direction line is yellow with an arrowhead, the connection the thread arrives by is green. With Direct Selection both step aside while points of the outline are picked. View › Editable Stitch Direction and View › Editable Connections turn off taking hold of them with the pointer (they're still drawn), for working on the shapes under them. In the Shapes view neither is drawn.
- **Satin columns and their rungs:** the Satin Column tool (Shift+P, in the Pen's group) draws a satin as a ladder: click one edge of the column, then the other, and go on down it pair by pair. Each pair is a rung, the line one stitch lies along, and the stitches between turn from one rung to the next. On Windows and Linux the clicks are Wilcom's and Hatch's (click for a corner point, right-click or Alt-click for a curve point); on a Mac they're Embrilliance's (click for a curve point, Option-click or Control-click for a corner, and a right-click ends the column). Drag a point to move it, double-click it to turn it between corner and curve, Backspace takes back the last one, Enter ends the column. For a satin shape you already have (a letter, a bar, a ring), Object › Break into Columns makes it the two-rail columns it's sewn as, each an object of its own in one group. Either way, Direct Selection (A) then moves a rung's ends or a rail's points. A column's stitches lie along its rungs, or lean from square across with Lean in the Stitch panel (`lean=`); `a=` is for fills.
- **Satin stitch directions:** a selected satin shape shows yellow lines along the way it's sewn. Drag an end to turn the stitches there, or the middle to move the line, with the Fill Angle tool (G) or Direct Selection (A). Click the satin with Fill Angle to place another line or drag across it to draw one; Add Line in the Stitch panel's Direction row puts one in the widest gap, and Reset goes back to automatic. Virtual Divisions, in the bar above the canvas, part a shape where its stitches should turn sharply. For text, By Letter in the Lettering panel makes each letter a shape to turn. See [Satin Path](https://github.com/simpsoka/zigzag/blob/main/docs/satin-path.md).
- **Round corners:** in Direct Selection a small circle sits inside each sharp corner; drag it in to round the corners (the selected points', or all of them), each only as far as its sides allow. Object › Path › Round Corners… does the same with a radius and Round, Inverted or Chamfer, previewed live.
- **Brush** (B), after Illustrator's Paintbrush: paint a line freehand and it comes out smooth, sewn as a satin column at the width you set (or as a running stitch). Smoothness takes out the hand's wobble; sharp turns stay sharp; end where you began to close the line. The cursor is a circle as wide as the satin.
- **Curvature** (Shift+`, in the Pen's group), after VectorCraft's and Illustrator's: click points and the curve runs smoothly through them, with no handles to pull. Option-click (or double-click a point) for a corner; drag a point and the whole curve follows; click the first point to close a shape, or Enter to end a line.
- **Blob Brush** (Shift+B, in the Brush's group): paint a filled shape in the selection's thread. Where the paint overlaps fills in that thread it joins them into one shape. `[` and `]` size the brush.
- **Lasso** (Q, with Direct Selection): draw a loop round points or objects to select them; Shift adds, Option takes away. Part of one object is its points, which Direct Selection then moves.
- **Shape Builder** (Shift+M) and **Knife** (K), in one group: with overlapping shapes selected, drag across their parts to make one shape of them (Option takes parts away; a click makes a part a shape of its own), each shape keeping what's left of itself. The Knife cuts filled shapes along a line drawn right across them (Option: a straight cut), so that each piece can have its own stitch angle.
- **Eyedropper** (E, with Measure): click an object to give the selection its thread and stitch settings; Option-click gives the clicked object the selection's; Shift-click takes the thread alone.
- **Shapes, the Illustrator way:** Rectangle (M), Ellipse (L), Polygon, Star and Line (\\). Drag from a corner; Option draws from the center, Shift makes a square or circle, keeps a polygon or star upright and a line at 45°. While dragging a polygon or star, ↑/↓ add or remove sides or points. Click without dragging to type an exact size. The bar at the top of the canvas switches shapes and sets corner radius, sides, points and the star's inner radius. Closed shapes come in as fills, lines as runs, in the current thread.
- **Path tools:** Object › Pathfinder (Unite, Minus Front, Intersect, Exclude; also buttons in the Transform panel when two or more objects are selected) and Object › Path (Offset Path…, Add Outline, Outline Stroke, Simplify…, Round Corners…, Clean Up…). Simplify… is VectorCraft's slider, from fewest points to closest to the original, previewed live, with Auto-Simplify picking the level for the selection's size. Clean Up… removes stray points, objects too small to sew (under 1 mm by default) and extra points (points on top of each other, points in the middle of straight lines), showing how many of each it found first. Results come back as smooth curves with their real corners (least-squares curve fitting), not as many-sided polygons.
- **Logos from images (Image Trace):** open, drop or place a PNG, JPEG, WebP, GIF, BMP or TIFF and the Trace Image window traces it into flat-color shapes, previewed on your hat's color. Choose how many colors (or Auto), the width, detail and the smallest speck to keep; remove the white background; snap every color to your Brother, Janome or own palette's threads; and sew thin lines as single lines. Flat logos trace exactly (edges placed to a fraction of a pixel, corners restored, circles and straight lines exact); photos are posterized. The command line traces too: `zigzag convert logo.png -o logo.pes`.
- **Reference images:** File › Import Reference Image… puts a picture under the stitches to trace over, in the middle of the hoop and locked. It isn't sewn. Its row in Layers has its opacity (35% to start with: click it) and, with a right-click or a Compact row's ⋮, a menu to set that, hide it or unlock it, whether it's locked or not. Unlocked, it moves and scales like anything else. It's saved in your SVG file, and left out of shares and cloud uploads.
- **Contextual task bar:** under the selection, the next things you'd do: its stitch type, its thread, Edit Points, Round Corners, Simplify, Unite (two or more), Duplicate. Drag the grip at its left end to move it off the art: it keeps that distance as it follows the selection, or stays put with Pin Bar Position in its ••• menu (Reset Bar Position puts it back). View › Contextual Task Bar (or its ••• menu) hides it.
- **Ask an agent:** the Agent panel floats over the canvas's lower left (the sparkle at the bottom of the tool strip opens and closes it, and ⌘K or Window › Ask Agent… opens it with the prompt ready). It runs Claude Code, Codex or Antigravity in the background, connected to this studio's MCP server, so you watch it build the design. It can only use the design tools (no shell, no file edits). The transcript shows what it said and each step; on the canvas, the objects it's working on get a moving outline, a shimmer and a label saying what it's doing (Drawing, Placing, Restyling…), for any agent connected over MCP, not just the panel's. Before it finishes it reviews the design as an embroiderer would (underlay, row spacing, fill directions, outlines with nothing inside, a patch's border, lettering size, cost to sew) and fixes what it can; a problem it can't fix it's told to leave, and say so, rather than go round and round on it; a trade-off that's yours to make comes back as a card of choices you answer with a click. A turn wraps up after 10 minutes (Keep Going gives it 10 more) and is stopped 5 minutes after that, its changes kept. Pin notes on the canvas (the speech-bubble button, or N) to say where you mean; attach images; ask for a few versions and pick one side by side. What you type while it works waits in a queue (send one now from its row, or take it back); Return sends, Shift-Return makes a new line, and `/` lists commands such as `/model`. Each design's chats are kept on this computer (the clock in its header). The panel is named for the agent (switch in its header); + starts a new chat, Stop ends a run, and its ≡ menu's Auto-Hide (on unless you turn it off) puts it away when you click the canvas or pick a tool, the sparkle bringing it back with a dot for a reply. Uses the `claude`, `codex` or `agy` command; if it isn't installed or signed in, the panel's Setup page (also in the agent menu in its header) installs it with its maker's installer and signs in through your browser, with no terminal. Like any panel it can dock or join another as a tab.
- **Thread colors and palettes:** the picker shows the nearest Brother/Janome thread, a palette to click (Brother, Janome or your own), and a small custom color field. Make palettes from scratch, from the design, or from a thread kit you own (the palette's ≡ menu › New Palette from Thread Kit: Brother's 12, 40 and 22 color sets, or 40 + 22 for all 61; then Match All keeps a design to the threads in your box), add the selection's thread with +, right-click to remove; they're remembered between launches.
- **Threads panel:** each of the design's threads once, with how many objects use it. Click a row to select everything in that thread; click a swatch to change that thread everywhere. The panel's ≡ menu has Group Colors, Match All to the chosen palette, and Show Palette puts a palette to click under the list (off by default, since the thread picker has the same palettes).
- **Sequence panel** (a tab beside Layers): the design as it's sewn, as Tajima's Sequence View and Wilcom's Color-Object List show it. A numbered bar for each color block, with its thread and stitches ("stop" where the machine stops and the same thread goes on), and the objects it sews under it. Drag an object, or a bar with everything it sews, to another place in the sewing order; an order you set within one thread stays (otherwise objects of one thread that don't overlap are sewn the shortest way round), and Reset Sequence Order in the panel's ≡ menu hands it back. That menu also has Back 1 Color, Forward 1 Color, Sequence by Selection (sew the selected layers in the order you selected them), Group Colors, and Collapse All for the color blocks alone. Click a bar's swatch to change that block's thread. The color blocks and trims are counted under the list.
- **Simplify Design** (Object › Simplify Design…): make a design quicker to sew. Merge the threads most alike down to a number (each pair becomes the one that sews more, so they stay real threads), take out details too small to sew well, sew across short gaps instead of trimming (Connect, and Blend for gaps where the thread is close in color to what it crosses: the design's own settings, set here, up or down), sew each thread together, and (if you choose) unite layers that touch in one thread into one shape, so nothing is sewn under or between them: only the ones sewn the same way (a satin on a fill stays), or all of them. It previews on the canvas as you drag, with threads, thread changes, trims, stitches and sewing time before and after beside the controls; OK is one undo step.
- **Panels, the Illustrator way:** Layers, Stitch, Transform, Lettering, Threads and Document are on the right, and the Agent floats over the canvas. The design's issues are in the status bar (bottom right): a warning sign with a count, or a check when all's well; click it (or Window › Issues) for the list, each linked to its object. Drag a panel by its header to reorder it, move it to the other dock, or drop it on the canvas to float it (each panel's ≡ menu also has Dock Left / Dock Right / Float). Drop a panel on another panel's header and they share it as tabs; drag a tab out (or use Separate in the ≡ menu) to part them, drag the header to move the group. » at the top of a dock collapses it to a strip of icons for a bigger canvas: click an icon and the panel flies out beside the strip (drag an icon to move that panel). Click a header to collapse a panel; Window › Reset Panels puts everything back. The layout is remembered.
- **Layers list:** what's on top is at the top, as in Illustrator: the last layer sewn is the first row and the background is the last. Drag a row to another place in the stack (a line shows where it will go; the rows selected with it go too, and a group's row takes all its layers), or use the arrows under the list: up is sewn later, down is sewn earlier. The panel's ≡ menu has List in Sewing Order, for the list the other way up (what's sewn first at the top, as the Threads panel and embroidery software list it; dragging and the arrows follow). A document's only group starts open.
- **Rename an object:** double-click its name in the Layers list, as in Illustrator; Enter keeps the name, Escape doesn't. A single click only selects.
- **Tabs, one per document** (as in VectorCraft and Illustrator): Open, drop or New opens a file in a tab of its own over the canvas (the empty document you start with makes way for the first one); a file that's already open just comes forward. Each tab keeps its own undo history, selection, zoom and stitches. Click a tab to switch, ⌃Tab / ⌃⇧Tab (or Window › Next / Previous Document) to step through them, drag one to reorder, middle-click or its × (or File › Close, ⌘W) to close it; + opens a new document and » lists every tab when they don't all fit. A dot in place of the × marks unsaved changes, and closing such a tab asks whether to save it first. Right-click a tab for Close Other Tabs and Copy Path. Quitting with unsaved changes asks too (Save, or Save All for several; Don't Save; Cancel), as VectorCraft does, though not saving loses nothing: every tab comes back next time, each with its unsaved changes, and the files stay as they were until you save.
- **Lock and hide:** every row of the Layers list has an eye and a lock (Illustrator's Layers columns; Option-click for every other object, and Object › Lock ⌘2, Unlock All, Hide ⌘3, Show All). A hidden object isn't shown or sewn; a locked one can't be selected or moved, so a background stays put while you work on what's over it. Drag the Selection tool over empty canvas for a selection box; two-finger scroll, Space-drag or the Hand tool moves the canvas.
- **Share a design** (File › Share…): a page for it at zigzag.diy with its picture, a stitch player and its machine files, ready to download in any format. Choose who can see it (anyone, a link that expires, or only you), its license (CC BY 4.0 unless you change it) and whether others get the design itself to edit or only its picture and machine files. No account is needed; a share made without one can be changed only from the computer that made it.
- **Account** (Settings › Account): sign in to zigzag.diy with your email and a code, no password. Your shares then belong to the account, and your machines, thread palettes, thread chart, the charts you use and last font follow you to your other computers.
- **Updates itself:** ZigZag looks at its latest release on GitHub when it opens, and the toolbar shows an Update button when there's a newer one. On a Mac, Install and Relaunch downloads it, checks it against the release's checksum and Apple's code signature (it has to be signed by the same developer as the copy that's running), swaps it in and reopens with your documents as they were. ZigZag › Check for Updates… looks on demand; Settings › General turns the automatic look off. Windows and Linux are told and taken to the download.
- **Travel stays out of sight:** the thread gets from one part of an object to the next under stitches still to come or under what's sewn on top; a fill's sections are sewn in the order that allows it. Where there's no such way the thread is cut, or (Document panel › Travel › Sew over fill) sewn over the fill already there, which saves cuts and shows. The checks say when the planner's own travel crosses stitches already sewn in sight (not the thread you chose to show with Sew over fill or Connect).
- **Menu bar** (File, Edit, Object, Type, View, Window, Help) with the usual ⌘ shortcuts. Help › Report an Issue… opens a new issue on GitHub in your browser, started with which ZigZag you have and what it's running on. It's the real macOS menu bar on a Mac, drawn in the window elsewhere.
- **Crash logs:** if something inside ZigZag fails badly enough to stop it, a short log of what failed and where is kept in the settings folder (`crashes/`, the newest ten; Help › Show Crash Logs opens it). The next time ZigZag opens it offers to report it: a GitHub issue started with the gist of the log, and the file shown so it can be attached. Nothing is sent unless you post it, and people's names are taken out of the paths in it. Help also has ZigZag on GitHub, and About ZigZag links there too.
- **Cursors drawn for each tool:** the Pen's nib (with what a click will do), crosshairs for the Shape, Rotate, Measure and Fill Angle tools, Direct Selection's hollow arrow, and a curved arrow at rotate corners and while the Rotate tool turns.
- **Right-click menus** on the canvas and the Layers list, styled like the tool flyouts: the stitch types with their icons, then the usual commands with their shortcuts.
- **Stays quick on big designs:** stitches are planned once per change, reusing every object that didn't change (overlap removal too: moving one object redoes only the objects it overlaps); a design that takes more than 12 ms to plan plans in the background (the status bar says "Updating stitches…" and the last plan stays on screen meanwhile; when you drop a moved object its stitches move with it until the new plan lands). Dragging points or objects, and typing, preview without re-planning until you let go. The stitches live on the GPU: each color block's segments are uploaded once and drawn by a shader (thread shading and needle points included), so panning, zooming, dragging and the stitch player cost nothing per stitch on the CPU, whether the design has a thousand stitches or half a million. The Layers list lays out only the rows in view. An object whose stitches hit an internal error is left out with a warning in Issues rather than taking the plan down. For development: `TL_PROFILE=1` prints each frame's sections to stderr, `TL_NO_GPU=1` draws the stitches with the painter instead, `ZIGZAG_RENDERER=wgpu|opengl` overrides the Renderer chosen in Settings › General (wgpu: Metal, DirectX or Vulkan), `ZIGZAG_BENCH=pan|player|upload` times one against the other in the window (see `src/studio/render_bench.rs`), and `cargo test --release --features gui --bin zigzag-studio perf_bench -- --ignored --nocapture --test-threads=1` times typing and dragging on a traced logo (`examples/bench-grid.svg` is a 213,000-stitch design for the studio itself).
- Follows the system's **light or dark** appearance (`ZIGZAG_THEME=light|dark` overrides) and uses the San Francisco system font on a Mac.
- **Interface size:** Settings › General draws everything in the window larger or smaller (90% to 150%): panels, text, buttons and the handles on the canvas. Your design keeps the size it has on screen, the window never gets smaller than the layout needs, and a size the display has no room for steps down to the largest that fits.

- **Pick a stitch type per object:** big buttons, the task bar, right-click, or F/S/R/C/X (Blanket and Manual from the Stitch panel). The preview re-plans live.
- **Layout, the Illustrator way:** drag to move (Shift: 45° steps; Option: drag a copy). Handles resize freely (Shift keeps proportions, Option resizes from the center, drag past the far side to flip); just outside a corner rotates (Shift: 45°). Smart guides snap edges and centers to other objects and the hoop (View › Smart Guides, ⌘U). ⌘D is Transform Again: Option-drag a copy, then ⌘D for more at the same spacing. Hold Space to pan with any tool (a tap plays the stitch-out). The Transform panel has Illustrator's reference point: X/Y show the chosen point and W/H resize around it. Also rotate, flip, center in hoop, fit to hoop (artwork bigger than the hoop is scaled down to fit when you open or place it; Undo restores full size), ⌘C/⌘V, arrows nudge 0.5 mm (Shift 5 mm). Edits are saved as SVG transforms.
- **Groups work like Illustrator:** a click or drag takes the whole group; double-click goes into it (the rest dims and a breadcrumb shows where you are), double-click again to go deeper; Esc or double-click on empty canvas comes back out. ⌘-click picks one object without going in. Layers (Illustrator's "Layer 1", Inkscape layers, Figma frames) aren't groups. Copy, paste and duplicate keep groups.
- **Edit Stitches:** Object › Edit Stitches, or a double-click on an object that isn't a group or text (with Direct Selection, on any object but text: on its fill or its outline, not on a point), goes into its stitches as a double-click goes into a group: the rest of the design dims, a breadcrumb shows where you are, and the object's needle points are there to edit with Direct Selection (drag, arrows, Backspace), Add and Delete Anchor Point and the Lasso. Esc, Done or a double-click off the object comes back out. The points shown are the stitching on top (a fill's rows, the stitches across a satin); the underlay beneath it and the thread carried under the object between its parts are kept as they are, out of sight, unless the bar's Underlay box is ticked, which shows them fainter and lets them be edited too. Going in changes nothing; the first edit keeps the object's stitches as they are, with your change, and from then on it's sewn exactly so. The object is still a fill or a satin with its shape and settings (Wilcom's and Hatch's model, not a one-way conversion to stitches): the edited stitches are saved with it (`data-zigzag-stitches` on its element, hundredths of a millimetre from the object's origin; a `u` or a `t` among the points says the ones after it are underlay or thread carried under the object, an `s` that they're the top stitching again), move, turn and scale with it, and aren't touched when anything else in the design changes. Changing its outline or a stitch setting makes its stitches again and the edits are gone (the status line says so; Undo brings them back), as does Object › Discard Stitch Edits; its thread, order, trims and stops don't. Layers shows a blue Edited mark in place of its stitch type's picture. An appliqué's stitches are edited too: the stitching on top is its satin cover, its placement line and tack-down come with the Underlay box, and the two machine stops between its steps are kept with the edited stitches (a run that begins with `stop` in the attribute is sewn after one). Not for text, tartan or objects sewn in several threads; Manual Stitches objects are edited through their points as before.
- **Rotate** (Shift+R, or Object › Rotate Tool), as in VectorCraft and Illustrator: the selection turns about a reference point, drawn as a small target. It starts at the selection's center; click to put it anywhere (it snaps to the nearest anchor or center, labelled as you hover), then drag from anywhere to turn the selection about it, the stitches following and the angle beside the pointer. Shift turns in 45° steps; hold Option as you let go to leave the original and drop a turned copy. Option-click sets the point and opens the Rotate dialog for an exact angle, laid out as VectorCraft's: the angle, Copy (leave the original and turn a copy), Preview (see the turn on the canvas before OK), then Cancel and OK. A double-click on the canvas opens it too, and so do Return, a double-click on the tool's button and Object › Rotate…, about the point as it is. ⌘D repeats the turn about the same point, copy and all: set the point, Option-drag one copy, then ⌘D round the ring. The point belongs to the selection it was set for and goes back to the center when the selection changes. Text and shapes with live corners stay text and stay live.
- **Type** (T), as in VectorCraft and Illustrator: click where the text should go and type straight onto the canvas (Enter for a new line, Esc or a click elsewhere when done); click text, or between its letters, to edit it with the caret where you clicked (or double-click it with the Selection tool, which picks text anywhere in its box and shows it as a box, not its letters' points; delete every letter and finish, and the text is removed) (←/→, ↑/↓, Home/End and ⌘←/→ move it; Backspace and Delete remove either side; Shift with any of those, a drag, a double-click for a word, a triple-click or ⌘A for the lot selects text, which typing replaces and ⌘C/⌘X/⌘V copy, cut and paste); click an open line to put text along it (it lights up first, and is no longer sewn; hold Option for ordinary text there), or a closed shape's edge once it's selected. Deleting the last text on a path deletes the path too, unless it's been set to sew again, locked or hidden. The Lettering panel is a compact Character panel (hat text isn't long copy): font (with search), bold/italic, letter height, tracking, pair kerning (pick the pair, or Option+←/→ while typing kerns the pair at the caret), horizontal and vertical scale, case (as typed, UPPER, lower, Title), alignment and leading for two-line text, baseline (straight, arc over, arc under, or on a path with offset and flip), and the stitch type. The Type menu has Type on a Path, Change Case, Align and Create Outlines (⇧⌘O). Text is a shape like any other: Direct Selection, Round Corners, Simplify, Pathfinder and Clean Up all work on it (it quietly becomes plain paths at the first point-level edit, one undo step), and it saves as real SVG text until then.
- **Pen** (P): draw filled shapes or lines with corners and curves, or place manual stitches one by one. Snaps to the grid when it's showing, else to smart guides.
- **Shapes** (M, L, \\): rectangles (with rounded corners), ellipses, polygons, stars and lines.
- **Measure**, **mm grid**, **needle points**, **First/Last**, **Group colors**.
- **Open machine files** (PES, PEC, DST, EXP, JEF, VP3, and Coloreel CSE in its thread colors) to view, resize and re-export them, or **Place** them into a design that's already open: a placed file keeps the size it was digitized at and comes in as one group named after the file (the whole name, even words that are also stitch types, like "Red Cross Logo"); **images** open to trace.
- **Settings per type:** fill angle (with the drag-to-set **Fill Angle** tool, `G`), spacing, length, pull, underlay. Satin options: column vs border, stitch (satin, S-stitch, zig-zag), threads across the column, width, underlay passes, short stitches. Contour and ripple: rings or spiral. Cross-stitch: cell size. Tartan: the stripes (color and width each, mirrored), angle, row spacing. Run options: single or triple.
- **Lean** in the Stitch panel, for satins: how far the stitches lean from square across the column (a few degrees keeps them from sinking between a knit's rows; more shows a slant, like a leaf's veins).
- **Zigzag: Even** in the Stitch panel, for satins: each step along the column is shared between the stitch over and the stitch back, so both slant the same and a narrow stem's edges are clean. Off, one stitch goes straight across and the next takes the whole step.
- **Sewing row** in the Stitch panel: Start and End (click the outline; green and red markers you can drag), Trim and Stop after the object. Edit › Copy / Paste Stitch Settings carries one object's type and settings to others (each keeps its thread and start/end); Edit › Select Same Stitch Type; Object › Path › Reverse Direction sews a path from its other end.
- **Test swatches** (Object › Test Swatches…): copies of the selection in a grid, one setting (spacing, length, pull compensation, satin width, fill angle) stepped from a value to another, each lettered with its value, to stitch out and compare on the real fabric.
- **Shapes · Thread · Stitch Lines** in the status bar (also View › Shapes, and Stitch Lines, ⌘Y) is how the design is shown. Shapes is for designing: flat shapes in their thread colors that change at once, with the stitches updated when you pause. Check Thread before you sew.
- **View › Density Map** tints where stitches pile up (yellow from 2.5 per mm², red at 4), and **View › Sewing Order** numbers the objects on the canvas.
- **Machine** in the Document panel: choose the machine a design is for, by brand (the menu lists Brother, BERNINA, Janome, Husqvarna Viking, PFAFF, Singer, Melco, ZSK, commercial machines that read DST, and your own, each with its own menu of models) and its hoops lead the Hoop menu, Export offers the file it reads first, and new documents start set up for it. What the machine asks of the stitches (a shortest stitch, its own locks) shows under the row. The gear beside it, and Machine Settings… in the menu, open Settings. A machine is a name for ordinary settings, saved into the design, so a file opens the same anywhere.
- **Settings** (ZigZag › Settings…, ⌘, ; at the foot of Edit on Windows and Linux): what's set once for this computer. **Machines:** ZigZag's and yours; + makes one from the document's hoop, Duplicate copies one (ZigZag's own can't be changed, but a copy can); each has its name, hoops (and the one new documents start in), the file it reads, a shortest stitch for machines that drop short ones, and its lock stitches (back and forth, a triangle or none, with their length and number). With a shortest stitch, nothing in the plan or the file is shorter: fill rows closer together than that are sewn every second row and then the rows between (the same needle points, longer turns), other short stitches are merged into their neighbours, and locks are never shorter than it. **General:** units, light or dark, whether stitches are drawn on the GPU, and whether ZigZag has its AI features (off, the Agent panel and everything else for agents is hidden, agents stop, and none can connect, with `--mcp-port` or `--mcp-stdio` too). **Agent:** which agent the Agent panel runs, whether chats are kept, and the server other agents connect to (on or off, and its port; from the next launch). **Account:** signing in to zigzag.diy (see Account above).
- **Advanced settings:** the Stitch and Document panels show every setting. Turn off Show advanced settings in Settings › General and they show the few most designs need, leaving the rest to the fabric; a setting that's been changed still shows, marked with a dot, and each panel says how many more there are.
- **Narrowest satin** in Settings › Checks: satins narrower than this (1 mm unless you say) get the too-narrow warning. Set it to what sews cleanly on your fabric.
- **Fabric preset, hoop, Remove overlaps and Cap order** in the Document panel. The hoop menu has the standard sizes from 1×2.5 in (20 × 60 mm) to 9.5×14 in (240 × 360 mm), the Skitch's two and Janome's A and B; Custom takes any width and height, for magnetic and other frames. Preview on your hat's color.
- **Issues list** (status bar): problems link to the object. Satins show their rails on the canvas. Besides sizes and satin widths it checks the stitches themselves, as a shop's pre-flight check does before a file goes on the machine: stitches shorter than the document's shortest (a machine drops them), stitches over 12.1 mm, pieces between cuts too short for a trimmer to catch, and (as notes) needle points piled in one spot and thread piled too thick.
- **Sewing order:** Earlier/Later. **Stitch player** (Space). Undo/redo everything.
- **Save** (Ctrl/⌘ S) writes settings into the SVG; **Export** PES/DST/EXP/JEF/VP3/PEC/PEN or a **worksheet** (HTML: picture, size, time, and every color stop with a picture of what it sews, its thread from the chosen chart, stitches, trims and time); **Export All Formats…** writes all compatible machine files at once (PES, DST, EXP with its INF, JEF, VP3, PEC), named after the design, into a folder or a `.zip` (keep `.zip` on the name in the save panel, or take it off for a folder), with a `README.txt` saying which machines read which file and the thread colors in order, the worksheet and a preview PNG: what a seller of embroidery files puts in every listing. It's written in the background (the status line says when it's done), and it's on the toolbar's Export list too; **Print Worksheet** (⌘ P) opens it in the browser to print or save as a PDF, with speed and change/trim times set on the page and an optional client proof page; **Send to Skitch**.
  - PES and PEC support up to 256 color blocks and VP3 supports up to 255. Stops count as blocks. If a design exceeds 65,535 jump and stitch sections in PES, try PEC.
  - The exported `README.txt` explains any skipped formats. If a skipped format already has a file with the same name in the destination, choose a new folder or a ZIP file to keep the two versions separate.
- **Export Names…** (File menu) makes personalised copies for custom orders, such as an Etsy listing with a name on each: paste the names, one a line, or open a CSV (Etsy's sold-order-items export works: the personalisation is read from its own column or from Variations), choose the text they go in when the design has more than one, the format, a worksheet for each or not, and a folder. Each name is set in that text's font, height and settings, centered across where the text was (on its baseline), and written to its own file named after it with letters, numbers, `-` and `_` only (Brother machines don't list other names: Zoë → `Zoe.pes`). Every name is set and checked as the list is typed, before anything's written: the design wider or taller than the hoop, letters under 5 mm tall, characters the font hasn't got, letters left off the end of a path too short for the name are marked in the list (and written all the same). The widest name is previewed stitched. Setting, checking and writing run on worker threads, a name to a core, and only the rows in view are drawn, so a long list doesn't hold the window up.
- **Measuring and units.** Measure (I) works like VectorCraft's: drag between two points to read the distance, angle, width and height. The ends snap to points, edges and the hoop (or to the grid when it's on), Shift keeps the line to 45°, and the reading stays until the next drag (Escape clears it). View › Units, or the unit menu in the status bar, shows sizes, positions, distances and the grid in millimeters, centimeters, inches, points or pixels (SVG pixels, 1/96 in, as files are read); it's remembered between launches. Any length field also takes a typed unit or a sum (`1/4 in`, `25.4mm`, `10+5`). The grid (⌘') follows the unit, inches in halves down to 1/32, and labels its major lines along the canvas's top and left edges from the hoop's center. Stitch settings (spacing, density, pull compensation) stay in millimeters.
- **Picks up where you left off.** Quit (or crash) and reopen: the same files come back, every tab with any unsaved changes, the zoom and the selection, and the same tab in front. Changes are kept as you work (`session.json` and one recovery file per tab, `recovery.svg`, `recovery-2.svg`…, in ZigZag's settings folder (`~/Library/Application Support/ZigZag` on a Mac, `%APPDATA%\ZigZag` on Windows, `~/.config/zigzag` on Linux), each written whole or not at all), never written into your file until you save. Opening the app with a file (from the command line, or with Open With on Windows and Linux) opens it in a tab on top of the ones that come back, or brings its tab forward if it was open already. With ZigZag running already, the file opens in a tab of the window that's there, which comes to the front, rather than in a second window that would bring the same session back and write over the first one's (`instance.lock` and `instance.json` in the same folder say which window is running and where it takes files). For a second window on purpose (a development build next to the installed app, say), start it with `--new-window` or with `ZIGZAG_NEW_WINDOW=1` set; it keeps its session in the same folder, so the window that writes last decides what comes back. If the app went down while bringing a document back, the next launch keeps it aside as `recovery-crashed.svg` instead of trying again (and an unreadable one as `recovery-unreadable.svg`), and says so in the status bar. A job on the Skitch comes back too: the design last sent is kept (`sent.json`), the Skitch window reopens if it was open and reconnects, and once the machine reports that design its progress shows on it again (the machine keeps the design and where the needle is; Stop ends the job on both).

*(README truncated for display. [Read the full README on GitHub](https://github.com/simpsoka/zigzag)).*
