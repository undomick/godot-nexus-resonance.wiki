# Nexus Resonance

**Steam Audio integration for Godot 4:** physics-based occlusion, reverb, and pathing.

Nexus Resonance brings professional spatial audio to your Godot projects. It is built on [Steam Audio](https://github.com/ValveSoftware/steam-audio) (Phonon) technology and provides realistic sound propagation, reflections, and occlusion directly in the Godot editor.

---

## Main Features

### Physics-Based Occlusion

Sound sources are occluded by geometry in real time. Walls, doors, and obstacles block or attenuate audio based on their acoustic properties. No manual setup of occlusion zones-geometry with assigned materials defines the acoustic environment automatically.

### Reverb & Reflections

Reverb is sampled at probe positions within your scene. Baked reflection data captures how sound bounces off walls, floors, and ceilings. Choose between convolution (highest quality), parametric (lightweight), or hybrid modes to balance quality and performance.

### Pathing

Multi-path sound propagation around obstacles. When pathing is baked, sound can reach the listener via multiple routes (e.g., through doorways, around corners). Ideal for complex environments where direct line-of-sight is often blocked.

---

## Based on Steam Audio

Nexus Resonance uses **Steam Audio** (Phonon) by Valve. The GDExtension bundles the Steam Audio library, so no separate SDK installation is required for end users. The plugin structure is aligned with Steam Audio Settings for compatibility and familiarity.

---

## Documentation

- [Getting Started](Getting-Started) - Minimal scene setup with occlusion, reverb, and spatial audio
- [Installation](Installation) - How to install and activate the plugin
- [Export](Export) - Windows DLL copy, **Android** libraries and realtime-ray checklist
- [Bake Workflow](Bake-Workflow) - Bake order (Reflections → Pathing → Static Source/Listener)
- [Editor Tools](Editor-Tools) - Project → Tools → Nexus Resonance menu and inspector controls
- [Probe Volume & BakeConfig](ResonanceProbeVolume-and-BakeConfig) - Probe placement and bake parameters
- [Steam Audio Mapping](Steam-Audio-Mapping) - Glossary mapping Steam Audio concepts to Nexus Resonance

---

## Acknowledgements

- **[Steam Audio](https://github.com/ValveSoftware/steam-audio)** (Valve) - Apache License 2.0 - Physics-based audio engine
- **[godot-cpp](https://github.com/godotengine/godot-cpp)** - MIT License - Godot C++ bindings for GDExtension

---

## License

Nexus Resonance is released under the **MIT License**. See `LICENSE` in the repository root.
