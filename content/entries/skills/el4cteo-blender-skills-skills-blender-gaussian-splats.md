---
slug: el4cteo-blender-skills-skills-blender-gaussian-splats
name: blender-gaussian-splats
tagline: "Inspect and import 3D Gaussian splat scans from PLY or SPZ in Blender.
  Check point budgets, opacity, rotation and spherical harmonics, then preview a
  "
summary: --header-only works on 5.2 LTS and 5.3. It reads a conventional
  Gaussian PLY vertex declaration or the common SPZ header. pass here means
  plausible fields, a positive point count and compliance with the optional
  input...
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
  subpath: skills/blender-gaussian-splats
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
  path: skills/blender-gaussian-splats/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:01.524Z
  truncated: false
type: agent_skill
skill:
  skill_name: blender-gaussian-splats
  description: Inspect and import 3D Gaussian splat scans from PLY or SPZ in
    Blender. Check point budgets, opacity, rotation and spherical harmonics,
    then preview a local crop or create a filtered copy. Native editing needs
    Blender 5.3.
  folder_path: skills/blender-gaussian-splats
  extra_files:
    - agents/openai.yaml
    - scripts/_bpyx.py
    - scripts/splat.py
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: el4cteo-blender-skills
---

# Gaussian splat scans
Use this for trained 3D Gaussian splats. A conventional mesh PLY, a LiDAR point cloud and a terrain splat map need different workflows. A splat has direction-dependent radiance, anisotropic scale and opacity. Standard mesh QA cannot establish its quality.

## Identify the capture cheaply

```bash
python skills/blender-core/scripts/run_in_blender.py --tool splat --require-pass -- --file scan.ply --header-only --max-points 3000000
```

`--header-only` works on 5.2 LTS and 5.3. It reads a conventional Gaussian PLY vertex declaration or the common SPZ header. `pass` here means plausible fields, a positive point count and compliance with the optional input budget. It does not decode payloads. Treat the budget as a project choice. Header counts alone cannot predict peak memory. A 3-million-point capture with 15 float3 spherical harmonic attributes needs about 540 MB for those coefficients alone.

- A PLY missing `f_dc_*`, `opacity`, `scale_*` or `rot_*` may be a mesh, a plain cloud or a packed variant. Identify the source encoder before converting.
- Native import needs Blender 5.3+. Use a supported SPZ encoding or standard Gaussian PLY if the importer rejects the file. Do not relabel an ordinary cloud as splats.
- Start in a separate background process for a large capture. Use `--file` once. Subsequent edits should reopen the saved scene and use the exact `object` name returned by the importer.

## Import, measure, then trim

```bash
python skills/blender-core/scripts/run_in_blender.py --empty --tool splat -- --file scan.spz --max-points 3000000 --save scan.blend
python skills/blender-core/scripts/run_in_blender.py --blend scan.blend --tool splat -- --object scan --min-opacity 0.02 --bounds -2 -2 0 2 2 3
python skills/blender-core/scripts/run_in_blender.py --blend scan.blend --tool splat -- --object scan --min-opacity 0.02 --bounds -2 -2 0 2 2 3 --copy Trimmed --save variants.blend
```

1. Inspect `center_bounds` in **local coordinates** before choosing a crop. These are point centers. A rotated, elongated Gaussian extends outside its center. Confirm axes and real scale against a known feature.
2. With no `--copy`, filters only predict `kept`. `--min-opacity` uses decoded opacity, `--max-scale` limits the largest local scale component and `--bounds` takes min XYZ followed by max XYZ. Compare one filter at a time. Faint splats can carry edges, hair or reflections.
3. `--copy` creates an independent, initially hidden snapshot at the source transform. It filters original data before modifiers. For an A/B render hide the original and reveal the copy in the viewport **and** render. Overlapping copies double opacity. Never remove the source just to compare.
4. On actual cloud data `pass` describes the **source**. Invalid points include non-finite attributes, non-positive scale, zero-length quaternions and out-of-range opacity. Filters exclude them. Recheck the copy separately. The tool refuses to silently discard unsupported attributes.

## Check the result in motion

Render matching front, oblique and side views, then a short moving-camera preview. Inspect silhouettes, thin structures, floaters and view-dependent changes. A single frontal view can hide missing coverage. Preserve `radiance:base` (RGB coefficients plus opacity), `radiance:sh_*`, `rotation` and `scale`. Blender's [point cloud manual](https://docs.blender.org/manual/en/5.3/modeling/point_cloud/properties.html) describes the linear rendering differences for bright translucent regions.

Keep a native `.blend` and the original capture. Verify point count and attributes after reopening. Ordinary mesh export or point positions alone will lose the trained appearance.
