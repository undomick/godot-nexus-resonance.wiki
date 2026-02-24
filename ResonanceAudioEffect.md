# ResonanceAudioEffect

ResonanceAudioEffect is an [AudioEffect](https://docs.godotengine.org/en/stable/classes/class_audioeffect.html) that processes the reverb bus. It is added automatically to the **ResonanceReverb** bus when the plugin initializes.

## Auto-Configuration

The plugin (`plugin.gd`) sets up the bus and effect in `_setup_audio_bus()`:

- Creates the **ResonanceReverb** bus if it does not exist.
- Adds a ResonanceAudioEffect instance to the bus.
- Ensures the bus sends to Master (critical for convolution reverb to reach speakers).

No manual configuration is typically needed.

## Reflection Type Behavior

- **Convolution (0)** – The effect reads from the Steam Audio reflection mixer. Reverb reaches the bus via the mixer.
- **Parametric (1) / Hybrid (2)** – Reverb is applied per-source in ResonancePlayer (`process_mix_direct`). No mixer output; the bus effect has nothing to process.

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `gain_db` | float | Volume correction in dB for the reverb bus. 0 = unity. |

## See Also

- [Audio-Buffer-and-Latency](Audio-Buffer-and-Latency.md)
