# ResonanceListener

## Overview

**ResonanceListener** is the audio listener for Nexus Resonance. It reports listener position and orientation to ResonanceServer each frame. Attach it as a child of a **Camera3D** to drive listener position and orientation.

---

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `listener_valid` | bool | true | When true, path validation runs. When false, pathing is skipped entirely (saves CPU). On Windows, pathing is also crash-protected when listener is unreachable—ghost games work without changing this. Set to false only when you explicitly want to disable pathing (e.g. debug camera in geometry) to save CPU. |

---

## Listener Position

- ResonanceListener reports its global transform to ResonanceServer each frame.
- Position: `global_position`
- Forward: negative Z-axis of the node
- Up: Y-axis of the node

When attached to a Camera3D (as child), the listener follows the camera automatically.

---

## Fallback When No ResonanceListener

If no ResonanceListener is in the scene, **ResonanceRuntime** uses the active viewport Camera3D as fallback:

- Position: `camera.global_position`
- Forward: `-camera.global_transform.basis.z`
- Up: `camera.global_transform.basis.y`

---

## Debug Visualization

- **Debug Reflections**: When ResonanceRuntimeConfig has `realtime_rays` > 0 and `debug_reflections` = true, reflection rays are visualized from the listener origin. Requires ResonanceListener in scene.
- **Debug Pathing**: When `debug_pathing` is enabled, pathing rays (source-to-listener paths) are visualized. Requires pathing_enabled and baked pathing.

---

## Usage Tips

- **Typical setup**: Add ResonanceListener as child of your main Camera3D.
- **Multiple cameras**: Use one ResonanceListener per camera; only the one in the active viewport path is used (via ResonanceRuntime fallback or explicit listener registration).
- **Ghost / noclip games**: On Windows, pathing is protected by an SEH safety net. If the listener flies through walls, crashes are caught and pathing skips that frame. No need to set `listener_valid` = false for such games.
- **Debug camera in geometry**: Set `listener_valid` = false to save CPU when the listener is inside solid geometry and pathing would be invalid.
