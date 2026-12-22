# Client interface and configuration

Open the normal inventory and click the amulet button when registered slots are available. In Creative use the player inventory tab. Click with a carried compatible item to equip one; click with an empty cursor to remove; a single compatible carried item can replace an occupied accessory. Survival Shift+Click routes registered items to a free compatible position and removes equipment to inventory. Creative Shift+Click is not a supported feature in this snapshot.

## Smart highlighting

Server-advertised rules include only declarations with highlighting enabled. Green means a free compatible slot; yellow means an occupied compatible slot with a single carried item. Empty cursor, incompatible item, reserved elytra or disabled rules produce no highlight. Dynamic behavior predicates are not evaluated by the highlight; the server may still reject a highlighted operation.

File: `config/kaviqaccessories-client.json` (Fabric config directory). Created at client initialization if absent. Restart to apply edits.

```json
{
  "highlightCompatibleSlots": true,
  "highlightReplaceableSlots": true,
  "compatibleSlotColor": "#83AC82",
  "replaceableSlotColor": "#C2AD70",
  "highlightOpacity": 0.35
}
```

The first switch disables both highlight types; the second disables yellow only. Colors use six-digit hexadecimal RGB. Invalid colors fall back to defaults. Opacity is clamped to 0–1; nonfinite values use 0.35. Malformed configuration falls back to defaults and logs a warning. Author opt-out via `.highlightEnabled(false)` cannot be overridden by the player. Highlight settings do not alter equip permission.

The eye button stores a visibility preference, not a renderer. There is no built-in character model rendering for equipped items, including vanilla armor placed in accessory slots.

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
