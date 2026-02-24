# Debug and Visualization

Nexus Resonance provides a debug overlay, ray visualization, and the ResonanceLogger for troubleshooting.

## Debug Overlay

When **ResonanceRuntime** → `debug_overlay_visible` is true, a debug overlay appears in-game showing:

- **Server Status** – Output direct/reverb, reflection type, realtime rays, init state.
- **Audio Instrumentation** – Per-player dropout debug (input_dropped, output_underrun, late_mix, etc.).
- **Reverb Bus (Convolution)** – Mixer feeds, effect process stats, activator state.
- **Log (ResonanceLogger)** – Filterable log with category checkboxes.

The overlay is added as a child of ResonanceRuntime when the scene runs.

## Occlusion / Reflection / Path Ray Visualization

### Debug Reflections (Realtime Rays)

- Enable **Realtime Rays** (64+) in ResonanceRuntimeConfig → Ray Tracer Settings.
- Enable **Debug Reflections** in ResonanceRuntimeConfig → Debug.
- Add a **ResonanceListener** (e.g. under Camera3D).

Geometry from ResonanceGeometry or re-exported static scenes is used for ray visualization. Rays are drawn from the listener origin.

### Debug Pathing

- Enable **debug_pathing** in ResonanceRuntimeConfig.
- Requires `pathing_enabled` and baked pathing in probe data.

### Debug Occlusion (Physics Fallback)

The **DebugVisualizer** node uses Godot Physics raycasts (not Steam Audio geometry). For accurate audio debugging, use **Debug Occlusion** on ResonanceRuntime, which draws lines from actual C++ raycast data.

## ResonanceLogger

Access via autoload or `Engine.get_singleton("ResonanceLogger")`. Categories: reflections, realtime_rays, source_volume, pathing, occlusion, init, bake, validation.

See [Project-Settings](Project-Settings.md) for logger configuration.

## Troubleshooting Quick Reference

| Issue | Solution |
|-------|----------|
| **Debug Reflection Rays** | Enable Realtime Rays (64+) in ResonanceRuntimeConfig and Debug Reflections. Add ResonanceListener. |
| **Probes not visible** | Select ResonanceProbeVolume and enable the "Viz" toggle in the toolbar. Ensure GDExtension is loaded. |
| **Probe batch rejected / no reverb** | Baked reflection type must match runtime (see [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility.md)). Or pathing enabled but no pathing baked; disable pathing or re-bake with Pathing enabled. |

## See Also

- [Project-Settings](Project-Settings.md) – Logger settings
- [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility.md) – Reflection type matching
- [Audio-Buffer-and-Latency](Audio-Buffer-and-Latency.md) – Dropout debugging
