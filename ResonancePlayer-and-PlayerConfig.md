# ResonancePlayer and ResonancePlayerConfig

## Overview

**ResonancePlayer** extends `AudioStreamPlayer3D` and replaces it for spatial audio sources that interact with Steam Audio geometry. Assign a **ResonancePlayerConfig** to enable occlusion, distance attenuation, air absorption, directivity, and pathing. When `player_config` is null, behaves as a normal AudioStreamPlayer3D (no Resonance processing).

---

## ResonancePlayer (extends AudioStreamPlayer3D)

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `bus` | StringName | Audio bus for direct and pathing output (inherited from AudioStreamPlayer3D). Default: Master. Route to any bus for flexible mixing (Unity parity). |
| `player_config` | ResonancePlayerConfig | Per-source config. When set, enables Steam Audio processing (occlusion, reverb, pathing, etc.). When null, acts as plain AudioStreamPlayer3D. |
| `pathing_probe_volume` | NodePath | Optional ResonanceProbeVolume to use for path finding. Empty = use first loaded volume with pathing. Only used when player_config is set. **Note:** Deleting a probe volume that is still referenced here can trigger a Godot engine error. Clear this property manually before deleting the volume if needed. |

### Methods

| Method | Description |
|--------|-------------|
| `play_stream(from_position: float = 0.0)` | Starts playback with Resonance processing. Only applies when player_config is set. |

### Occlusion

