# Getting Started

This guide walks you through setting up a minimal Nexus Resonance scene with physics-based occlusion, reverb, and spatial audio.

---

## Project Setup

1. **Enable the plugin** in **Project → Project Settings → Plugins → Resonance**.
2. Ensure your scene has a **Camera3D** (or similar) for the listener position.

---

## Minimal Scene Structure

A basic setup requires these four node types:

| Node | Purpose |
|------|---------|
| **ResonanceRuntime** | Handles listener updates and initialization. Assign a **ResonanceRuntimeConfig** resource for quality settings. |
| **ResonanceProbeVolume** | Defines where reverb is sampled. Place it where reverb should be heard (e.g. room center). |
| **ResonanceGeometry** | Attach as child of each **MeshInstance3D** that should affect audio (walls, floor, ceiling). |
| **ResonancePlayer** | Replaces **AudioStreamPlayer3D** for sources that need occlusion and reverb. |

---

## Quick Steps

### 1. Add ResonanceRuntime

Add a **ResonanceRuntime** node to your scene (e.g. under the root or a persistent node). Assign a **ResonanceRuntimeConfig** resource for quality settings (HRTF, occlusion, reflections, pathing).

### 2. Add ResonanceProbeVolume

Add a **ResonanceProbeVolume** where reverb should be sampled-typically in the center of the room or area. This volume defines the probe layout for baked reverb.

### 3. Add ResonanceGeometry

For each **MeshInstance3D** that should affect audio (walls, floor, ceiling, obstacles):

- Add **ResonanceGeometry** as a child of the MeshInstance3D.
- Assign a **ResonanceMaterial** to the geometry. Use presets from `addons/nexus_resonance/materials/` (e.g. concrete, wood, metal, glass).

### 4. Bake Probes

1. Select the **ResonanceProbeVolume**.
2. Use **"Bake Probes"** in the 3D viewport toolbar.
3. Wait for the bake to complete. Baked data is saved to the Probe Volume's Probe Data resource.

### 5. Replace Audio Sources

Replace **AudioStreamPlayer3D** with **ResonancePlayer** for any sound source that should have occlusion and reverb. The ResonancePlayer uses the baked probe data automatically.

---

## What You Need

- **Geometry with ResonanceMaterial** – Every MeshInstance3D that affects audio must have a ResonanceGeometry child with an assigned ResonanceMaterial.
- **Baked probes** – Reverb and pathing require baked data. Run **Bake Probes** (and optionally **Bake Pathing**) before expecting reverb or pathing to work.
- **ResonanceRuntime** – Must be in the scene for listener updates and Steam Audio initialization.

---

## Next Steps

- **Bake Pathing** – For multi-path sound around obstacles, run **Bake Pathing** after Bake Probes (see [Bake Workflow](Bake-Workflow.md)).
- **Quality settings** – Tune **ResonanceRuntimeConfig** for occlusion quality, reflection type, and pathing.
- **Debug** – Enable debug overlays and ray visualization to verify occlusion and reflections.
