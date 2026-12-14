---
slug: el4cteo-blender-skills-skills-blender-compositing
name: blender-compositing
tagline: Finish a Blender render in the compositor. Inspect scene effects,
  composite a still background plate with alpha, adjust scene-linear exposure
  and satu
summary: Read enabled and the ordered effects. Check the preview and render
  flags, active Group Output link and File Output paths. A File Output node can
  write files during a test render. Inspect nested groups and redirect the...
categories:
  - media-creative
tags:
  - 3d
  - agent-skills
  - ai-agents
  - blender
status: active
quality_percentile: 75
selection_reason: quality_percentile
first_seen: 2026-12-14
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: EL4CTEO/blender-skills
  subpath: skills/blender-compositing
  official_vendor: false
  license: MIT
signals:
  stars: 5937
  last_commit: 2026-12-11T23:59:56Z
  stars_delta_7d: 819
  stars_growth_pct: 16
  trending_score: 950.06
  velocity_source: snapshot_delta
  sparkline_4w:
    - 5118
    - 5937
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: EL4CTEO/blender-skills
  path: skills/blender-compositing/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:01.523Z
  truncated: false
type: agent_skill
skill:
  skill_name: blender-compositing
  description: Finish a Blender render in the compositor. Inspect scene effects,
    composite a still background plate with alpha, adjust scene-linear exposure
    and saturation, add bloom, and debug differences between Viewer and final
    renders.
  folder_path: skills/blender-compositing
  extra_files:
    - agents/openai.yaml
    - scripts/_bpyx.py
    - scripts/composite.py
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: el4cteo-blender-skills
---

# Compositing and finishing
Start with the intended deliverable. A graded still, a transparent layer and a multilayer EXR for another compositor need different outputs. Preserve a scene-linear master when the grade will be revised. Use `blender-rendering` for sampling, view transforms and encoding.

## Inspect first

```bash
python skills/blender-core/scripts/run_in_blender.py --blend shot.blend --tool composite
```

Read `enabled` and the ordered `effects`. Check the preview and render flags, active Group Output link and File Output paths. A File Output node can write files during a test render. Inspect nested groups and redirect their paths in a working copy when necessary. The report lists top-level nodes only.

- **5.3** passes the previous effect's image into Group Input. The first effect receives the Combined pass. Adding Render Layers midway through a stack can discard earlier changes. Setting `scene.compositing_node_group` replaces the active effect's group.
- **5.2 LTS** has one scene tree. The tool creates a Render Layers source when the tree is empty. If an artist already owns the graph, duplicate it and insert nodes in its existing image path.
- In both versions the primary image flows to Group Output. Viewer is a preview. For a discrepancy, compare the same frame and view layer, check effect visibility, then render the saved file in a fresh process.

## Build a reversible effect

```bash
python skills/blender-core/scripts/run_in_blender.py --blend shot.blend --tool composite -- --apply --name Finish --exposure 0.25 --saturation 0.95 --bloom 0.08 --threshold 2 --save graded.blend
python skills/blender-core/scripts/run_in_blender.py --blend graded.blend --tool render_batch -- --engine CYCLES --preset preview --format PNG --frames 12 --out //review/grade_####
```

`--apply` builds a complete effect. Repeating the same name replaces that tool-owned grade in place, so include all desired controls. Use a distinct name to preserve hand edits. `--remove --name Finish --save clean.blend` detaches only the managed effect. Other effects, their order, render flags and the scene's global compositing switch stay under the artist's control.

| Intent | Procedure and checks |
|---|---|
| Put a render over a still plate | Add `--plate //plates/room.exr --fit Crop`. `Fit` preserves the whole background with possible bars. Render with `--transparent` so the foreground exposes the plate. Check the image color space, input alpha mode and silhouette against light and dark backgrounds. |
| Control glare | Start without bloom. Locate bright emitters in scene-linear values. Set the threshold above ordinary diffuse highlights and raise strength until only intended sources glow. Compare at delivery resolution. |
| Match exposure | `--exposure 1` doubles linear RGB. Saturation follows exposure, then bloom. The plate sits behind the foreground before this grade. For foreground-only correction, grade in a separate upstream effect. |

## Verify the handoff

Inspect a before/after pair at matched exposure and display transform. Check corners, dark edges, clipped highlights and alpha. For animation, compare a dim frame, a peak highlight and the frames on either side of a cut. Restore or bypass the named effect to isolate artifacts.

For EXR handoff, enable only the requested passes on the correct view layer. Inspect the written channel list and sample values. Keep depth, normals and masks as data. A display transform baked into a plate and then applied again to the final image changes the match. A beauty PNG alone cannot verify the other passes.
