# ResonanceRuntime and ResonanceRuntimeConfig

## Overview

**ResonanceRuntime** is the scene configuration node for Nexus Resonance. It initializes and drives the audio engine, handles ResonanceServer init, listener fallback when no ResonanceListener is present, reverb bus activator, pathing/reflection debug visualization, and notifies probe volumes when config changes.

**ResonanceRuntimeConfig** is the runtime configuration resource. Create or link it in the ResonanceRuntime node. Structure aligned with Steam Audio Settings for compatibility.

---

## ResonanceRuntime (Node)

Add via **Add Child Node** → **ResonanceRuntime** (global GDScript class `class_name ResonanceRuntime` on `resonance_runtime.gd`, extends `Node`; not a GDExtension type). Assign a ResonanceRuntimeConfig resource (create new or link existing) for runtime settings.

**Inspector documentation:** With the global class, the node type is **ResonanceRuntime** and help targets the addon class docs. Older scenes that used only a native GDExtension shell without the script should **Change Type…** → **ResonanceRuntime** or add the script from `addons/nexus_resonance/scripts/resonance_runtime.gd`.

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `runtime` | ResonanceRuntimeConfig | auto-created | Runtime configuration resource. Create or link .tres. Auto-created default if empty. |
| `enable_debug` | bool | false | When off, debug/performance/player overlay keys do nothing (release builds). |
| `debug_overlay_toggle_key` | Key | F1 | Toggle debug overlay (server status, log, etc.). |
| `performance_overlay_toggle_key` | Key | F2 | Toggle performance overlay (FPS, frame time). |
| `player_overlay_toggle_key` | Key | F3 | Toggle source/occlusion + reflection ray visualization. |

### Methods

| Method | Description |
|--------|-------------|
| `get_config_dict()` | Returns config dict for init_audio_engine. Merges runtime config with `debug_occlusion` (player ray overlay on/off). |

### Listener Updates

- When no **ResonanceListener** is in the scene, ResonanceRuntime uses the active Camera3D as fallback: position, forward (-Z), up (Y).
- ResonanceServer is ticked each frame; listener position is updated from camera or ResonanceListener.

### Usage Tips

- Place one ResonanceRuntime per scene (typically as child of root or main game node).
- Changes to `runtime` at runtime may require a game restart to take effect.
- Debug overlay is toggled at runtime with **debug_overlay_toggle_key** when **enable_debug** is true.

---

## ResonanceRuntimeConfig (Resource)

Create or link in ResonanceRuntime node. Structure aligned with Steam Audio Settings.

### Signals

| Signal | Parameters | Description |
|--------|------------|-------------|
| `reflection_type_changed` | `new_type: int` | Emitted when reflection_type changes. |
| `pathing_enabled_changed` | `enabled: bool` | Emitted when pathing_enabled changes. |

### Output & Routing

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `bus` | StringName | Master | Default Godot bus for Direct + Pathing when a player uses **Use Global** for its output bus. Empty = Master. |
| `reverb_bus_name` | StringName | ResonanceReverb | Bus that hosts `ResonanceAudioEffect` (convolution / TAN wet path) and the activator. Empty = ResonanceReverb. Godot send for this bus follows `bus` (same as Direct + Pathing). |

### HRTF Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `perspective_correction_enabled` | bool | false | Enable perspective correction for spatialized sound in third-person. |
| `perspective_correction_factor` | float | 1.0 | Perspective correction factor (0.5–2.0). 1.0 = calibrated for 30–32 inch desktop monitor. |
| `reverb_binaural` | bool | true | Apply binaural rendering to reverb for headphone playback. |
| `use_virtual_surround` | bool | false | Use virtual surround instead of HRTF. Simpler, less accurate. |
| `hrtf_volume_db` | float | 0.0 | HRTF gain (dB) for embedded default HRTF; with SOFA, added to each asset's `volume_db`. |
| `hrtf_normalization_type` | int | 0 | None (0) or RMS (1) for embedded default HRTF only; SOFA entries use per-asset `norm_type`. |
| `hrtf_sofa_assets` | Array[ResonanceSOFAAsset] | [] | SOFA library. Empty = default embedded HRTF. |
| `hrtf_sofa_selected_index` | int | 0 | Active index in `hrtf_sofa_assets`. |
| `hrtf_interpolation_bilinear` | bool | false | Bilinear HRTF interpolation. Smoother than nearest, slightly more CPU. |

