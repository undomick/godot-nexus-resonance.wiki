# ResonanceStaticGeometry and ResonanceDynamicGeometry

## Overview

Both inherit from **ResonanceGeometry**, which exposes mesh triangles to Steam Audio for occlusion, transmission, and reverb. Normally must be a direct child of a MeshInstance3D. When `geometry_override` is set, a MeshInstance3D parent is not required-a child of any Node3D suffices.

- **ResonanceStaticGeometry**: For walls, floors, ceilings, and other non-moving objects. Included in baked static scene export.
- **ResonanceDynamicGeometry**: For doors, moving platforms, and other animated objects. Excluded from static scene export; mesh exported separately.

---

## ResonanceGeometry (Base Class)

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `material` | ResonanceMaterial | Acoustic material for this surface. Controls absorption (low/mid/high), scattering, and transmission. Use presets from addons/nexus_resonance/materials/ (e.g. concrete, glass, wood). |
| `mesh_asset` | ResonanceGeometryAsset | Pre-exported mesh data for dynamic geometry. When set and dynamic=true, loads via iplStaticMeshLoad for better stability and faster runtime. Assigned automatically when using Export Dynamic Mesh. |
| `geometry_override` | Mesh | Optional simplified mesh for Steam Audio. When set, used instead of the parent MeshInstance3D's mesh for export and runtime. Use e.g. BoxMesh for complex geometry to reduce polygon count. When geometry_override is set, a MeshInstance3D parent is not required-the node can be a child of any Node3D. **Nexus Importer** saves override meshes as sidecar `.res` files next to the glTF: identical `Mesh` resources share one file; different meshes that share a node basename use a stable `_m` plus hex suffix (see `addons/nexus_importer/README.md`). |
| `show_geometry_override_in_viewport` | bool | When true and geometry_override is set, shows the override mesh as a semi-transparent green overlay in the editor viewport. Disable to reduce clutter. |
| `dynamic` | bool | When true, geometry is updated for moving/rotating objects. Enable path validation (runtime defaults or per-source) when using dynamic geometry that can block baked paths. |

### Methods

| Method | Description |
|--------|-------------|
| `export_dynamic_mesh_to_asset(p_path: String)` | Export mesh (parent MeshInstance3D or geometry_override if set) to a ResonanceGeometryAsset file. Works in Editor without running the scene. Saves to p_path (.tres) and assigns mesh_asset. Requires a Node3D parent; MeshInstance3D is only needed when geometry_override is unset. |

---

## ResonanceStaticGeometry

### Description

Static acoustic geometry for walls, floors, and other non-moving objects.

- Included in the baked static scene export (**Project → Tools → Nexus Resonance → Export Active Scene**).
- At runtime, the static scene is loaded from ResonanceStaticScene; individual static geometry nodes do not add themselves when a valid asset is present.
- Use for walls, floors, ceilings, and other objects that never move.

### Export Behavior

- Static geometry is collected when using **Export Active Scene**.
- The merged static mesh is stored in ResonanceStaticScene.static_scene_asset.
- Geometry under a **nested** `ResonanceStaticScene` that already has a valid `static_scene_asset` is **not** merged into the parent export (see [ResonanceStaticScene](ResonanceStaticScene.md) — nested boundaries). Until that sub-scene is exported, its static geometry is still merged and the editor may warn.
- All collected `ResonanceStaticGeometry` contributes to the merge used when baking probes for the exported level asset.

---

## ResonanceDynamicGeometry

### Description

Dynamic acoustic geometry for doors, moving platforms, and other animated objects.

- Excluded from the baked static scene export.
- The mesh is exported separately via **Project → Tools → Nexus Resonance → Export Dynamic Objects In Active Scene** or via the inspector "Export Mesh" button when a ResonanceDynamicGeometry is selected.
- Assign a ResonanceGeometryAsset to `mesh_asset` when using export (auto-assigned by Export Dynamic Mesh).
- Enable path validation (`ResonanceRuntimeConfig` and/or per-source **Enabled** in ResonancePlayerConfig) when using dynamic geometry that can block baked paths.

### Export Behavior

- Not included in the static scene export.
- Export via **Export Dynamic Meshes** or per-node "Export Mesh" button.
- Each dynamic mesh is exported to a separate ResonanceGeometryAsset.

---

## geometry_override (Proxy Meshes)

When `geometry_override` is set:

- **Use case**: Simplify complex geometry for Steam Audio. Use e.g. BoxMesh for a detailed chair to reduce polygon count.
- **Parent**: A MeshInstance3D parent is not required. The node can be a child of any Node3D. Vertex space is the **ResonanceGeometry** node's local space: use this node's transform (position/rotation/scale) so runtime acoustics, dynamic instancing, and static scene export stay consistent.
- **Export**: The override mesh is used for export and runtime instead of the parent MeshInstance3D's mesh.
- **Visualization**: `show_geometry_override_in_viewport` shows the override as a semi-transparent green overlay in the editor.

---

## Usage Tips

- Use **ResonanceStaticGeometry** for walls, floors, and fixed objects.
- Use **ResonanceDynamicGeometry** for doors, elevators, moving platforms.
- Use `geometry_override` with BoxMesh or other simple meshes for complex visual geometry to reduce bake time and runtime cost.
- For dynamic geometry that can block baked paths, enable path validation (global defaults or per-source) so paths are revalidated each frame.

---

## Parity with Steam Audio Unity (Dynamic Object + Pathing)

Steam Audio’s **Dynamic Object** (Unity) tags a GameObject subtree as one **rigid** piece of dynamic geometry: only the **root** Transform is pushed to Steam Audio at runtime; **child transforms must not be animated independently** — the whole subtree moves as one body (`references/steamaudio_unity/doc/dynamic-object.html`).

In Nexus, **`ResonanceDynamicGeometry`** follows the same model: mesh is exported to a `ResonanceGeometryAsset`, placed in the global scene as an **instanced mesh**, and **root motion** (the geometry node / parent chain you move) updates `iplInstancedMeshUpdateTransform` plus scene commit before simulation. If you animate only a **child** bone or child node under that subtree, Steam Audio will not see it — match Unity’s “rigid body” rule.

For **pathing** with movers, Unity exposes **Path Validation** and **Find Alternate Paths** on the audio source (`references/steamaudio_unity/doc/source.html`): validation detects occlusion of baked paths by dynamic geometry; alternate paths searches realtime replacements. Nexus uses the same semantics: defaults on **`ResonanceRuntimeConfig`** (`path_validation_enabled`, `find_alternate_paths`), with per-source **Use Global | Disabled | Enabled** on **`ResonancePlayerConfig`** (`path_validation_override`, `find_alternate_paths_override`). On some Windows setups Phonon can fault inside `iplSimulatorRunPathing` when validation/alternate paths are on; the worker uses **SEH** to avoid killing the process and applies a short cooldown—narrow behavior via runtime defaults or per-source overrides.

**Scene backend:** Unity’s ray tracer choice corresponds to Nexus **`scene_type`** (Default / Embree / Radeon Rays). If pathing validation crashes with one backend, try **Embree** (CPU) in `ResonanceRuntimeConfig` — behavior can be backend-specific, as in Steam Audio’s own settings docs.
