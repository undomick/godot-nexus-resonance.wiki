# Export

This page explains how to export Godot projects that use Nexus Resonance without errors. The main requirement is that **Steam Audio runtime libraries** must be present next to your exported executable.

---

## Quick Summary

**Windows:** After each export, copy these three files from your project into the export folder (same folder as the `.exe`):

- `addons/nexus_resonance/bin/phonon.dll`
- `addons/nexus_resonance/bin/GPUUtilities.dll`
- `addons/nexus_resonance/bin/TrueAudioNext.dll`

**Without these DLLs**, the game will crash on startup with:

```
ERROR: Can't open dynamic library: addons/nexus_resonance/bin/nexus_resonance.dll.
Missing dependencies: phonon.dll. Error: Error 126: Das angegebene Modul wurde nicht gefunden.
```
*(Error 126: "The specified module was not found.")*

---

## Method 1: Manual Copy (Recommended for First-Time Setup)

### Step 1: Export your project

1. Open **Project → Export**.
2. Select your Windows preset.
3. Click **Export Project** and choose the output folder (e.g. `export/`).
4. Godot creates `YourGame.exe` and `YourGame.pck` in that folder.

### Step 2: Copy the Steam Audio DLLs

Copy the following files from your **project root** into the **export folder** (same folder as the `.exe`):

| Source (in your project) | Destination (export folder) |
|--------------------------|-----------------------------|
| `addons/nexus_resonance/bin/phonon.dll` | `phonon.dll` |
| `addons/nexus_resonance/bin/GPUUtilities.dll` | `GPUUtilities.dll` |
| `addons/nexus_resonance/bin/TrueAudioNext.dll` | `TrueAudioNext.dll` |

**PowerShell (run from project root):**

```powershell
$exportDir = "C:\path\to\your\export\folder"  # Change this!
$dlls = @("phonon.dll", "GPUUtilities.dll", "TrueAudioNext.dll")
foreach ($dll in $dlls) {
    Copy-Item "addons/nexus_resonance/bin/$dll" -Destination $exportDir -Force
}
```

**Command Prompt (run from project root):**

```cmd
set EXPORT_DIR=C:\path\to\your\export\folder
copy addons\nexus_resonance\bin\phonon.dll %EXPORT_DIR%
copy addons\nexus_resonance\bin\GPUUtilities.dll %EXPORT_DIR%
copy addons\nexus_resonance\bin\TrueAudioNext.dll %EXPORT_DIR%
```

### Step 3: Verify

Run your exported game. You should see in the console:

```
Nexus Resonance: Using Embree (Intel) for ray tracing.
Nexus Resonance: Engine Started (Steam Audio 4.8.x). Rate: 48000 | Order: 1 | Rays: 1
```

---

## Method 2: Automatic Copy via EditorExportPlugin

You can add an export plugin so the DLLs are copied automatically every time you export.

### Step 1: Create the export plugin script

Create a new script in your project, e.g. `addons/nexus_resonance/editor/nexus_resonance_export_plugin.gd`:

```gdscript
@tool
extends EditorExportPlugin

func _get_name() -> String:
	return "NexusResonanceSteamAudio"

func _supports_platform(platform: EditorExportPlatform) -> bool:
	return platform.get_os_name() == "Windows"

func _export_begin(features: PackedStringArray, is_debug: bool, path: String, flags: int) -> void:
	var dlls := PackedStringArray([
		"res://addons/nexus_resonance/bin/phonon.dll",
		"res://addons/nexus_resonance/bin/GPUUtilities.dll",
		"res://addons/nexus_resonance/bin/TrueAudioNext.dll",
	])
	for dll_path in dlls:
		if FileAccess.file_exists(dll_path):
			add_shared_object(dll_path, PackedStringArray(), "")
		else:
			push_warning("Nexus Resonance Export: DLL not found: %s" % dll_path)
```

### Step 2: Register the plugin

In your main editor plugin (e.g. `addons/nexus_resonance/plugin.gd`), add in `_enter_tree()`:

```gdscript
var export_plugin: EditorExportPlugin = null

func _enter_tree() -> void:
	# ... existing code ...
	var export_plugin_script = load("res://addons/nexus_resonance/editor/nexus_resonance_export_plugin.gd") as Script
	if export_plugin_script:
		export_plugin = export_plugin_script.new()
		add_export_plugin(export_plugin)
```

And in `_exit_tree()`:

```gdscript
func _exit_tree() -> void:
	# ... existing code ...
	if export_plugin:
		remove_export_plugin(export_plugin)
		export_plugin = null
```

**Note:** If Nexus Resonance ships this plugin in a future version, this step will not be needed.

**Warning:** Modifying `plugin.gd` will overwrite your changes when you update the addon. Re-apply the registration after each update, or use Method 1 or 3 until the addon includes this feature.

---

## Method 3: Post-Export Script (CI / Build Pipeline)

For automated builds, run a script after export. Example PowerShell script `copy_steam_audio_dlls.ps1`:

```powershell
param(
    [Parameter(Mandatory=$true)]
    [string]$ExportDir
)

$binDir = "addons/nexus_resonance/bin"
$dlls = @("phonon.dll", "GPUUtilities.dll", "TrueAudioNext.dll")

foreach ($dll in $dlls) {
    $src = Join-Path $binDir $dll
    if (Test-Path $src) {
        Copy-Item $src -Destination $ExportDir -Force
        Write-Host "Copied $dll"
    } else {
        Write-Warning "Not found: $src"
    }
}
```

**Usage:** Run from project root after export:

```powershell
.\copy_steam_audio_dlls.ps1 -ExportDir "C:\path\to\export"
```

---

## Why Are These DLLs Needed?

The Nexus Resonance GDExtension (`nexus_resonance.dll`) depends on Steam Audio. When Godot loads the GDExtension, Windows looks for `phonon.dll` and the other Steam Audio libraries in the **executable's directory**. Godot packs the addon's `bin/` folder into the `.pck` file, but DLL dependencies are resolved from the folder containing the `.exe`, not from inside the pack. Therefore the Steam Audio DLLs must be copied next to the executable.

---

## Linux and macOS

On Linux and macOS, Steam Audio may be linked into the GDExtension or loaded from system paths. If you encounter similar "library not found" errors:

- Ensure the correct `.so` (Linux) or `.dylib` (macOS) files are in `addons/nexus_resonance/bin/`.
- On Linux, you may need to set `LD_LIBRARY_PATH` to include the export directory.
- On macOS, ensure the libraries are signed if required by the OS.

*Linux and macOS export paths are less frequently tested than Windows. See [Known Issues](Known-Issues.md) for platform-specific notes.*

---

## Verification Checklist

After export:

1. [ ] Steam Audio DLLs are in the same folder as the `.exe`.
2. [ ] Run a **debug** export or enable console output to see startup messages.
3. [ ] Confirm Nexus Resonance loads: look for `Nexus Resonance: Engine Started`.
4. [ ] If you see `Missing dependencies: phonon.dll`, the DLLs are not in the executable's directory.

---

## Android

Android uses separate `.so` libraries per ABI in `addons/nexus_resonance/bin/android/`. Steam Audio dependencies for Android may need to be bundled differently. If you export for Android and encounter load errors, check the Godot Android export documentation for native library inclusion.

---

## Related

- [Installation](Installation.md) – Plugin setup and troubleshooting
- [Known Issues](Known-Issues.md) – Other tracked issues and workarounds
