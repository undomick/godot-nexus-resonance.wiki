# ResonanceMaterial

## Overview

**ResonanceMaterial** is the acoustic material for Steam Audio. Used by ResonanceGeometry to define how surfaces reflect, absorb, and transmit sound. Controls absorption, scattering, and transmission per frequency band.

---

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `absorption_low` | float | 0.1 | Low frequency absorption (up to 800 Hz). 0 = none, 1 = full absorption. |
| `absorption_mid` | float | 0.2 | Mid frequency absorption (800 Hz to 8 kHz). 0 = none, 1 = full absorption. |
| `absorption_high` | float | 0.3 | High frequency absorption (8 kHz and above). 0 = none, 1 = full absorption. |
| `scattering` | float | 0.05 | Surface roughness for reflections. 0 = mirror-like, 1 = diffuse. |
| `transmission_low` | float | 0.01 | Low frequency transmission (up to 800 Hz). How much sound passes through. 0 = blocked, 1 = full. |
| `transmission_mid` | float | 0.01 | Mid frequency transmission (800 Hz to 8 kHz). How much sound passes through. 0 = blocked, 1 = full. |
| `transmission_high` | float | 0.01 | High frequency transmission (8 kHz and above). How much sound passes through. 0 = blocked, 1 = full. |
| `transmission` | float | 0.01 | Convenience setter: sets low/mid/high transmission to the same value. For per-band control use transmission_low/mid/high. |

---

## Absorption

- **Low**: Up to 800 Hz. Higher values = more absorption of bass.
- **Mid**: 800 Hz to 8 kHz. Speech and most instruments.
- **High**: 8 kHz and above. Brightness, air.

---

## Scattering

- **0**: Mirror-like reflections (specular).
- **1**: Diffuse reflections (rough surfaces).
- Typical values: 0.05–0.3 for most materials.

---

## Transmission

- How much sound passes through the surface (e.g. through walls, glass).
- **0**: Fully blocked.
- **1**: Full transmission.
- Thin walls (e.g. glass, drywall) typically have higher transmission than thick walls (concrete).

---

## Presets

Presets in `addons/nexus_resonance/materials/` are aligned with Steam Audio/Valve reference presets from phonon.h. Standard variants (approx. 30 cm thickness):

| Preset Name | Typical Use |
|-------------|-------------|
| `acoustic_ceiling_tile` | Ceiling tiles |
| `brick` | Brick walls |
| `carpet` | Carpet flooring |
| `ceramic` | Ceramic tiles |
| `concrete` | Concrete walls, floors |
| `drywall` | Drywall |
| `fabric` | Fabric, curtains |
| `glass` | Glass windows |
| `gravel_sand` | Gravel, sand |
| `marble_tile` | Marble tiles |
| `metal` | Metal surfaces |
| `plaster` | Plaster walls |
| `plastic` | Plastic surfaces |
| `rubber` | Rubber surfaces |
| `water` | Water surfaces |
| `wood` | Wood |

Thin variants (5–10 cm): same names with `_thin` suffix, higher transmission. Create custom .tres files if needed.

---

## Usage Tips

- Assign a ResonanceMaterial to each ResonanceGeometry node via the `material` property.
- Use presets from `addons/nexus_resonance/materials/` for common materials.
- Save custom materials as .tres for reuse across scenes.
- Higher transmission = more sound passes through (e.g. glass, thin walls). Use with `reverb_transmission_amount` in ResonanceRuntimeConfig to control how much transmission damps reverb.
