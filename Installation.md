# Installation

This page explains how to install and activate the Nexus Resonance plugin in your Godot project.

---

## Requirements

- **Godot 4.6** (or compatible 4.x)
- **Steam Audio** – bundled with the GDExtension; no separate SDK installation needed

---

## How to Get Nexus Resonance

### Option 1: Godot Asset Library

1. Open Godot and go to **Project → Asset Library**.
2. Search for **Nexus Resonance**.
3. Download and install the addon.
4. The addon will be placed in your project's `addons/nexus_resonance/` folder.

### Option 2: GitHub Download

1. Download the latest release from the [Nexus Resonance GitHub repository](https://github.com/nexus-resonance/nexus-resonance) (or clone the repo).
2. Copy the `addons/nexus_resonance/` folder into your Godot project root.
3. Ensure the `addons/nexus_resonance/bin/` folder contains the GDExtension binaries (`.dll`, `.so`, or `.dylib`) for your platform and Godot version.

---

## Activating the Plugin

1. Open your Godot project.
2. Go to **Project → Project Settings → Plugins**.
3. Find **Resonance** in the list.
4. Enable the checkbox to activate the plugin.

The Nexus Resonance nodes and tools will then be available in the editor.

---

## Troubleshooting

### GDExtension not loaded

**Symptom:** The plugin fails to load or shows an error about the native library.

**Solution:** The GDExtension binaries in `addons/nexus_resonance/bin/` must match your Godot version and platform. Ensure the correct `.dll` (Windows), `.so` (Linux), or `.dylib` (macOS) file is present. Re-download the addon or rebuild from source if needed.

### Multiple GDExtensions in the same project

**Symptom:** Conflicts or load failures when several GDExtension-based addons are used together.

**Solution:** Some GDExtensions may conflict if they use incompatible native libraries or Godot API versions. Try:

- Disable other GDExtension plugins temporarily to isolate the conflict.
- Ensure all addons target the same Godot version (e.g. 4.6).
- Check the Godot Output/Console for specific error messages about library loading.

### Plugin does not appear in the list

**Solution:** Verify that the `addons/nexus_resonance/` folder is directly under your project root and contains `plugin.cfg`. Restart the Godot editor after adding the addon.
