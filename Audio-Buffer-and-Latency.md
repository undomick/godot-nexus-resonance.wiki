# Audio Buffer and Latency

Nexus Resonance uses Steam Audio's processing block size and Godot's output buffer. Both affect latency and CPU load.

## ResonanceRuntimeConfig → Ray Tracer Settings

| Parameter | Values | Description |
|-----------|--------|-------------|
| `audio_frame_size` | 256, 512, 1024 | Steam Audio processing block size. 512 matches Godot's typical mix callback. |

- **256** – Lower latency, more CPU.
- **512** – Typical Godot mix. Default.
- **1024** – Higher latency, less CPU.

## Project Settings → Audio Driver

**Project Settings → Audio → Driver → Output Latency** – Godot's output buffer latency in ms.

- Lower values reduce latency but increase CPU load.
- Default in this project: 15 ms.

## Tuning

For low-latency scenarios (e.g. VR, music production):

1. Set `audio_frame_size` to 256 in ResonanceRuntimeConfig.
2. Reduce Output Latency in Project Settings (e.g. 5–10 ms).
3. Monitor CPU usage; increase values if you see dropouts.

## See Also

- [ResonanceRuntimeConfig](../audio_resonance_tool/addons/nexus_resonance/scripts/resonance_runtime_config.gd) – `audio_frame_size`
- [Debug-and-Visualization](Debug-and-Visualization.md) – Audio instrumentation for dropout debug
