# ResonanceProbeVolume and ResonanceBakeConfig

## Overview

**ResonanceProbeVolume** defines a 3D region where Steam Audio bakes reverb data. Probes are placed according to `generation_type` and `spacing`. Use **Bake Probes** in the viewport toolbar (when selected) to compute reflection data, then optionally **Bake Pathing** for multi-path propagation. Probe data is stored in the `probe_data` resource.

**ResonanceBakeConfig** is the per-volume bake configuration. Assign from ResonanceProbeVolume as `bake_config` for reusable presets. Save as .tres for sharing across scenes. Falls back to `create_default()` when null.

---

## ResonanceProbeVolume (Node3D)

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `bake_config` | ResonanceBakeConfig | null | Per-volume bake configuration. When null, a default config is used. Assign for reflection type, pathing, static source/listener, and quality settings. |
| `probe_data` | ResonanceProbeData | auto-created | Resource storing baked probe data. Auto-created if empty. Save the scene after baking. Required for reverb at runtime. Default external path: `<scene>_<node_path>_batch.tres` or `.res` (see **Project Settings → Nexus → Resonance → Export → Probe data format**). |
| `region_size` | Vector3 | (10, 4, 10) | Size of the probe volume in meters (X, Y, Z). Probes are placed inside this box. |
| `generation_type` | int | 1 | **Centroid (0)** = single probe at center. **Uniform Floor (1)** = probes on horizontal plane. **Volume (2)** = 3D grid filling the box. |
| `spacing` | float | 2.0 | Distance (meters) between probes. Smaller = more probes, higher quality, longer bake time. |
| `height_above_floor` | float | 1.5 | Height (meters) of the probe plane for Uniform Floor mode. Ear height is typically 1.2–1.5. |
| `show_probes` | bool | true | Show probe spheres in the viewport when a ResonanceProbeVolume is selected. Purely visual; does not affect bake or runtime. |
| `viz_probe_scale` | float | 1.0 | Scale of the probe sphere visualization in the editor. Does not affect bake or runtime. |
| `bake_sources` | Array | [] | Array of NodePaths to ResonancePlayer nodes to bake as Static Source. Every valid entry produces one STATICSOURCE pass so multiple fixed outdoor emitters (e.g. rain, thunder) get position-dependent IRs that respect source→listener walls. Configure Static Source in bake_config. |
| `bake_listeners` | Array | [] | Array of NodePaths to ResonanceListener nodes to bake as Static Listener. Every valid entry produces one STATICLISTENER pass. Configure Static Listener in bake_config. |
| `bake_influence_radius` | float | 10000.0 | Influence radius (meters) for Static Source and Static Listener when the referenced node has no custom radius. |

### Probe Layout

- **Centroid**: Single probe at the center of the volume.
- **Uniform Floor**: Probes on a horizontal plane at `height_above_floor` above the floor. Use `generate_probes_on_floor_raycast()` for floor raycast; requires CollisionShape3D on floor.
- **Volume**: 3D grid filling the box. Probes spaced by `spacing`.

### Methods

| Method | Description |
|--------|-------------|
| `bake_probes()` | **Deprecated, scheduled for removal in 1.0.** Reflection-only bake. Use `ResonanceBakeRunner.run_bake([volume])` instead, see "Deprecated: native bake API" below. |
| `bake_probes_with_floor_points(points: PackedVector3Array)` | **Deprecated, scheduled for removal in 1.0.** Reflection-only bake at pre-computed floor raycast points. Use `ResonanceBakeRunner.run_bake([volume])` instead. |
| `generate_probes_on_floor_raycast()` | For Uniform Floor: raycast down onto collision geometry. Returns probe positions. Requires CollisionShape3D on floor. Must be called from main thread. |
| `reload_probe_batch()` | Reloads probe data from the probe_data resource into the server. Call after pathing or static listener/source bake to apply updated data without restarting. |

### Note on Deletion

Deleting a probe volume that is still referenced by `ResonancePlayer.pathing_probe_volume` can trigger a Godot engine error. Clear `pathing_probe_volume` manually before deleting, or use **Project → Tools → Nexus Resonance → Unlink Probe Volume References**.

### Deprecated: native bake API

`ResonanceProbeVolume.bake_probes()` and `bake_probes_with_floor_points()` are deprecated and scheduled for removal in 1.0. They run only the reflection layer and skip:

