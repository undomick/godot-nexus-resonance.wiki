# Probe / Runtime Compatibility

Baked probe data must match the runtime configuration. Incompatible combinations are rejected to avoid corrupted audio output.

## Reflection Type Compatibility

| baked_reflection_type | runtime reflection_type | Compatible? |
|-----------------------|--------------------------|-------------|
| 0 (Convolution)       | 0 or 2                   | Yes         |
| 1 (Parametric)        | 1 or 2                   | Yes         |
| 2 (Hybrid)            | 0, 1, or 2               | Yes         |
| -1 (Legacy, both)     | 0, 1, or 2               | Yes         |

- **Convolution (0)** – Full impulse response. Highest quality, most CPU.
- **Parametric (1)** – Fast, approximate reverb.
- **Hybrid (2)** – Convolution for early reflections, parametric for tail.

## Pathing Compatibility

When `pathing_enabled` is true in **ResonanceRuntimeConfig**, probe data must have pathing baked (`pathing_params_hash > 0`).

- Enable **Pathing** in the volume's bake_config.
- Run **Bake Pathing** before or with Bake Probes.

If pathing is enabled at runtime but probes have no pathing data, you will see:

- `"Pathing is enabled but probe data has no pathing baked"`
- `"Pathing enabled but no pathing data. Bake Pathing separately after Bake Probes"`

**Solution:** Disable pathing in ResonanceRuntimeConfig, or re-bake with Pathing enabled in bake_config.

## See Also

- [Bake-Workflow](Bake-Workflow.md)
