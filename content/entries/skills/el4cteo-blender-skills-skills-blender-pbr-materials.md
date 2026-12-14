---
slug: el4cteo-blender-skills-skills-blender-pbr-materials
name: blender-pbr-materials
tagline: Wire a PBR material from texture maps or a measured preset in Blender.
  Use for Principled BSDF, metal and roughness values, ORM packing, color
  spaces,
summary: Use one directory per texture set or list exact files. Filenames
  determine roles. Different resolutions or variants in one folder can cause the
  first match to win. Inspect returned maps, material and assigned. The too...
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
  subpath: skills/blender-pbr-materials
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
  path: skills/blender-pbr-materials/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:01.525Z
  truncated: false
type: agent_skill
skill:
  skill_name: blender-pbr-materials
  description: Wire a PBR material from texture maps or a measured preset in
    Blender. Use for Principled BSDF, metal and roughness values, ORM packing,
    color spaces, normal conventions, transparency and displacement.
  folder_path: skills/blender-pbr-materials
  extra_files:
    - agents/openai.yaml
    - references/pbr-values.md
    - scripts/_bpyx.py
    - scripts/build_pbr_material.py
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: el4cteo-blender-skills
---

# Physically based materials
Identify what each texture encodes before wiring the shader. Check the target engine, UV layer, normal convention, transparency and whether the surface represents a coating or exposed substrate. Use [material values](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-pbr-materials/references/pbr-values.md) for starting reflectance and roughness estimates.

## Build from maps or a preset

```bash
python skills/blender-core/scripts/run_in_blender.py --blend crate.blend --tool build_pbr_material -- --name M_Crate --textures //textures/crate --objects SM_Crate --save material.blend
python skills/blender-core/scripts/run_in_blender.py --blend product.blend --tool build_pbr_material -- --name M_Paint --preset paint --color 0.13 0.32 0.52 --objects Housing --save painted.blend
```

Use one directory per texture set or list exact files. Filenames determine roles. Different resolutions or variants in one folder can cause the first match to win. Inspect returned `maps`, `material` and `assigned`. The tool builds a separate graph, assigns the first material slot on named targets and preserves same-named artist materials. Without `--objects` it retains a standalone material. Confirm the faces use that slot. For an existing authored graph, edit the intended sockets instead of rebuilding it.

## Interpret channels

| Source | Interpretation | Connection |
|---|---|---|
| Encoded base color or emissive color | sRGB for ordinary PNG/JPEG. Respect a linear EXR or custom OCIO source. | Base Color or Emission Color and appropriate strength |
| Metallic, roughness, AO, opacity or height | Non-Color | Separate scalar channels. Invert smoothness when converting to roughness. |
| ORM / ARM | Non-Color | Red AO, green roughness, blue metallic. The glTF Material Output group carries occlusion. |
| Tangent normal | Non-Color | Normal Map node into Normal. Blender uses +Y. `--dx-normal` flips green for −Y sources. |

Color space is an image datablock property. If a file is used both as color and data, use independent image IDs. In 5.3 `image.colorspace_settings.interop_id` identifies a role across OCIO configurations. Confirm the rendered result for any custom configuration.

The baker uses `T_Name_BC` for albedo and `T_Name_A` for opacity. A supplied ORM takes precedence over separate AO, roughness and metallic files. Check the packed channels individually. Principled has no direct AO input. Avoid multiplying AO into an albedo that will receive physical lighting.

## Tune the light response

- Treat clean painted surfaces as dielectric and exposed metal as metallic. Use intermediates for mixtures and filtered boundaries. Inspect base color without baked lighting. `--color` accepts sRGB values from 0 to 1. Direct BSDF socket values are scene-linear.
- Set a credible roughness from the highlight size under a known area light. Add variation only where abrasion, polishing or contamination explains it. Keep Specular IOR Level near its physical default unless matching data.
- Glass and liquids use Transmission Weight and IOR. Use a closed mesh for volume. Coat Weight and Coat Roughness control a distinct top layer. Sheen is useful on fibers. Subsurface Scale depends on object scale. Blender 5.3 adds dispersion controls for transmission.
- Height through Displacement uses a source-specific midlevel and scale. `--displacement both` needs adequate tessellation in Cycles. Check that the silhouette changes as intended. A bump-only result changes shading.
- `--alpha clip` selects Dithered and `--alpha blend` selects Blended for the viewport. Inspect the exported alpha mode and cutoff in the actual target. Dithering alone does not establish a particular engine cutoff.

## Verify the target

Inspect under neutral light and a grazing highlight. Rotate the light across an embossed detail to catch an inverted normal channel. Match the bake's triangulation and tangent basis. Test transparency over light and dark backgrounds.

For glTF use the expected metallic-roughness channels. Unity pipelines often expect smoothness in alpha. Roblox SurfaceAppearance uses separate maps. Check `blender-export-pipelines` for the selected importer. Procedural math and a shader-side green flip may require baking to portable image data. Reopen the result and check textures on the mesh, including seams and mip levels.
