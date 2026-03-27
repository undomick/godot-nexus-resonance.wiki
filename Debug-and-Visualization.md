# Debug and Visualization

Nexus Resonance provides a debug overlay, ray visualization, the ResonanceLogger, and an optional performance overlay for troubleshooting.

## Debug Overlay

Turn **Enable Debug** on **ResonanceRuntime** (Runtime Debug) for development; when it is off, overlay keys do nothing. Press your **debug_overlay_toggle_key** (default **F1**) in-game to toggle the debug overlay. It shows:

- **Server Status** – Direct/reverb output, reflection type, realtime rays, single server line (warns **waiting for geometry** only when initialized but not simulating).
- **Audio Instrumentation** – **Summary** line: total sources, idle count, playing OK / no data / with issues, audio block size. **Alt+A** toggles per-source lines for up to five problem players. **Exclude From Debug** on ResonancePlayer still excludes them from counts.
- **Reverb Bus** – Short **compact** lines (mixer, effect success, fetch cache miss %, activator). **Alt+E** toggles the **Raw counters** fold for full numbers.
- **Log (ResonanceLogger)** – Scrollable tail; categories shown as a text strip (**✓** = on). **Alt+,** / **Alt+.** move selection; **Alt+T** toggles the selected category.

**Keyboard (while overlay is open, hold Alt):** **1–4** fold/unfold the four main sections; **R** reset reverb + player instrumentation counters; **A** audio details; **E** reverb expert fold; **,** / **.** log category; **T** toggle category.

The overlay is added as a child of ResonanceRuntime when the scene runs. Max height is limited (~65% of viewport) with an outer scrollbar so the layout does not grow without bound.

## Occlusion / Reflection Ray Visualization

### Player / source ray overlay (ResonanceRuntime)

- **Enable Debug** must be on; then press **player_overlay_toggle_key** (default **F3**) to toggle occlusion and reflection ray visualization.
- **Occlusion**: Draws rays from sources; requires ResonanceServer debug support.
- **Reflection (Realtime Rays)**: Requires **Realtime Rays** (64+) in ResonanceRuntimeConfig, ResonanceListener in scene, and the player overlay toggled on.

### Debug Occlusion (Physics Fallback)

The **DebugVisualizer** node uses Godot Physics raycasts (not Steam Audio geometry). For accurate audio debugging, use **Enable Debug** and the **player overlay** toggle on ResonanceRuntime, which draws lines from actual C++ raycast data.

## Performance Overlay

- **Enable Debug** must be on. Press **performance_overlay_toggle_key** (default **F2**) to toggle the performance overlay (FPS, frame time, physics time). It stays off until you toggle it.
- Independent from the debug overlay; can be shown without opening the debug overlay.

## ResonanceLogger

Access via autoload or `Engine.get_singleton("ResonanceLogger")`. Categories: reflections, realtime_rays, source_volume, pathing, occlusion, init, bake, validation.

See [Project-Settings](Project-Settings) for logger configuration.

## Troubleshooting Quick Reference

| Issue | Solution |
|-------|----------|
| **No reverb at runtime** | Run **Project → Tools → Nexus Resonance → Export Active Scene** before baking. Check probe-runtime compatibility (see [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility)). Ensure probe_data is saved after bake. |
| **No occlusion** | Add **ResonanceStaticGeometry** (or ResonanceDynamicGeometry for moving objects) to each MeshInstance3D that should affect audio. Assign a **ResonanceMaterial**. Export static scene before baking. |
| **Pathing errors** (e.g. "Pathing enabled but no pathing data") | Enable `pathing_enabled` in the volume's **ResonanceBakeConfig**, then run **Bake Probes** (pathing is baked when enabled). Or disable pathing in ResonanceRuntimeConfig if you don't need it. |
| **Debug Reflection Rays** | Enable Debug on ResonanceRuntime, Realtime Rays (64+) in ResonanceRuntimeConfig, toggle player overlay (F3). Add ResonanceListener. |
| **Probes not visible** | Select ResonanceProbeVolume and enable the "Viz" toggle in the toolbar. Ensure GDExtension is loaded. |
| **Probe batch rejected / no reverb** | Baked reflection type must match runtime (see [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility)). Or pathing enabled but no pathing baked; disable pathing or re-bake with Pathing enabled. |

## See Also

- [Debugging](Debugging) - Complete guide to debugging (Steam Audio validation, logging, export)
- [Project-Settings](Project-Settings) - Logger settings
- [Probe-Runtime-Compatibility](Probe-Runtime-Compatibility) - Reflection type matching
- [Audio-Buffer-and-Latency](Audio-Buffer-and-Latency) - Dropout debugging
