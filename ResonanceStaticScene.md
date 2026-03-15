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

1. Collect all ResonanceStaticGeometry in the scene.
2. Merge them into a single static mesh.
3. Export to a ResonanceGeometryAsset.
4. Assign the asset to ResonanceStaticScene.static_scene_asset.

---

## Bake vs Runtime

- **Bake**: The bake uses only this asset (excluding dynamic objects). ResonanceProbeVolume bakes use the static scene for reflection/occlusion simulation.
- **Runtime**: The static scene is loaded from this asset. Static ResonanceGeometry nodes skip adding themselves when a valid asset is present.
- **Multiple scenes**: ResonanceRuntime supports additive loading: one static scene per ResonanceStaticScene node. If the server has `clear_static_scenes` and `add_static_scene_from_asset`, multiple scenes are loaded. Otherwise, only the first is loaded via `load_static_scene_from_asset`.

---

## Usage Tips

- Place one ResonanceStaticScene per scene (typically at root or as child of main level node).
- Run **Export Active Scene** before baking probes; the bake uses the exported asset.
- Ensure ResonanceStaticScene is in the scene tree when the game runs (ResonanceRuntime collects it via ResonanceSceneUtils.collect_resonance_static_scenes).
- **Sub-scenes**: When using room/sub-scenes with ResonanceStaticScene, export from the **main scene** where the room is instantiated. That way geometry uses world coordinates. If you export from the sub-scene file, the asset has local coordinates; at runtime the global transform of ResonanceStaticScene is applied automatically when loading.
