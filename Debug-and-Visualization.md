# Debug and Visualization

Nexus Resonance provides a debug overlay, ray visualization, the ResonanceLogger, and an optional performance overlay for troubleshooting.

## Debug Overlay

Press **F3** in-game to toggle the debug overlay. It shows:

- **Server Status** - Output direct/reverb, reflection type, realtime rays, init state.
- **Audio Instrumentation** - Per-player dropout debug (input_dropped, output_underrun, late_mix, etc.). Shows stats even when idle (useful for bursty sources like footsteps). Enable **Exclude From Debug** on ResonancePlayer to hide from the list.
- **Reverb Bus (Convolution)** - Mixer feeds, effect process stats, activator state.
- **Log (ResonanceLogger)** - Filterable log with category checkboxes. Log panel opens expanded by default.

The overlay is added as a child of ResonanceRuntime when the scene runs.

## Occlusion / Reflection Ray Visualization

### Debug Sources (ResonanceRuntime)

- Enable **debug_sources** on ResonanceRuntime to visualize both occlusion rays and reflection rays.
- **Occlusion**: Draws rays from sources; requires ResonanceServer debug support.
- **Reflection (Realtime Rays)**: Requires **Realtime Rays** (64+) in ResonanceRuntimeConfig, ResonanceListener in scene, and `debug_sources` enabled.

### Debug Occlusion (Physics Fallback)

The **DebugVisualizer** node uses Godot Physics raycasts (not Steam Audio geometry). For accurate audio debugging, use **debug_sources** on ResonanceRuntime, which draws lines from actual C++ raycast data.

## Performance Overlay

- Enable **performance_overlay_enabled** on ResonanceRuntime.
- Press **F4** in-game to toggle the performance overlay (FPS, frame time, physics time).
- Independent from the debug overlay; can be shown without opening the debug overlay.

## ResonanceLogger

Access via autoload or `Engine.get_singleton("ResonanceLogger")`. Categories: reflections, realtime_rays, source_volume, pathing, occlusion, init, bake, validation.

See [Project-Settings](Project-Settings.md) for logger configuration.

## Troubleshooting Quick Reference

| Issue | Solution |
|-------|----------|
| **No reverb at runtime** | Run **Project → Tools → Nexus Resonance → Export Active Scene** before baking. Check probe-runtime compatibility (see [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility.md)). Ensure probe_data is saved after bake. |
| **No occlusion** | Add **ResonanceStaticGeometry** (or ResonanceDynamicGeometry for moving objects) to each MeshInstance3D that should affect audio. Assign a **ResonanceMaterial**. Export static scene before baking. |
| **Pathing errors** (e.g. "Pathing enabled but no pathing data") | Enable `pathing_enabled` in the volume's **ResonanceBakeConfig**, then run **Bake Probes** (pathing is baked when enabled). Or disable pathing in ResonanceRuntimeConfig if you don't need it. |
| **Debug Reflection Rays** | Enable Realtime Rays (64+) in ResonanceRuntimeConfig and debug_sources on ResonanceRuntime. Add ResonanceListener. |
| **Probes not visible** | Select ResonanceProbeVolume and enable the "Viz" toggle in the toolbar. Ensure GDExtension is loaded. |
| **Probe batch rejected / no reverb** | Baked reflection type must match runtime (see [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility.md)). Or pathing enabled but no pathing baked; disable pathing or re-bake with Pathing enabled. |

## See Also

- [Debugging](Debugging.md) - Complete guide to debugging (Steam Audio validation, logging, export)
- [Project-Settings](Project-Settings.md) - Logger settings
- [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility.md) - Reflection type matching
- [Audio-Buffer-and-Latency](Audio-Buffer-and-Latency.md) - Dropout debugging
