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
| `probe_data` | ResonanceProbeData | auto-created | Resource storing baked probe data. Auto-created if empty. Save the scene after baking. Required for reverb at runtime. |
| `region_size` | Vector3 | (10, 4, 10) | Size of the probe volume in meters (X, Y, Z). Probes are placed inside this box. |
| `generation_type` | int | 1 | **Centroid (0)** = single probe at center. **Uniform Floor (1)** = probes on horizontal plane. **Volume (2)** = 3D grid filling the box. |
| `spacing` | float | 2.0 | Distance (meters) between probes. Smaller = more probes, higher quality, longer bake time. |
| `height_above_floor` | float | 1.5 | Height (meters) of the probe plane for Uniform Floor mode. Ear height is typically 1.2–1.5. |
| `show_probes` | bool | true | Show probe spheres in the viewport when a ResonanceProbeVolume is selected. Purely visual; does not affect bake or runtime. |
| `viz_probe_scale` | float | 1.0 | Scale of the probe sphere visualization in the editor. Does not affect bake or runtime. |
| `bake_sources` | Array | [] | Array of NodePaths to ResonancePlayer nodes to bake as Static Source. First valid entry is used. Configure Static Source in bake_config. |
| `bake_listeners` | Array | [] | Array of NodePaths to ResonanceListener nodes to bake as Static Listener. First valid entry is used. Configure Static Listener in bake_config. |
| `bake_influence_radius` | float | 10000.0 | Influence radius (meters) for Static Source and Static Listener when the referenced node has no custom radius. |

### Probe Layout

- **Centroid**: Single probe at the center of the volume.
- **Uniform Floor**: Probes on a horizontal plane at `height_above_floor` above the floor. Use `generate_probes_on_floor_raycast()` for floor raycast; requires CollisionShape3D on floor.
- **Volume**: 3D grid filling the box. Probes spaced by `spacing`.

### Methods

| Method | Description |
|--------|-------------|
| `bake_probes()` | Bakes reflection probes for this volume. Uses bake_config or Project Settings. Run from editor toolbar when volume is selected. |
| `bake_probes_with_floor_points(points: PackedVector3Array)` | Bakes probes at pre-computed floor raycast points. Call from worker thread; generate points via `generate_probes_on_floor_raycast()` on main thread. |
| `generate_probes_on_floor_raycast()` | For Uniform Floor: raycast down onto collision geometry. Returns probe positions. Requires CollisionShape3D on floor. Must be called from main thread. |
| `reload_probe_batch()` | Reloads probe data from the probe_data resource into the server. Call after pathing or static listener/source bake to apply updated data without restarting. |

### Note on Deletion

Deleting a probe volume that is still referenced by `ResonancePlayer.pathing_probe_volume` can trigger a Godot engine error. Clear `pathing_probe_volume` manually before deleting, or use **Project → Tools → Nexus Resonance → Unlink Probe Volume References**.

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

- **bake_sources**: Array of NodePaths to ResonancePlayer nodes. First valid entry is used when `static_source_enabled` is true.
- **bake_listeners**: Array of NodePaths to ResonanceListener nodes. First valid entry is used when `static_listener_enabled` is true.
- Static Source/Listener bakes add baked direct/response at the referenced node's position at bake time.

---

## Usage Tips

- Place Probe Volumes to cover playable areas. Overlap volumes if needed; the closest probes influence the listener.
- Use **Uniform Floor** for typical indoor levels; **Volume** for multi-story or complex vertical spaces.
- Pathing visibility params (`bake_pathing_vis_range`, `bake_pathing_radius`, `bake_pathing_threshold`) are used both when baking and at runtime. ResonanceRuntime reads them from the first Probe Volume with bake_config.
- Save the scene after baking so `probe_data` is persisted.