### Ray Tracer Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `audio_frame_size` | int | 0 (Auto) | Steam Audio block size. **Auto** = from Project Settings `audio/driver/output_latency`. Manual: 256 / 512 / 1024 / 2048. |
| `ambisonic_order` | int | 1 | Ambisonic order for reverb encoding. 1st/2nd/3rd Order. Higher = more spatial detail, more CPU. |
| `simulation_cpu_cores_percent` | float | 0.15 | Fraction of CPU cores for Steam Audio simulation threads (0–1). Higher = more parallelism for reflections/pathing, more CPU (Unity: CPU %). |
| `max_reverb_duration` | float | 2.0 | Max reverb tail duration in seconds. Longer tails need more memory and CPU. |
| `scene_type` | int | 1 | **Default (0)** = Steam Audio built-in ray tracer; runs on all supported platforms (including Android). **Embree (1)** = faster CPU tracer on Windows, Linux, macOS; on Android/iOS Embree is unavailable and the engine falls back to Default (see startup log). **Radeon Rays (2)** = OpenCL GPU/CPU path; intended for Windows 64-bit. See [Platforms and ray tracer](#platforms-and-ray-tracer-steam-audio--unity). |

### Occlusion Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `occlusion_type` | int | 1 | **Raycast (0)** = binary hit test. **Volumetric (1)** = fractional occlusion from samples (`numOcclusionSamples` on each source). Affects occlusion only, not how transmission coefficients are split into frequency bands. |

### Real-time Reflections Settings

Inspector groups **Reflections** and **Advanced** (for `scene_type`, OpenCL, and several realtime tuning fields).

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `realtime_rays` | int | 0 | **0** = no realtime ray simulation (baked reverb/reflections only). **64–8192** = realtime rays (Steam Audio Unity: **Real Time Rays**). Uses the active `scene_type`; on mobile, Embree/Radeon Rays are unavailable and the native layer uses the **Default** built-in tracer. |
| `realtime_bounces` | int | 4 | Realtime reflection bounces per ray (1–64). |
| `realtime_simulation_duration` | float | 2.0 | Reverb tail length (seconds) for realtime simulation. |
| `opencl_device_type` | int | 0 | OpenCL device when `scene_type` is **Radeon Rays** or when `reflection_type` is **TrueAudio Next**: GPU (0), CPU (1), Any (2). |
| `opencl_device_index` | int | 0 | OpenCL device index (0 = first matching device). |
| `realtime_irradiance_min_distance` | float | 0.1 | Min distance for irradiance sampling. Lower = finer detail at close range. Only when Realtime Rays > 0. |
| `realtime_num_diffuse_samples` | int | 32 | Diffuse samples per reflection point (8–64). Higher = smoother reverb, more CPU. |

### Baked Reverb Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `reverb_influence_radius` | float | 10000.0 | Baked reverb influence radius in meters. Probes beyond this do not affect listener. |
| `reverb_max_distance` | float | 0.0 | Max reverb distance (0 = unlimited). Attenuates reverb beyond this. |

### Baked Pathing Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `pathing_enabled` | bool | false | Enable pathing (multi-path sound propagation). Requires baked pathing in Probe Volumes. |
| `pathing_normalize_eq` | bool | true | Normalize EQ on path effect output. Prevents pathing from sounding too bright. |
| `pathing_num_vis_samples` | int | 4 | Runtime Steam Audio `numVisSamples` (1–16). Lower = less CPU; bake density is `bake_pathing_num_samples` on the bake config. |
| `path_validation_enabled` | bool | true | Default path validation when a `ResonancePlayerConfig` uses **Use Global** for `path_validation_override`. |
| `find_alternate_paths` | bool | false | Default find-alternate-paths when a player uses **Use Global** for `find_alternate_paths_override` (only if validation is on for that source). |

### Simulation Update Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `simulation_update_interval` | float | 0.1 | Direct runs every tick; Reflections+Pathing only when this many seconds elapsed. 0 = every tick (smoother pathing, more CPU). |

### Reflection Effect Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `reflection_type` | int | 0 | **Convolution (0)** = full IR. **Parametric (1)** = fast. **Hybrid (2)** = balanced. **TrueAudio Next (3)** = AMD GPU only. |

### Hybrid Reverb Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `hybrid_reverb_transition_time` | float | 1.0 | Length (seconds) of IR used for convolution before parametric tail. Only when reflection_type is Hybrid. |
| `hybrid_reverb_overlap_percent` | int | 25 | Overlap percent (0–100) for crossfade between convolution and parametric parts. |

### Reverb Output

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `reverb_transmission_amount` | float | 1.0 | How much transmission damps reverb (0–1). 0 = no damping. 1 = full damping (reverb scaled by wall transparency). Only consulted for **Baked Reverb** paths when `apply_occlusion_to_baked_reflections` is enabled; realtime and STATICSOURCE/STATICLISTENER already encode source→listener occlusion in their IRs. |
| `apply_occlusion_to_baked_reflections` | bool | false | **Opt-in.** When on, Baked Reverb sources scale their wet reflection input by the direct-path `occlusion × transmission` factor. Off by default because direct-line occlusion cannot distinguish "source around a corner in the same open room" (realtime convolution stays loud) from "source truly sealed away", so turning it on silences legitimate around-corner reverb. Prefer per-source `reflections_type = Realtime` or the STATICSOURCE bake workflow for correct outdoor-to-indoor reflections. No effect on realtime, STATICSOURCE or STATICLISTENER paths. See [Baked Reflections and Outdoor Sources](../docs/baked-reflections-and-outdoor-sources.md). |

### Physics

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `transmission_type` | int | 1 | **FreqIndependent (0)** / **FreqDependent (1)** = Steam Audio `IPLTransmissionType` on the **direct effect** (one blended transmission coefficient vs low/mid/high). Does not implement “softer” edges between materials or a volumetric transmission model. See [Transmission vs occlusion (Steam Audio)](#transmission-vs-occlusion-steam-audio). |

### Debug

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `debug_reflections` | bool | false | Visualize reflection rays (listener origin) when Realtime Rays > 0. Requires ResonanceListener in scene. |
| `debug_pathing` | bool | false | Visualize pathing rays (source-to-listener paths). Requires pathing_enabled and baked pathing. |
| `context_validation` | bool | false | Enable Steam Audio context validation (extra API checks). Use for debugging. Reduces performance. |
| `context_simd_level` | int | -1 | SIMD level cap: -1=default (AVX512), 0=AVX512, 1=AVX2, 2=AVX, 3=SSE4, 4=SSE2. Lower = more CPU compatible. |

### Methods

| Method | Description |
|--------|-------------|
| `get_effective_realtime_rays(realtime_rays: int, os_name: String)` | Returns `realtime_rays` unchanged on all platforms. `os_name` is reserved for future per-OS caps; call with `OS.get_name()` when used. |
| `get_config()` | Returns config dictionary for init_audio_engine. Includes sample_rate from AudioServer. |
| `create_default()` | Creates a default runtime config for editor/fallback when no ResonanceRuntime in scene. |

---

## Transmission vs occlusion (Steam Audio)

Occlusion in Steam Audio can be **Raycast** or **Volumetric** (`occlusionType`, `occlusionRadius`, `numOcclusionSamples` in simulation inputs). That is separate from transmission handling.

For **transmission**, the public Phonon API exposes, in simulation, essentially **`numTransmissionRays`** (path depth / max surfaces along the path). There is **no** engine switch analogous to volumetric occlusion for “volumetric transmission.” Nexus Resonance maps **FreqIndependent / FreqDependent** to `IPLTransmissionType` on the **direct processor** only (how the three transmission coefficients are combined vs applied per band)—not to boundary smoothing or a second simulation mode.

If a future Nexus setting were named **Raycast / Volumetric** for transmission, it would be a **Nexus-layer** concept: Steam Audio does not provide a matching `IPLSimulationInputs` flag today, so **Volumetric** would not mean “native Steam Audio volumetric transmission” until implemented (or documented) explicitly.

---

## Baked vs Realtime Reflections

- **Baked**: Probes are baked in the editor; reverb is sampled at runtime. Requires ResonanceProbeVolume. No ongoing realtime raytracing cost.
- **Realtime**: Set `realtime_rays` to a non-zero preset (64–8192). Reflections/reverb simulation then traces rays each update according to `simulation_update_interval` and related throttles. The **ray tracing backend** is `scene_type`: **Default** works everywhere; **Embree** and **Radeon Rays** are desktop-oriented (see matrix below). If Embree or OpenCL init fails, Nexus Resonance falls back to the built-in Default tracer (warning in output).

**Breaking note (behavior vs older releases):** On Android, `realtime_rays` > 0 is no longer forced to 0 in GDScript. Projects that relied on that implicit clamp will now run realtime simulation on device unless you set `realtime_rays` to **Baked Only (0)** or use baked probes. For mobile, prefer lower ray counts, throttles, or baking—see [Export](Export#android).

---

## Platforms and ray tracer (Steam Audio / Unity)

Aligned with Steam Audio / Unity **Scene Type** documentation: **Default** runs on all platforms that Steam Audio supports; **Embree** only on Windows, Linux, macOS (x86); **Radeon Rays** only on Windows 64-bit in practice.

| Platform | Default (built-in Phonon) | Embree | Radeon Rays | Config `realtime_rays` |
|----------|---------------------------|--------|-------------|-------------------------|
| Windows / Linux / macOS | Yes | Yes (if selected and available) | Yes on Win64 (if selected and OpenCL works) | As set in ResonanceRuntimeConfig |
| Android | Yes (typical path for realtime rays) | No (init fails → fallback to Default) | No | As set (no GDScript clamp) |
| iOS | Yes | No (same Embree limitation as Steam Audio) | No | As set |

On Android/iOS, setting `scene_type` to **Embree** still attempts init; when it fails, you get a warning and **Default** is used—setting **Default (0)** explicitly avoids the failed init attempt.

**TrueAudio Next** (`reflection_type` = TAN) requires AMD GPU + OpenCL and is not a mobile target.

### Advanced evaluation: `iplOpenCLDeviceCreateFromExisting` and Linux GPU

Steam Audio exposes `iplOpenCLDeviceCreateFromExisting(context, convolutionQueue, irUpdateQueue, device)` so the host can supply existing OpenCL command queues instead of using `iplOpenCLDeviceListCreate` / `iplOpenCLDeviceCreate`. Nexus Resonance does **not** call this API: Godot does not expose OpenCL queues to GDExtension, and wiring raw `cl_command_queue` handles from another engine module would require a dedicated bridge and clear ownership/lifetime rules.

**Linux GPU (Radeon Rays / OpenCL off Windows x64):** Official Steam Audio / Unity guidance treats Radeon Rays as Windows 64-bit–oriented. The Nexus layer intentionally avoids OpenCL device setup on non-Windows hosts when Radeon Rays or TAN is requested (`resonance_steam_audio_context.cpp`) and falls back to Default tracing / Convolution to limit driver instability. Turning on Linux OpenCL for Radeon Rays would be an **explicit opt-in experiment** (narrow or remove the OS guard, then validate baking, realtime sim, and failure modes on AMDGPU/ROCm and other stacks)—not a default change until that matrix is covered.

---

## Pathing

- Requires `pathing_enabled` in ResonanceRuntimeConfig.
- Requires baked pathing data in Probe Volumes (Bake Pathing in toolbar).
- Pathing visibility params (bake_pathing_vis_range, bake_pathing_radius, bake_pathing_threshold) come from ResonanceBakeConfig on the first Probe Volume in the scene.
- `pathing_num_vis_samples` controls runtime Steam Audio `numVisSamples` (1–16); it is independent of `bake_pathing_num_samples` used when baking probes.
