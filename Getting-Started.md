# Getting Started

This guide walks you through setting up a minimal Nexus Resonance scene with physics-based occlusion, reverb, and spatial audio.

---

## Project Setup

1. **Enable the plugin** in **Project → Project Settings → Plugins → Resonance**.
2. Ensure your scene has a **Camera3D** (or similar) for the listener position.

---

## Workflow Checklist

Follow these steps in order:

| Step | Action |
|------|--------|
| 1 | Add **ResonanceRuntime** with **ResonanceRuntimeConfig** |
| 2 | Add **ResonanceStaticScene** (typically at root or main level node) |
| 3 | Add **ResonanceStaticGeometry** as child of each **MeshInstance3D** that affects audio (walls, floor, ceiling) |
| 4 | Assign **ResonanceMaterial** to each geometry (use presets from `addons/nexus_resonance/materials/`) |
| 5 | Add **ResonanceProbeVolume** where reverb should be heard |
| 6 | Run **Project → Tools → Nexus Resonance → Export Active Scene** |
| 7 | Select Probe Volume, then **Bake Probes** in the viewport toolbar |
| 8 | Replace **AudioStreamPlayer3D** with **ResonancePlayer** for spatial sources |

---

## Minimal Scene Structure

| Node | Purpose |
|------|---------|
| **ResonanceRuntime** | Handles listener updates and initialization. Assign a **ResonanceRuntimeConfig** resource for quality settings. |
| **ResonanceStaticScene** | Holds the exported static geometry. Required for bake and runtime. |
| **ResonanceProbeVolume** | Defines where reverb is sampled. Place it where reverb should be heard (e.g. room center). |
| **ResonanceStaticGeometry** | Attach as child of each **MeshInstance3D** that should affect audio (walls, floor, ceiling). Use **ResonanceDynamicGeometry** for doors, moving platforms, or other animated objects. See [ResonanceStaticGeometry-and-ResonanceDynamicGeometry](ResonanceStaticGeometry-and-ResonanceDynamicGeometry.md). |
| **ResonancePlayer** | Replaces **AudioStreamPlayer3D** for sources that need occlusion and reverb. |

---

## Quick Steps

### 1. Add ResonanceRuntime

Add a **ResonanceRuntime** node to your scene (e.g. under the root or a persistent node). Assign a **ResonanceRuntimeConfig** resource for quality settings (HRTF, occlusion, reflections, pathing).

### 2. Add ResonanceStaticScene

Add a **ResonanceStaticScene** node (typically at root or as child of the main level node). This component holds the exported static geometry used for baking and runtime.

### 3. Add ResonanceStaticGeometry

For each **MeshInstance3D** that should affect audio (walls, floor, ceiling, obstacles):

- Add **ResonanceStaticGeometry** as a child of the MeshInstance3D.
- Assign a **ResonanceMaterial** to the geometry. Use presets from `addons/nexus_resonance/materials/` (e.g. concrete, wood, metal, glass).

For doors, elevators, or moving platforms, use **ResonanceDynamicGeometry** instead.

### 4. Add ResonanceProbeVolume

Add a **ResonanceProbeVolume** where reverb should be sampled—typically in the center of the room or area. This volume defines the probe layout for baked reverb.

### 5. Export Static Scene

Before baking, run **Project → Tools → Nexus Resonance → Export Active Scene**. This exports static geometry to a merged asset used by the bake pipeline.

### 6. Bake Probes

1. Select the **ResonanceProbeVolume**.
2. Use **Bake Probes** in the 3D viewport toolbar.
3. Wait for the bake to complete. Baked data is saved to the Probe Volume's Probe Data resource.

### 7. Replace Audio Sources

Replace **AudioStreamPlayer3D** with **ResonancePlayer** for any sound source that should have occlusion and reverb. The ResonancePlayer uses the baked probe data automatically.

---

## What You Need

- **ResonanceStaticGeometry with ResonanceMaterial** - Every MeshInstance3D that affects audio must have a ResonanceStaticGeometry (or ResonanceDynamicGeometry) child with an assigned ResonanceMaterial.
- **ResonanceStaticScene** - Required for the bake pipeline and runtime.
- **Export Active Scene** - Run before baking; the bake uses the exported static asset.
- **Baked probes** - Reverb and pathing require baked data. Run **Bake Probes** (and optionally **Bake Pathing**) before expecting reverb or pathing to work.
- **ResonanceRuntime** - Must be in the scene for listener updates and Steam Audio initialization.

---

## Optional: ResonanceListener

Add **ResonanceListener** as a child of your Camera3D for more precise listener tracking. If absent, ResonanceRuntime falls back to the active viewport camera. ResonanceListener is required for debug reflection ray visualization when using Realtime Rays.

---

## Next Steps

- **Bake Pathing** - For multi-path sound around obstacles, enable pathing in bake_config and run Bake Probes (see [Bake Workflow](Bake-Workflow.md)).
- **Quality settings** - Tune **ResonanceRuntimeConfig** for occlusion quality, reflection type, and pathing.
- **Debug** - Enable debug overlays and ray visualization to verify occlusion and reflections.
