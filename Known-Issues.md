# Known Issues

Tracked issues and workarounds for Nexus Resonance. Kept here so they don't require searching the codebase.

---

## Godot Engine / Editor

### Probe Volume deletion with active references

**Error:**

```
ERROR: core/string/node_path.cpp:272 - Condition "!p_np.is_absolute()" is true. Returning: NodePath()
@Godot Project/scene/test_scene.tscn
```

**When:** Deleting a `ResonanceProbeVolume` that is still referenced by `ResonancePlayer.pathing_probe_volume`.

**Cause:** Godot engine bug in NodePath handling – relative paths trigger `rel_path_to()` to fail when the editor updates references after a node is removed.

**Workaround:**

- References are auto-cleared in `ResonanceProbeVolume._notification(EXIT_TREE)` before Godot's ref update runs.
- If the error still happens: **Project → Tools → Nexus Resonance → Unlink Probe Volume References** (select the probe volume first), then delete it.
- Or clear `pathing_probe_volume` on all `ResonancePlayer` nodes before deleting the volume.

**Code:**

- `src/resonance_probe_volume.cpp` – `_clear_player_refs_to_this()`
- `addons/nexus_resonance/plugin.gd` – `_on_tool_unlink_probe_refs`

---

## Adding New Entries

Use this template:

```markdown
### [Short title]

**Error:** (if applicable)

**When:** (reproduction steps / situation)

**Cause:** (root cause if known)

**Workaround:** (user-facing fix)

**Code:** (relevant files / functions)
```
