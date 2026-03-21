# Project Settings

Nexus Resonance registers project settings under **Nexus → Resonance** (`nexus/resonance/…`) so they sit alongside other Nexus-family addons. Legacy paths **`audio/nexus_resonance/*`** are migrated automatically when the editor loads the Resonance plugin.

## Logger Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `nexus/resonance/logger/categories_enabled` | Dictionary | `{}` | Per-category enable/disable. Keys: category names, values: bool. |
| `nexus/resonance/logger/output_to_file` | bool | false | Write log entries to a file. |
| `nexus/resonance/logger/file_path` | String | `"user://nexus_resonance_log.ndjson"` | Path for file output (NDJSON format). |
| `nexus/resonance/logger/steam_audio_verbose` | bool | false | Forward Steam Audio INFO/DEBUG logs to Godot output. |

## ResonanceLogger Autoload

The plugin registers **ResonanceLogger** as an autoload when enabled. Access via `Engine.get_singleton("ResonanceLogger")` or the autoload name.

### Categories

- `reflections`
- `realtime_rays`
- `source_volume`
- `pathing`
- `occlusion`
- `init`
- `bake`
- `validation`

### Usage

```gdscript
# From GDScript
ResonanceLogger.log("reflections", "message", {"key": "value"})

# Enable/disable categories
ResonanceLogger.set_category_enabled("bake", true)
ResonanceLogger.is_category_enabled("bake")

# Get recent entries (e.g. for overlay)
var entries = ResonanceLogger.get_recent_entries(32)
```

## See Also

- [Debug-and-Visualization](Debug-and-Visualization) – Debug overlay uses ResonanceLogger
