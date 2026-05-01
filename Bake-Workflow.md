# Bake Workflow

The Nexus Resonance bake pipeline runs in a fixed order. Probes (reflections) must be baked first; pathing and static source/listener are optional follow-ups.

## Bake Order

1. **Bake Probes (Reflections)** - Required first. Samples reverb at probe positions. Requires ResonanceGeometry on MeshInstance3Ds. Saves to the Probe Data resource on the volume.
2. **Bake Pathing** - Optional. Enables multi-path sound around obstacles. Run after Bake Probes.
3. **Bake Static Source / Static Listener** - Optional. For static sound sources or listener positions. Add NodePaths to the volume's `bake_sources` and `bake_listeners` arrays (Bake Targets). Every valid entry produces a dedicated STATICSOURCE/STATICLISTENER IR layer, so you can bake several fixed outdoor emitters (e.g. rain, thunder) into the same probe volume for physically correct indoor reflections. See [Baked Reflections and Outdoor Sources](../docs/baked-reflections-and-outdoor-sources.md).

## Toolbar Buttons

When a **ResonanceProbeVolume** is selected:

- **Bake Probes** - Runs the full bake pipeline (Probes → Pathing → Static Source/Listener). Skips stages that are already up-to-date.
- **Bake Pathing** - Pathing is included in the main bake when `pathing_enabled` is true in the volume's bake_config.
- **Bake More** - Static Source and Static Listener are baked when enabled in bake_config and NodePaths are set.

Bake progress appears in the toolbar. The inspector also shows a **Preview Bake Settings** button to estimate probe count and bake time.

## BakeConfig Parameters

Configure in **ResonanceBakeConfig** (per-volume or Project Settings → Audio → Nexus Resonance):

### Reflection

| Parameter | Description |
|-----------|-------------|
| `reflection_type` | Convolution (0), Parametric (1), Hybrid (2) |
| `bake_num_rays` | Rays per probe (256-16384, default 4096). Higher = better quality, longer bake. |
| `bake_num_bounces` | Bounces per ray (1-32, default 4). Higher = longer reverb tail. |
| `bake_num_threads` | Parallel bake threads (1-64, default 2). |

### Pathing

| Parameter | Description |
|-----------|-------------|
| `pathing_enabled` | Enable pathing bake (multi-path sound propagation). |
| `bake_pathing_vis_range` | Visibility range in meters (10-2000, default 500). |
| `bake_pathing_path_range` | Max path length in meters (10-500, default 100). |
| `bake_pathing_num_samples` | Samples per probe (4-128, default 16). |
| `bake_pathing_radius` | Sphere radius for probe-to-probe visibility (0.1-2.0, default 0.5). |
| `bake_pathing_threshold` | Propagation threshold (0.01-1.0, default 0.1). |

### Additional Bake

| Parameter | Description |
|-----------|-------------|
| `static_source_enabled` | Bake static source from `bake_sources` NodePath. |
| `static_listener_enabled` | Bake static listener from `bake_listeners` NodePath. |

## Prerequisites

- **Export Active Scene** - Run Project → Tools → Nexus Resonance → Export Active Scene before baking.
- **ResonanceRuntime** - Must be in the scene with valid ResonanceRuntimeConfig.
- **ResonanceGeometry** - Must be on MeshInstance3Ds with ResonanceMaterial assigned.

## See Also

- [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility)
- [Editor-Tools](Editor-Tools)
