# Debugging Nexus Resonance

This page describes how to debug Nexus Resonance: Steam Audio validation, debug flags, logging, and export debugging.

---

## Steam Audio API Validation

The Steam Audio (Phonon) library includes an optional validation layer that checks API parameters. When enabled, it can emit warnings for edge cases (e.g. `reverbTimes=0`, `eqCoeffs>1`). These warnings help detect API misuse but can be noisy during normal development.

### Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `context_validation` | `false` | Enable Steam Audio API validation. When `true`, warnings like `invalid IPLfloat32` appear in the Godot output. |

### How to Enable

**Via ResonanceRuntimeConfig (apply):**

```gdscript
# In your init script or ResonanceRuntime setup
var config = ResonanceRuntimeConfig.new()
config.apply({
    "context_validation": true  # Enable for debugging Steam Audio API issues
})
```

**Via Project Settings / ResonanceRuntimeConfig resource:**

Add `context_validation: true` to your runtime config dictionary or .tres resource.

### When to Use

- **Enable** (`true`): When investigating Steam Audio warnings, API misuse, or parameter validation errors. See [Known-Issues](Known-Issues) for common warnings.
- **Disable** (`false`, default): For normal development and release. Suppresses validation warnings from Steam Audio simulation edge cases.

---

## Debug Flags (ResonanceServer)

ResonanceServer exposes debug flags that enable visualization and callbacks. Configure via ResonanceRuntimeConfig `apply()` or the ResonanceRuntime node.

| Flag | Config Key | Description |
|------|------------|-------------|
| **debug_occlusion** | `debug_occlusion` | Enable occlusion ray debug. |
| **debug_reflections** | `debug_reflections` | Enable reflection ray visualization. Requires **Realtime Rays** > 0. Populates `get_ray_debug_segments()`. |
| **debug_pathing** | `debug_pathing` | Enable pathing visualization. Populates path segments for debug overlay. Requires `pathing_enabled`. |

### Enabling via Config

```gdscript
config.apply({
    "debug_occlusion": true,
    "debug_reflections": true,
    "debug_pathing": true
})
```

### Enabling at Runtime (ResonanceServer)

```gdscript
var server = Engine.get_singleton("ResonanceServer")
server.set_debug_occlusion(true)
server.set_debug_reflections(true)
server.set_debug_pathing(true)
```

### Ray Visualization

With **Enable Debug** on ResonanceRuntime, the **player overlay** toggled on (`player_overlay_toggle_key`, default F3), and Realtime Rays (64+), use:

```gdscript
var segments = server.get_ray_debug_segments()      # From listener
var segments_at = server.get_ray_debug_segments_at(Vector3(x, y, z))  # From position
```

Each segment: `{from: Vector3, to: Vector3, bounce: int}`. Draw as lines for visualization.

---

## ResonanceLogger

ResonanceLogger provides categorized logging. Use it to trace init, bake, reflections, pathing, and validation.

The on-screen **debug overlay** and the optional **NDJSON file** (see Project Settings) are separate: the overlay shows live state; the file receives lines emitted through `ResonanceLogger.log(...)` and C++ `resonance_logger_log` when the **ResonanceLogger** autoload is running (typically during Play, not in the bare editor).

### Categories

- `reflections`, `realtime_rays`, `source_volume`, `pathing`, `occlusion`, `init`, `bake`, `validation`

### Usage

```gdscript
ResonanceLogger.log("reflections", "message", {"key": "value"})
ResonanceLogger.set_category_enabled("bake", true)
var entries = ResonanceLogger.get_recent_entries(32)
```

### Configuration

See [Project-Settings](Project-Settings) for `nexus/resonance/logger/` settings (categories_enabled, output_to_file, file_path).

---

## Godot Engine Debugging

### Verbose Output

Run Godot with `--verbose` to get detailed engine output (e.g. ObjectDB leaks, resource leaks at exit):

```bash
godot --path /path/to/project --verbose
```

Or for exported games:

```bash
./nexus_resonance.console.exe --verbose
```

### Debug overlay (default F1)

Enable **Enable Debug** on ResonanceRuntime, then press **debug_overlay_toggle_key** (default **F1**) in-game to toggle the Nexus Resonance debug overlay. Shows server status, audio source **summary**, compact reverb stats + optional raw counters, and ResonanceLogger tail. With the overlay open, use **Alt** shortcuts (1–4, R, A, E, comma/period, T) as in [Debug-and-Visualization](Debug-and-Visualization); no mouse required.

---

## Export Debugging

### Console Build

Export with **Export With Debug** or use the `.console.exe` build to see stdout/stderr in a terminal.

### Capturing Logs (Windows PowerShell)

```powershell
cd path\to\export
.\nexus_resonance.console.exe 2>&1 | Tee-Object -FilePath export_log.txt
```

### Capturing Logs (Linux/macOS)

```bash
./nexus_resonance.console 2>&1 | tee export_log.txt
```

Let the game run for 30–60 seconds to capture startup warnings (e.g. Steam Audio NaN, reverbTimes=0). See [Export](Export) for export setup.

---

## Quick Reference

| Goal | Action |
|------|--------|
| **Steam Audio API warnings** | Set `context_validation: true` in config |
| **Reflection ray viz** | **Enable Debug** + toggle player overlay (F3) + Realtime Rays 64+ |
| **Pathing viz** | `debug_pathing: true` + `pathing_enabled` |
| **Log to file** | Project Settings → `nexus/resonance/logger/output_to_file` = true |
| **Engine leaks at exit** | Run with `--verbose` |
| **Export logs** | Use .console.exe and redirect stdout/stderr to file |

---

## See Also

- [Debug-and-Visualization](Debug-and-Visualization) – Debug overlay, ray visualization
- [Known-Issues](Known-Issues) – Common warnings and workarounds
- [Project-Settings](Project-Settings) – Logger configuration
- [Export](Export) – Export setup and DLLs
