---
slug: el4cteo-blender-skills-skills-blender-export-pipelines
name: blender-export-pipelines
tagline: Export Blender assets to Unity, Unreal Engine, Roblox, Godot or the web
  using FBX, glTF/GLB and USD presets. Use for axes, scale, skeletal meshes, ani
summary: "- Choose --objects or --collection. Named objects can include mesh,
  armature and empty descendants. A mesh's armature parent may be added. Check
  independent skins that are bound only by modifiers. Collections include..."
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
  subpath: skills/blender-export-pipelines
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
  path: skills/blender-export-pipelines/SKILL.md
  branch: main
  fetched_at: 2026-12-14T17:05:01.524Z
  truncated: false
type: agent_skill
skill:
  skill_name: blender-export-pipelines
  description: Export Blender assets to Unity, Unreal Engine, Roblox, Godot or the
    web using FBX, glTF/GLB and USD presets. Use for axes, scale, skeletal
    meshes, animation clips, R15 attachments and layered clothing cages.
  folder_path: skills/blender-export-pipelines
  extra_files:
    - agents/openai.yaml
    - references/godot-web.md
    - references/roblox.md
    - references/unity.md
    - references/unreal.md
    - scripts/_bpyx.py
    - scripts/export_asset.py
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: el4cteo-blender-skills
---

# Export pipelines
Identify the receiving application, importer, format, intended unit, pivot, clip policy and exact object scope. Inspect a representative import before converting a library. Use `blender-pipeline-automation` for folders of separate inputs.

## Select the destination

| Target | Preset | Details |
|---|---|---|
| Roblox | `roblox` for FBX, `roblox_gltf` for GLB | [MeshParts, avatars, accessories and cages](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-export-pipelines/references/roblox.md) |
| Unity | `unity` for static or `unity_skeletal` for skinned FBX | [Axis conversion, humanoid rigs and mask maps](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-export-pipelines/references/unity.md) |
| Unreal | `unreal` or `unreal_skeletal` for FBX | [Collision, sockets, skeleton and normals](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-export-pipelines/references/unreal.md) |
| Godot and web | `godot`, `web` or `gltf` for GLB | [Import hints, extensions and compression](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-export-pipelines/references/godot-web.md) |
| Scene interchange | `usd` with .usd, .usda, .usdc or .usdz | Check the receiving application's shader, curve and animation support. |

## Scope the export

```bash
python skills/blender-core/scripts/run_in_blender.py --blend delivery.blend --tool export_asset -- --preset godot --objects SM_Crate --out //export/Crate.glb
python skills/blender-core/scripts/run_in_blender.py --blend delivery.blend --tool export_asset -- --preset unity --objects Desk Chair --batch --out //export/
python skills/blender-core/scripts/run_in_blender.py --blend baked.blend --tool export_asset -- --preset unreal_skeletal --objects GameRig --out //export/Hero.fbx
```

- Choose `--objects` or `--collection`. Named objects can include mesh, armature and empty descendants. A mesh's armature parent may be added. Check independent skins that are bound only by modifiers. Collections include nested contents. Inspect the resolved set for construction helpers.
- Named hidden LODs are temporarily revealed. Excluded collections and objects outside the active view layer may be omitted. Read `warnings` and each `files[].objects` entry. Selection is the requested exporter input, not a parsed inventory.
- `--batch` exports a file per root, temporarily moving each root to the origin. Compare world pivots after import. A scene arranged in world space may need one combined export instead.
- Keep export geometry separate from the editable source. Confirm triangle diagonals match the normal bake, materials use supported image chains, and transforms are consistent with the unit settings. Test a known-length edge after import. Avoid applying transforms to animated hierarchies.

## Preserve animation and material data

Inspect `rig_check` before exporting a character. Bake constrained motion, inspect the target slot and choose explicit clip ranges. The FBX presets default to active animation with all-actions and NLA strip export off. An armature with several clips needs an explicit take policy. `--no-anim` is appropriate for a static delivery. Avoid `bake_space_transform` on rigs.

The glTF presets use ACTIONS. Other rigs in the file can cause the exporter to restrict selection to active and NLA-backed actions. Inspect `summary.animation_names` and `skins`. Morph targets and topology-changing modifiers need a round trip, particularly on a skinned head.

The web preset requests mesh compression and WebP. Confirm that your loader has the decoders. Use plain `gltf` first when diagnosing a missing mesh. For Blender 5.3 the optional compressed-image controls are `export_image_add_compressed_images`, `export_compressed_images_type` and `export_compressed_images_fallback`. Check the installed operator before adding `--set key=value` overrides.

## Verify the artifact

```bash
python skills/blender-core/scripts/run_in_blender.py --blend delivery.blend --tool check_export --require-pass -- --file //export/Crate.glb --source-objects SM_Crate --require materials uv
```

Read the exact file path, byte count and GLB summary, then compare the independently imported asset. Inspect missing files, extents, orientation, materials, UVs and required clips. A Blender re-import shows what that importer could reconstruct. Verify engine-specific results such as collisions, root motion and texture channels in the destination when it is available.
