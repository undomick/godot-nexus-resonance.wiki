# ResonanceAudioEffect

ResonanceAudioEffect is an [AudioEffect](https://docs.godotengine.org/en/stable/classes/class_audioeffect.html) that processes the reverb bus. It is added automatically to the configured reverb bus when the plugin initializes (editor) or when ResonanceRuntime starts (runtime).

## Auto-Configuration

The plugin and ResonanceRuntime set up the bus and effect:

- Creates the reverb bus if it does not exist (name configurable; send target = `bus`).
- Adds a ResonanceAudioEffect instance to the bus.
- Sends reverb output to `bus` (same as Direct+Pathing).

**Configurable via**:
- **Project Settings**: `audio/nexus_resonance/reverb_bus_name` (editor default).
- **ResonanceRuntimeConfig**: `reverb_bus_name` (per-scene override; empty = use Project Settings default).

No manual configuration is typically needed; default remains "ResonanceReverb" and sends to `bus` (default Master).

## Reflection Type Behavior

- **Convolution (0)** – The effect reads from the Steam Audio reflection mixer. Reverb reaches the bus via the mixer.
- **Parametric (1) / Hybrid (2)** – Reverb is applied per-source in ResonancePlayer (`process_mix_direct`). No mixer output; the bus effect has nothing to process.

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `gain_db` | float | Volume correction in dB for the reverb bus. 0 = unity. |

## See Also

- [Audio-Buffer-and-Latency](Audio-Buffer-and-Latency.md)
