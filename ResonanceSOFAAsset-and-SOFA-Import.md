# ResonanceSOFAAsset and SOFA Import

Nexus Resonance supports custom HRTFs from [SOFA](https://www.sofaconventions.org/) (Spatially Oriented Format for Acoustics) files for binaural playback. Steam Audio requires the **SimpleFreeFieldHRIR** convention; other SOFA formats will not work.

## ResonanceSOFAAsset

ResonanceSOFAAsset is a Resource that holds SOFA HRTF data with volume and normalization options. Add it to **ResonanceRuntimeConfig** -> `hrtf_sofa_assets` (and set `hrtf_sofa_selected_index`) to use a custom HRTF instead of the default embedded one.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `sofa_data` | PackedByteArray | Raw SOFA file bytes. |
| `volume_db` | float | Volume correction in dB. |
| `norm_type` | int | Normalization: None (0) or RMS (1). |

### Methods

- `load_from_file(path: String) -> Error` - Load a .sofa file from disk. Returns OK on success.

## SOFA Importer (EditorImportPlugin)

The addon registers an **EditorImportPlugin** for `.sofa` files. Import options:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `volume_db` | float (-24 to 24) | 0.0 | Volume correction in dB. |
| `norm_type` | enum | 0 | None or RMS. |

Imported files are saved as `.tres` (ResonanceSOFAAsset). The importer also saves a copy beside the source `.sofa` for easy reference.

## Usage

1. Place a `.sofa` HRTF file in your project (e.g. `res://addons/nexus_resonance/sofa/`).
2. Godot will import it as a ResonanceSOFAAsset (.tres).
3. Add the imported resource to **ResonanceRuntimeConfig** -> `hrtf_sofa_assets` (e.g. as the first element) and set `hrtf_sofa_selected_index` if needed.
4. Leave `hrtf_sofa_assets` empty to use the default embedded HRTF.

## See Also

- [ResonanceRuntime-and-RuntimeConfig](ResonanceRuntime-and-RuntimeConfig) - `hrtf_sofa_assets` in ResonanceRuntimeConfig
