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
| `geometry_override` | Mesh | Optional simplified mesh for Steam Audio. When set, used instead of the parent MeshInstance3D's mesh for export and runtime. Use e.g. BoxMesh for complex geometry to reduce polygon count. When geometry_override is set, a MeshInstance3D parent is not required-the node can be a child of any Node3D. |
| `show_geometry_override_in_viewport` | bool | When true and geometry_override is set, shows the override mesh as a semi-transparent green overlay in the editor viewport. Disable to reduce clutter. |
| `dynamic` | bool | When true, geometry is updated for moving/rotating objects. Enable path_validation_enabled on ResonancePlayer when using dynamic geometry that can block baked paths. |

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
- All ResonanceStaticGeometry in the scene is used when baking probes.

---

## ResonanceDynamicGeometry

### Description

Dynamic acoustic geometry for doors, moving platforms, and other animated objects.

- Excluded from the baked static scene export.
- The mesh is exported separately via **Project → Tools → Nexus Resonance → Export Dynamic Objects In Active Scene** or via the inspector "Export Mesh" button when a ResonanceDynamicGeometry is selected.
- Assign a ResonanceGeometryAsset to `mesh_asset` when using export (auto-assigned by Export Dynamic Mesh).
- Enable `path_validation_enabled` in ResonancePlayerConfig when using dynamic geometry that can block baked paths.

### Export Behavior

- Not included in the static scene export.
- Export via **Export Dynamic Meshes** or per-node "Export Mesh" button.
- Each dynamic mesh is exported to a separate ResonanceGeometryAsset.

---

## geometry_override (Proxy Meshes)

When `geometry_override` is set:

- **Use case**: Simplify complex geometry for Steam Audio. Use e.g. BoxMesh for a detailed chair to reduce polygon count.
- **Parent**: A MeshInstance3D parent is not required. The node can be a child of any Node3D (transform is taken from the parent).
- **Export**: The override mesh is used for export and runtime instead of the parent MeshInstance3D's mesh.
- **Visualization**: `show_geometry_override_in_viewport` shows the override as a semi-transparent green overlay in the editor.

---

## Usage Tips

- Use **ResonanceStaticGeometry** for walls, floors, and fixed objects.
- Use **ResonanceDynamicGeometry** for doors, elevators, moving platforms.
- Use `geometry_override` with BoxMesh or other simple meshes for complex visual geometry to reduce bake time and runtime cost.
- For dynamic geometry that can block baked paths, enable `path_validation_enabled` on ResonancePlayerConfig so paths are revalidated each frame.
