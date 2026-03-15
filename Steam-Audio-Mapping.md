# Steam Audio Mapping

This page maps Steam Audio (Phonon) concepts to their Nexus Resonance equivalents. Useful when coming from Unity/FMOD Steam Audio or when reading Steam Audio documentation.

---

## Concept Mapping

| Steam Audio | Nexus Resonance |
|-------------|-----------------|
| Probe Batch | ResonanceProbeVolume |
| Baked Probe Data | ResonanceProbeData (.tres) |
| Static Scene Export | ResonanceStaticScene, Project → Tools → Nexus Resonance → Export Active Scene |
| Dynamic Object | ResonanceDynamicGeometry |
| SOFA HRTF | ResonanceSOFAAsset, .sofa import via EditorImportPlugin |
| Reverb Effect | ResonanceAudioEffect (AudioServer bus) |

---

## Bake Pipeline Order

Steam Audio bakes in a fixed order. Nexus Resonance follows this:

1. **Reflections** - Required first. Samples reverb at probe positions.
2. **Pathing** - Optional. Multi-path sound propagation. Run after reflections.
3. **Static Source / Static Listener** - Optional. For fixed sources or listener positions.

See [Bake-Workflow](Bake-Workflow.md) for details.

---

## See Also

- [Bake-Workflow](Bake-Workflow.md)
- [ResonanceProbeVolume-and-BakeConfig](ResonanceProbeVolume-and-BakeConfig.md)
- [ResonanceStaticGeometry-and-ResonanceDynamicGeometry](ResonanceStaticGeometry-and-ResonanceDynamicGeometry.md)
