# Troubleshooting

| Symptom | Check |
|---|---|
| No accessory button | At least one valid declaration, common registration, matching server layout |
| Duplicate registration | Register each item, slot or group ID once; do not call registration in both entrypoints |
| Unknown slot/group | Register definitions before deriving active layout |
| Item cannot equip | Exact item ID, correct position, reserved elytra, behavior predicates |
| No yellow highlight | Cursor must contain exactly one item; check both switches and author opt-out |
| No green highlight | Check server rules, config and compatible slot ID |
| Item not visible on character | Renderer API is not implemented |
| Creative Shift+Click fails | Not supported; use normal cursor clicks |
| Cannot compile Minecraft.screen | In 26.4.1 use Minecraft.gui.screen() in platform code; do not depend on internal mixins |
| Missing class at runtime | Install matching library and Fabric API; do not use a sources JAR |
| Items missing after mod removal | Stop and back up world; restore matching mods/IDs before attempting recovery |

When reporting an issue include Minecraft version, loader version, Java version, exact library build, mod list, reproduction steps and relevant latest.log or crash report. Remove personal paths, tokens and server credentials if necessary. For transaction problems include game mode, cursor count, slot occupancy and whether the screen was closed mid-request.

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
