# Editor Tools

Nexus Resonance adds editor tools under **Project → Tools → Nexus Resonance** and viewport/inspector controls when a ResonanceProbeVolume is selected.

## Tools Menu (Project → Tools → Nexus Resonance)

### Export

| Menu Item | Shortcut | Description |
|-----------|----------|-------------|
| **Export Active Scene** | Ctrl+Shift+E | Export static ResonanceGeometry (dynamic=false) from active scene to merged asset. Creates/updates ResonanceStaticScene. |
| **Export All Open Scenes** | - | Export static geometry from all currently open scene tabs. |
| **Export All Scenes In Build** | - | Export static geometry from all scenes included in the export build. |
| **Static scene file format** | - | **Project Settings → Nexus → Resonance → Export → Static scene asset format** — merged static assets default to **`.tres`**; optional **`.res`** for smaller files (see [ResonanceStaticScene](ResonanceStaticScene.md)). |
| **Probe data file format** | - | Same **Export** section: **Probe data format** — baked **ResonanceProbeData** as **`.tres`** (default) or **`.res`**. Output basename pattern **`<scene>_<node_path>_batch`** (legacy `*_baked_probes*` still supported for cleanup). |
| **Export Active Scene To OBJ (Debug)** | - | Export active scene to OBJ+MTL for debug or Collada workflow. Writes via a short-lived `_nexus_obj_staging/` folder next to the output, then reimports only the `.obj` (no full scan) to avoid editor reimport conflicts. |
| **Export All Scenes To OBJ (Debug)** | - | Export all scenes in build to OBJ format (same staging + reimport behavior as active-scene OBJ export). |
| **Export Dynamic Objects In Active Scene** | Ctrl+Shift+D | Export all ResonanceDynamicGeometry nodes in the active scene to mesh assets. |
| **Export Dynamic Objects In All Scenes In Build** | - | Export dynamic meshes from all scenes in the export build. |
| **Export All Dynamic Objects In Project** | - | Export dynamic meshes from every scene in the project. |

### Bake

| Menu Item | Shortcut | Description |
|-----------|----------|-------------|
| **Bake All Probe Volumes In Active Scene** | Ctrl+Shift+B | Bake all ResonanceProbeVolume nodes in the current scene. |

### Cleanup

| Menu Item | Shortcut | Description |
|-----------|----------|-------------|
| **Clear Probe Batches** | - | Clear probe batches from ResonanceServer. Use when switching scenes or cleaning up. |
| **Clear Unreferenced Probe Data** | - | Delete orphaned probe batch files (`*_batch.tres` / `.res`, and legacy `*_baked_probes*`) not referenced by any scene. |
| **Unlink Probe Volume References** | - | Clear `pathing_probe_volume` refs from ResonancePlayer nodes. Run before deleting Probe Volumes to avoid engine errors. |

## Probe Volume Toolbar (when selected)

When a **ResonanceProbeVolume** is selected:

- **Bake Probes** - Run the bake pipeline (Probes → Pathing → Static Source/Listener). Skips up-to-date stages.
- **Viz** - Toggle probe sphere visualization in the 3D viewport.
- **Probe Scale** - Adjust probe sphere display size.

Bake progress appears in the toolbar.

## Probe Volume Inspector

The inspector shows:

- **Preview Bake Settings** - Estimate probe count and bake time.
- **Bake Probes** - Start the bake.

## Probe Volume Gizmo

The **ResonanceProbeVolume** has a 3D gizmo:

- Wireframe box showing `region_size`.
- Handles to resize along X, Y, Z axes.
- Icon in the viewport.

## See Also

- [Bake-Workflow](Bake-Workflow)