- Volumetric occlusion uses `player_config.occlusion_samples` (1–64; only when runtime `occlusion_type` is Volumetric).
- `max_transmission_surfaces` limits how many surfaces are considered **along the transmission path** (Steam Audio `numTransmissionRays`), not lateral blending at material edges. Frequency banding for transmission is set on the runtime config (`transmission_type` → direct-effect `IPLTransmissionType`); see [Transmission vs occlusion (Steam Audio)](ResonanceRuntime-and-RuntimeConfig.md#transmission-vs-occlusion-steam-audio).
- Occlusion mode (Raycast vs Volumetric) comes from ResonanceRuntimeConfig.

### Directivity

- Enable `directivity_enabled` in ResonancePlayerConfig.
- Sound projects along negative Z-axis (Forward).
- `directivity_weight`: 0 = Omnidirectional, 1 = Dipole (figure-8).
- `directivity_power`: Sharpness (0–4). 0 = broad cone, 4 = narrow beam.

### Directivity Gizmo

- Single toggle `show_directivity_gizmo` on the ResonancePlayer node controls visibility in both the editor Scene viewport and the running scene. `true` = shown everywhere, `false` = hidden everywhere. Independent from the Debug HUD toggles in ResonanceServer.
- Wireframe style: amber dipole polar curve for Simulation Defined, cyan unit sphere + forward arrow for Omni or User Defined. The gizmo automatically refreshes when `player_config` or any of the directivity fields (`directivity_enabled`, `directivity_input`, `directivity_weight`, `directivity_power`, `directivity_value`) change.
- Shape comes from the static helper `ResonancePlayer.build_directivity_gizmo_lines(enabled, input_mode, weight, power, user_value, size)`. The same function backs both the editor gizmo and the runtime drawer, so the two match exactly. Pass size in meters (default used internally: `1.0`).

### Pathing Probe Volume

- `pathing_probe_volume` lets you assign a specific Probe Volume for path finding.
- If empty, the first loaded volume with pathing data is used.
- Use when multiple Probe Volumes exist and you want a source to use a specific one.

### AnimationPlayer (audio)

Godot’s **Audio Clips** track (`Animation.TYPE_AUDIO`) uses `AudioStreamPolyphonic`. Returning a `ResonanceStreamPlayback` for that stream **crashes on Windows** (before playback starts). The extension keeps **native** polyphonic playback (dry for Steam). For Steam, enable **`convert_animation_audio_tracks_at_runtime`** on the `ResonancePlayer`, or use **Call Method** → `play_animation_audio_clip`, or **Convert Animation Audio Tracks…** / **Auto-Convert on Save**. The batch converter skips tracks with **use blend** (warning in Output).

### Perspective Correction

- Per-source override via `perspective_correction_override`: Use Global (-1), Disabled (0), Enabled (1).
- When Enabled, `perspective_factor` (0.5–2.0) is used for on-screen position mapping.

---

## ResonancePlayerConfig (Resource)

Per-source configuration. Create or link in ResonancePlayer. Save as .tres for reusable presets. Falls back to member vars when null. Structure aligned with Steam Audio Source.

### Distance / Attenuation

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `min_distance` | float | 1.0 | Distance (meters) at which sound is at full volume. Closer than this: no attenuation. |
| `max_distance` | float | 500.0 | Max distance (meters) for attenuation. Sound reaches minimum volume at this range. |
| `attenuation_mode` | int | 0 | **Inverse (0)** = physics-based (1/distance). **Linear (1)** = linear falloff. **Curve (2)** = custom attenuation_curve. |
| `attenuation_curve` | Curve | null | Custom attenuation curve. X = normalized distance (0..1), Y = volume. Used when attenuation_mode is Curve. |

### Direct Sound

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `source_radius` | float | 1.0 | Radius of the sound source in meters. Affects occlusion and diffraction. |
| `air_absorption_enabled` | bool | true | Enable distance-based air absorption. Distant sounds appear muffled. |
| `air_absorption_input` | int | 0 | **Simulation (0)** = physics-based. **User Defined (1)** = use low/mid/high sliders. |
| `air_absorption_low` | float | 1.0 | Low-band (≤800 Hz) EQ. 0 = fully attenuated, 1 = no change. Only when air_absorption_input is User Defined. |
| `air_absorption_mid` | float | 1.0 | Mid-band (800 Hz–8 kHz) EQ. |
| `air_absorption_high` | float | 1.0 | High-band (≥8 kHz) EQ. |

### Directivity

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `directivity_enabled` | bool | false | If enabled, the sound source becomes directional. Projects along negative Z-axis (Forward). |
| `directivity_weight` | float | 0.0 | Shape: 0 = Omnidirectional, 1 = Dipole (figure-8). Intermediate = blend. |
| `directivity_power` | float | 1.0 | Sharpness of the directivity pattern. 0 = broad cone, 4 = narrow beam. |

### Output

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `reverb_bus_override` | int | -1 | **Use Global (-1)** = use ResonanceRuntimeConfig.reverb_bus_name. **Custom (0)** = use `reverb_bus_name`. **Parametric/Hybrid:** split wet uses that bus when it differs from dry. **Convolution/TAN:** one global reflection mixer on the runtime reverb bus (no per-source convolution tap via this field). |
| `reverb_bus_name` | StringName | ResonanceReverb | **Parametric/Hybrid:** wet split destination when it differs from the dry bus. **Convolution/TAN:** not used for separate mixers; runtime reverb bus send follows `ResonanceRuntimeConfig.bus`. |
| `direct_binaural_override` | int | -1 | Per-source binaural override. **Use Global (-1)** = follow RuntimeConfig.reverb_binaural. **Disabled (0)** = panning. **Enabled (1)** = force HRTF. |
| `spatial_blend` | float | 1.0 | Blend between unspatialized (0) and fully 3D spatialized (1). Diegetic vs. non-diegetic mix. |
| `use_ambisonics_encode` | bool | false | Encode point source to Ambisonics before binaural. For Ambisonic mix scenarios. Usually leave disabled. |

### Performance

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `playback_parameter_min_interval` | float | 0.0 | Minimum seconds between full playback-parameter updates (occlusion/transmission readback → internal playback). 0 = every frame unless other gating applies. |
| `playback_parameter_min_move` | float | 0.0 | Minimum source movement (m) to force an update when used with `playback_parameter_min_interval`. |
| `playback_coeff_smoothing_time` | float | 0.0 | Exponential smoothing (seconds) for **simulation-defined** occlusion and transmission. 0 = off. When &gt; 0, updates run **every frame** for that source while active (reduces harsh steps at boundaries; not a substitute for volumetric transmission). |

### Occlusion

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `occlusion_samples` | int | 64 | Rays per source for volumetric occlusion (1–64, `numOcclusionSamples`). Used when runtime `occlusion_type` is Volumetric. Higher = more stable occlusion fraction near boundaries; lower = less CPU. |
| `max_transmission_surfaces` | int | 32 | Max surfaces along the transmission path from listener (1–256, `numTransmissionRays`). Deeper stacks of walls along one path need higher values; does not blend two materials at a lateral edge. |

### Pathing

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `path_validation_override` | int | -1 | **Use Global (-1)** = `ResonanceRuntimeConfig.path_validation_enabled`. **Disabled (0)** / **Enabled (1)** = force off or on. Validates baked paths against dynamic geometry (higher CPU). |
| `find_alternate_paths_override` | int | -1 | **Use Global (-1)** = `ResonanceRuntimeConfig.find_alternate_paths`. **Disabled (0)** / **Enabled (1)**. Alternate path search when occluded; only if validation is on for this source. Very CPU-heavy. |

### Mix Levels

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `direct_mix_level` | float | 1.0 | Volume of the direct (line-of-sight) sound path. Range 0–10. 1.0 = nominal. |
| `reflections_mix_level` | float | 1.0 | Volume of reflections and reverb. Range 0–10. |
| `pathing_mix_level` | float | 1.0 | Volume of pathing (multi-path propagation). Range 0–10. Requires baked pathing data. |

Changes to `direct_mix_level`, `reflections_mix_level`, and `pathing_mix_level` are smoothed over each Steam-Audio-sized processing block (same idea as the official Steam Audio **Unity** spatializer’s `applyVolumeRamp` on mix levels), which reduces clicks when automating or toggling these values. Parametric/hybrid reflections encode `reflections_mix_level` in the ramped dry feed into the reflection effect; convolution still ramps the combined gain on the mixer feed.

### Hybrid Reverb

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `reflections_eq_low` | float | 1.0 | Per-source EQ multiplier for low band. 1.0 = no change. Only when runtime reflection_type is Hybrid. |
| `reflections_eq_mid` | float | 1.0 | Per-source EQ multiplier for mid band. |
| `reflections_eq_high` | float | 1.0 | Per-source EQ multiplier for high band. |
| `reflections_delay` | int | -1 | Samples before parametric part starts. -1 = use simulation value. |

### Spatialization

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `perspective_correction_override` | int | -1 | Per-source perspective correction. **Use Global (-1)** = follow RuntimeConfig. **Disabled (0)** = off. **Enabled (1)** = force on for this source. |
| `perspective_factor` | float | 1.0 | Factor for on-screen position mapping (0.5–2.0). 1.0 = calibrated for 30–32 inch monitor. Used when Enabled; ignored when Use Global. |

### Methods

| Method | Description |
|--------|-------------|
| `create_default()` | Creates default player config for sources without one assigned. |

---

## Usage Tips

- Use `player_config` = null for simple 3D sources that don't need occlusion/reverb.
- Set runtime defaults on `ResonanceRuntimeConfig` and use **Use Global** on players when possible. Enable find-alternate-paths only when needed (heavy CPU).
- Save ResonancePlayerConfig as .tres to reuse across multiple sources (e.g. "footsteps.tres", "gunfire.tres").

## Override propagation latency

Per-player overrides (`occlusion_method_override`, `reverb_transmission_amount_override`, NodePaths for pathing probe volume, `current_baked_source`, etc.) are read from a config cache on the player and refreshed every `kConfigCacheRefreshInterval` (15 frames at 60 FPS, ~250 ms). Changes you make to a `ResonancePlayerConfig` resource therefore become audible within a few hundred milliseconds, not on the next mix block. If you need a sub-frame switch, replace the `player_config` Ref outright (assignment forces a fresh cache fill on the next mix). Globals (`reverb_transmission_amount`, `apply_distance_curve_to_reflections`, `apply_occlusion_to_baked_reflections`) are always read live from `ResonanceServer` and have no cache delay.
