# Editor Tools

Nexus Resonance adds editor tools under **Tools → Nexus Resonance** and viewport/inspector controls when a ResonanceProbeVolume is selected.

## Tools Menu (Tools → Nexus Resonance)

| Menu Item | Shortcut | Description |
|-----------|----------|-------------|
| **Export Static Scene** | Ctrl+Shift+E | Export static ResonanceGeometry (dynamic=false) to merged asset. Creates/updates ResonanceStaticScene. |
| **Export Dynamic Meshes** | Ctrl+Shift+D | Export all ResonanceDynamicGeometry nodes to mesh assets. |
| **Bake All Probe Volumes** | Ctrl+Shift+B | Bake all ResonanceProbeVolume nodes in the current scene. |
| **Clear Probe Batches** | — | Clear probe batches from ResonanceServer. Use when switching scenes or cleaning up. |
| **Unlink Probe Volume References** | — | Clear `pathing_probe_volume` refs from ResonancePlayer nodes. Run before deleting Probe Volumes to avoid engine errors. |

## Probe Volume Toolbar (when selected)

When a **ResonanceProbeVolume** is selected:

- **Bake Probes** – Run the bake pipeline (Probes → Pathing → Static Source/Listener). Skips up-to-date stages.
- **Viz** – Toggle probe sphere visualization in the 3D viewport.
- **Probe Scale** – Adjust probe sphere display size.

Bake progress appears in the toolbar.

## Probe Volume Inspector

The inspector shows:

- **Workflow Guide** – Step-by-step bake instructions.
- **Prerequisites** – Validation checklist (GDExtension, static scene, geometry, ResonanceRuntime).
- **Preview Bake Settings** – Estimate probe count and bake time.
- **Bake Probes** – Start the bake.

## Probe Volume Gizmo

The **ResonanceProbeVolume** has a 3D gizmo:

- Wireframe box showing `region_size`.
- Handles to resize along X, Y, Z axes.
- Icon in the viewport.

## See Also

- [Bake-Workflow](Bake-Workflow.md)
