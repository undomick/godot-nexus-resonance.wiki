# ResonanceStaticScene

## Overview

**ResonanceStaticScene** is a scene-level component holding the exported static geometry for bake and runtime. Analog to Unity's SteamAudioStaticMesh. It holds the merged static geometry asset produced by **Project → Tools → Nexus Resonance → Export Active Scene**.

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `static_scene_asset` | ResonanceGeometryAsset | The exported merged static mesh. Assigned automatically by Export Active Scene. |
| `scene_name_when_exported` | String | Scene name at export time (for reference). |

---

## Export Active Scene

Use **Project → Tools → Nexus Resonance → Export Active Scene** to:

1. Collect all ResonanceStaticGeometry in the scene (see **Nested boundaries** below).
2. Merge them into a single static mesh.
3. Export to a ResonanceGeometryAsset.
4. Assign the asset to ResonanceStaticScene.static_scene_asset.

### File format (`.tres` vs `.res`)

Under **Project → Project Settings → Nexus → Resonance → Export**, **Static scene asset format** chooses how merged static assets are written:

- **Text (.tres)** (default) — human-readable resource text; larger files when `mesh_data` is big.
- **Binary (.res)** — smaller on disk; same runtime and bake behavior.

Changing the format updates the default export path (`<scene>_static.tres` vs `<scene>_static.res`). After switching, run **Export Active Scene** again so `ResonanceStaticScene.static_scene_asset` points at the new file; remove the old asset if you no longer need it.

### Nested boundaries (instanced houses / sub-scenes)

When exporting from a **main** scene, any **child** node that is a **ResonanceStaticScene with a valid `static_scene_asset`** is treated as a **self-contained pack**: geometry under that subtree is **not** merged into the parent export. That avoids duplicating the same walls in both the house asset and the level-wide merge.

- Export the **sub-scene** (e.g. house) first so its `ResonanceStaticScene` gets an asset, then export the **main** level (terrain, streets, etc.); instanced houses keep their own baked static mesh at runtime via `add_static_scene_from_asset` with world transform.
- If a `ResonanceStaticScene` node exists **without** an asset but still has `ResonanceStaticGeometry` descendants, that geometry **is** still merged into the parent export until you export the sub-scene; the editor logs a **warning** in that case.
- The **export root** (the scene you export from) is never pruned: a `ResonanceStaticScene` on the edited root still sees all children when collecting geometry.

This is an explicit Nexus rule for prefab-style workflows. **Steam Audio Unity** splits static vs. dynamic mainly by **tagging** (Steam Audio Geometry) and **Dynamic Object** ancestors in the hierarchy; it does not document the same “Static Mesh component as subtree boundary” for merge export.

---

## Bake vs Runtime

- **Bake**: The bake uses only this asset (excluding dynamic objects). ResonanceProbeVolume bakes use the static scene for reflection/occlusion simulation. When several `ResonanceStaticScene` nodes exist in the edited scene, bake **staleness** (`static_scene_params_hash` / “Outdated” in the inspector) considers **all** of them (combined hash over each valid asset plus its global transform, in the same depth-first order as `ResonanceSceneUtils.collect_resonance_static_scenes`). The editor still picks one reference scene for `set_bake_static_scene_asset` (first scene relevant to the volume); export every static pack you rely on for simulation.
- **Runtime**: The static scene is loaded from this asset. Static ResonanceGeometry nodes skip adding themselves when a valid asset is present.
- **Multiple scenes**: ResonanceRuntime supports additive loading: one static scene per ResonanceStaticScene node. If the server has `clear_static_scenes` and `add_static_scene_from_asset`, multiple scenes are loaded. Otherwise, only the first is loaded via `load_static_scene_from_asset`.
- **Reinit**: After `reinit_audio_engine` (e.g. when changing frame size or reflection type at runtime), ResonanceRuntime reloads **the same set** of static scenes as on startup— not only the first `ResonanceStaticScene`.

---

## Usage Tips

- Place one or more ResonanceStaticScene nodes as needed (e.g. root level plus instanced sub-scenes); each valid node contributes one additive static mesh at runtime.
- Run **Export Active Scene** before baking probes; the bake uses the exported asset.
- Ensure ResonanceStaticScene is in the scene tree when the game runs (ResonanceRuntime collects it via ResonanceSceneUtils.collect_resonance_static_scenes).
- **Sub-scenes**: Export **instanced** content from the **main** scene for world-space merges of level-only geometry; export each **sub-scene file** first to fill `static_scene_asset` on nested `ResonanceStaticScene` nodes so parent exports skip those subtrees. At runtime, `ResonanceStaticScene` global transform is applied when loading each asset.
- **Probe volumes** in duplicated instances: baked probe `.tres` paths include the volume’s path from the edited scene root (not only the node name), so identically named volumes under different instances do not overwrite the same file.
