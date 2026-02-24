# Project Settings

Nexus Resonance registers project settings under **audio/nexus_resonance/logger/** for the ResonanceLogger autoload.

## Logger Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `audio/nexus_resonance/logger/categories_enabled` | Dictionary | `{}` | Per-category enable/disable. Keys: category names, values: bool. |
| `audio/nexus_resonance/logger/output_to_file` | bool | false | Write log entries to a file. |
| `audio/nexus_resonance/logger/file_path` | String | `"user://nexus_resonance_log.ndjson"` | Path for file output (NDJSON format). |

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

- [Debug-and-Visualization](Debug-and-Visualization.md) – Debug overlay uses ResonanceLogger
