# ResonanceMaterial Presets

Nexus Resonance provides 16 acoustic material presets based on Steam Audio / Valve reference values. Each preset defines absorption, scattering, and transmission per frequency band for realistic spatial audio simulation.

**Location:** `addons/nexus_resonance/materials/`

---

## Presets

| Preset | File | Description |
|--------|------|-------------|
| **Concrete** | `concrete.tres` | Hard, reflective surface. Low absorption across all frequencies. Typical for floors, walls, foundations. |
| **Wood** | `wood.tres` | Moderate absorption, slightly higher at low frequencies. Natural warmth for floors, furniture, paneling. |
| **Metal** | `metal.tres` | Highly reflective, low absorption. Strong low-frequency transmission. Use for metal structures, railings, machinery. |
| **Glass** | `glass.tres` | Reflective with notable transmission (sound passes through). Low scattering. Windows, glass partitions. |
| **Brick** | `brick.tres` | Porous, reflective surface. Higher low-frequency transmission. Exterior walls, chimneys. |
| **Drywall** | `drywall.tres` | Moderate absorption. Common interior partition material. |
| **Plaster** | `plaster.tres` | Similar to drywall. Interior walls, ceilings. |
| **Carpet** | `carpet.tres` | High absorption, especially mid and high frequencies. Soft floor covering, reduces reverberation. |
| **Fabric** | `fabric.tres` | Absorptive material. Curtains, upholstery, acoustic panels. |
| **Rubber** | `rubber.tres` | Absorptive, dampens reflections. Gaskets, flooring, insulation. |
| **Plastic** | `plastic.tres` | Moderate absorption and transmission. Furniture, fixtures, enclosures. |
| **Ceramic** | `ceramic.tres` | Hard, reflective. Tiles, sinks, bathroom surfaces. |
| **Marble Tile** | `marble_tile.tres` | Hard, reflective surface. Floors, countertops. |
| **Acoustic Ceiling Tile** | `acoustic_ceiling_tile.tres` | Designed for absorption. High mid/high absorption, high scattering. Drop ceilings, acoustic panels. |
| **Gravel/Sand** | `gravel_sand.tres` | Porous, absorptive. Outdoor surfaces, ground cover. |
| **Water** | `water.tres` | Minimal absorption, reflective surface. Pools, water bodies. |

---

## Usage

Assign a preset to any `ResonanceGeometry` node via its material property. Drag a `.tres` file from the materials folder into the inspector, or create a new `ResonanceMaterial` resource and adjust values manually.

**Properties:**
- **absorption_low/mid/high** – Absorption per frequency band (0 = none, 1 = full)
- **scattering** – Surface roughness (0 = mirror-like, 1 = diffuse)
- **transmission_low/mid/high** – Sound passing through (0 = blocked, 1 = full)