- pathing bake,
- static source / static listener bakes,
- automatic re-export of stale `ResonanceStaticScene` assets,
- undo backup of the previous probe data,
- `static_scene_params_hash` / `static_source_params_hash` / `static_listener_params_hash` bookkeeping (the inspector will report `Outdated` afterwards).

Calling either method now emits a deprecation warning. The supported entry point is `ResonanceBakeRunner.run_bake([volume])`, used by the inspector bake button and **Project → Tools → Nexus Resonance → Bake**. It performs the full pipeline and updates all bookkeeping hashes.

### Probe positions are world-fixed after bake

`iplProbeBatchSave` stores absolute positions, so moving or scaling a `ResonanceProbeVolume` after baking does *not* relocate the probes - the volume bounds get out of sync with the probes serving its area. Re-bake after any transform change, or keep the volume static and reposition by re-baking with the new transform.

### Threading parameter is intentionally not in the bake hash

`bake_num_threads` is fed to the C++ baker but excluded from `_get_bake_params_hash()` because it only affects bake duration, not the resulting probe data. Switching threads alone does not mark a volume `Outdated`.

---

## ResonanceBakeConfig (Resource)

### Reflection

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `reflection_type` | int | 2 | Reverb algorithm for bake: **Convolution (0)** = full IR. **Parametric (1)** = quick. **Hybrid (2)** = balanced. |

### Pathing

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `pathing_enabled` | bool | false | Enable pathing bake (multi-path sound propagation). |
| `bake_pathing_vis_range` | float | 500.0 | Pathing visibility range in meters. Max distance for path finding. Used at bake and runtime. |
| `bake_pathing_path_range` | float | 100.0 | Pathing path range in meters. Max length of propagated paths. |
| `bake_pathing_num_samples` | int | 16 | Number of pathing samples per probe (4–128). Higher = smoother, longer bake. |
| `bake_pathing_radius` | float | 0.5 | Sphere radius around each probe for probe-to-probe visibility tests (0.1–2.0). Larger = more samples, longer bake. Used at bake and runtime. |
| `bake_pathing_threshold` | float | 0.1 | Pathing propagation threshold (0.01–1.0). Lower = more paths, longer bake. Used at bake and runtime. |

### Additional Bake

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `static_source_enabled` | bool | false | Bake static source from `bake_sources` NodePath. Adds baked direct sound at source position. |
| `static_listener_enabled` | bool | false | Bake static listener from `bake_listeners` NodePath. Adds baked response at listener position. |

### Quality

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `bake_num_rays` | int | 4096 | Reflection rays per probe (256–16384). Higher = better quality, longer bake. |
| `bake_num_bounces` | int | 4 | Reflection bounces per ray (1–32). Higher = longer reverb tail, longer bake. |
| `bake_num_threads` | int | 2 | Parallel bake threads (1–64). More = faster bake, more CPU. |

### Methods

| Method | Description |
|--------|-------------|
| `get_bake_params()` | Returns bake params dictionary for C++ set_bake_params. |
| `create_default()` | Creates default bake config for volumes without one assigned. |

---

## bake_sources and bake_listeners

- **bake_sources**: Array of NodePaths to ResonancePlayer nodes. The bake pipeline issues one STATICSOURCE pass per valid entry when `static_source_enabled` is true, so you can bake several fixed outdoor emitters (e.g. rain + thunder) into the same probe volume.
- **bake_listeners**: Array of NodePaths to ResonanceListener nodes. One STATICLISTENER pass per valid entry when `static_listener_enabled` is true.
- Static Source/Listener bakes add baked direct/response at the referenced node's position at bake time.
- Pair with `reflections_type = Baked Static Source` (or `Baked Static Listener`) on the player and point `current_baked_source` / `current_baked_listener` at the same node to select the matching IR at runtime.
- See [Baked Reflections and Outdoor Sources](../docs/baked-reflections-and-outdoor-sources.md) for the full workflow for fixing outdoor sounds leaking through walls.

---

## Usage Tips

- Place Probe Volumes to cover playable areas. Overlap volumes if needed; the closest probes influence the listener.
- Use **Uniform Floor** for typical indoor levels; **Volume** for multi-story or complex vertical spaces.
- Pathing visibility params (`bake_pathing_vis_range`, `bake_pathing_radius`, `bake_pathing_threshold`) are used both when baking and at runtime. ResonanceRuntime reads them from the first Probe Volume with bake_config.
- Save the scene after baking so `probe_data` is persisted.
