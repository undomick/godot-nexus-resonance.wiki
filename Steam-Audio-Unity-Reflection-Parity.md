# Steam Audio Unity reflection parity (Nexus Resonance)

Reference implementation: `references/steam-audio-4.8.1/unity/src/native/spatialize_effect.cpp` (`process()`), per [`.cursor/agents/steam-audio-unity.md`](../.cursor/agents/steam-audio-unity.md).

## Parity matrix (audio thread)

| Step | Unity (`spatialize_effect.cpp`) | Nexus (`ResonanceStreamPlayback::_process_steam_audio_block`) |
|------|--------------------------------|---------------------------------------------------------------|
| Direct physics | `iplDirectEffectApply(&inBuffer → &directBuffer)` with distance, air, directivity, occlusion, transmission | `direct_processor.process(sa_in_buffer → sa_direct_out_buffer, …)` same coefficients |
| Reflection input tap | Mono downmix from **`inBuffer`** (dry, pre-direct-effect) | Mono downmix from **`sa_in_buffer`** (same role) |
| Pre-`iplReflectionEffectApply` gain | `applyVolumeRamp(prevReflectionsMixLevel, reflectionsMixLevel, mono)` only | `ResonanceReflectionProcessor::process_mix` / `process_mix_direct`: ramp / encode `reflections_mix_level` on mono |
| Convolution mixer feed gain | No `reverb_pathing_attenuation`, no extra air or reverb max-distance on this tap | **`reflections_mix_level` × owner linear volume** (`conv_reverb_gain`) |
| Parametric wet to bus / mix | Reflection effect output mixed without an extra distance/air scalar in the native snippet | Wet multiplier **`refl_wet_output_gain = 1.0f`** after Apply (mix already on input) |
| Pathing input tap | Downmix from **`inBuffer`**, ramp `pathingMixLevel`, `iplPathEffectApply` | `path_processor.process(sa_in_buffer, …)` — unchanged; still no `reverb_pathing_attenuation` on stereo wet |

## Git archaeology

This workspace snapshot had **no `.git` directory**, so history was not traced here. Use `git log -S'reverb_pathing_attenuation' -- src/resonance_player.cpp` (or blame around the old reflection gain block) in a full clone to correlate with older CHANGELOG entries (e.g. “Reflections despite occlusion”).

## Related docs

- Unity Mixer Return (indirect bus): `references/steamaudio_unity/doc/mixer-return.html`
- Steam Audio Source (inspector text): `references/steamaudio_unity/doc/source.html`
