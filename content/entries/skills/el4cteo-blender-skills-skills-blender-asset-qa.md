---
slug: el4cteo-blender-skills-skills-blender-asset-qa
name: blender-asset-qa
tagline: Inspect a Blender mesh for z-fighting, floating parts, flipped normals,
  holes, UV defects, skin weights and missing textures. Use to review geometry o
summary: Read ok, pass, errors, warnings, skipped and the per-object counts. ok
  reports execution. A successful review requires no errors and no automatic
  skips. With --require-pass a completed but rejected review exits 3. If...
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
first_seen: 2026-12-07
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: EL4CTEO/blender-skills
  subpath: skills/blender-asset-qa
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
  path: skills/blender-asset-qa/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:01.523Z
  truncated: false
type: agent_skill
skill:
  skill_name: blender-asset-qa
  description: Inspect a Blender mesh for z-fighting, floating parts, flipped
    normals, holes, UV defects, skin weights and missing textures. Use to review
    geometry or produce multi-angle visual checks before delivery.
  folder_path: skills/blender-asset-qa
  extra_files:
    - agents/openai.yaml
    - scripts/_bpyx.py
    - scripts/qa_check.py
    - scripts/review_shots.py
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: el4cteo-blender-skills
---

# Mesh and asset review
Inspect one coherent asset at a time. Include parts whose contacts matter. Exclude unused high-poly sources, cages, cutters and alternate LODs. A book and its cover can be checked together. A row of unrelated props will produce meaningless separation reports.

## Get measurements and images

```bash
python skills/blender-core/scripts/run_in_blender.py --blend asset.blend --tool qa_check --require-pass -- --objects Body Handle --profile game
python skills/blender-core/scripts/run_in_blender.py --blend asset.blend --tool review_shots -- --objects Body Handle --mode material --res 512 --out //review/material.png
python skills/blender-core/scripts/run_in_blender.py --blend asset.blend --tool review_shots -- --objects Body Handle --mode wire --views front right three_quarter --out //review/wire.png
```

Read `ok`, `pass`, `errors`, `warnings`, `skipped` and the per-object counts. `ok` reports execution. A successful review requires no errors and no automatic skips. With `--require-pass` a completed but rejected review exits 3. If asked only to audit, return findings without editing the asset.

| Profile | Intended interpretation |
|---|---|
| `game` | Evaluated topology and geometric contact, source UVs, weights, scale and materials. Open boundaries can be intentional. |
| `render` | Visual problems and missing materials. Tolerates some topology that an engine or printer cannot use. |
| `print` | Closed, consistent shells with no open boundaries, wire edges or degenerate faces. Separately check wall thickness, clearances and slicer output. |
| `roblox` | Per-mesh budget, closed topology, one in-range UV set, no n-gons and influence limits. Check avatar or accessory rules separately. |

Inspect the returned `sheet` and individual `views`. Use `random` for part boundaries, `wire` for topology, `solid` for silhouette and `material` for image placement. Workbench material previews do not evaluate the full shader. Compare the final lighting in a real render when appearance matters. Use a live viewport if available.

## Prioritize defects

| Finding | What to check before editing |
|---|---|
| `zfighting` | Locate same-facing overlapping planes. Remove duplicates, change the panel construction or give a decal deliberate clearance. |
| `back_to_back` | Opposite faces can be a valid contact. Delete only hidden surfaces whose removal will not open a required closed shell. |
| `floating` or `enclosed` | Check intended attachment, origin, parent and gap. Inspect the reported center and part from several angles. Separate eyes, buttons or internal parts can be valid. |
| `inside_out_islands` or `inconsistent_normals_edges` | Inspect winding, face orientation and internal walls. Correct the affected region and recheck tangents. |
| Boundary, non-manifold or wire edges | Distinguish an intentional open sheet from a hole or duplicate interior face. Inspect caps before filling. |
| Duplicate vertices, loose geometry or zero area | Find the smallest intentional gap before choosing a merge distance. Preserve authored seams, split normals and morphs. |
| Unapplied or negative scale | Check parent and armature transforms before baking. Mirrored transforms can change winding downstream. |
| Zero-area, missing or overlapping UVs | Check the active layer and whether the set is unique, tiled, mirrored or a lightmap. See `blender-retopology-uv`. |
| Empty material slot or missing image | Check face assignments, packed images and library-relative paths. Verify scalar maps and normal data are Non-Color. |
| Unweighted vertices or excessive influences | Inspect deform groups and the Armature modifier with `rig_check`. Confirm weights in extreme poses. |

## State coverage precisely

Geometry checks use evaluated meshes unless `--no-modifiers` is set. UV, material and vertex-group diagnostics use source data. The UV overlap estimate uses a coarse per-mesh raster. It cannot certify a shared atlas. Proximity tests sample triangles and islands, so inspect near-tangent details manually.

`--eps` controls near-coplanar distance and `--tol` controls attachment tolerance in scene units. Match the physical scale of the asset. Above `--max-tris` (300,000 by default) overlap and detachment checks are skipped. Inspect individual parts and neighboring interfaces, or deliberately raise the threshold with sufficient memory. Avoid claiming full coverage from a partial check.

Report concrete defects by object, measured size or triangle count, supported exceptions and residual uncertainty. If repair was requested, rerun on the **saved** result. For exported files use `blender-interchange-qa` as well.
