# Compatibility and verification

| Environment | Status |
|---|---|
| Fabric 26.4.1 / Java 25 | Current development reference; basic UI and cursor behavior reported working |
| Fabric 26.1–26.4 | Target; current feature parity not verified |
| Forge / NeoForge | Targets; current runtime parity not verified |
| Minecraft 1.20.1 / Java 17 | Legacy target, not certified |
| Minecraft 1.21.1 / Java 21 | Legacy target, not certified |

Use matching client/server builds. Current internal protocol includes layout_v2, snapshot_v2, request_v3 and creative cursor v1 messages. These are not public integration contracts. Dedicated server, mixed-modpack and all-loader verification remain necessary. No guaranteed compatibility with Curios, Trinkets or Accessories; no automatic bridge is documented. Simply Elytra Slot is independent; vanilla elytra is excluded from accessory equipment.

## Known limitations

- Creative Shift+Click not supported; interrupted Creative transactions lack complete recovery.
- No public player inventory or behavior registration facade yet.
- No renderer registration, active ability execution, cooldown enforcement or actual key mapping registration.
- No separate cosmetic equipment UI or dynamic slot count API.
- Highlighting is advisory, not a proof that runtime predicates pass.
- Custom slot icon registration and consistent localization keys need work.

The current source snapshot does not establish a published release, complete compatibility matrix or exhaustive safety results. Use disposable test worlds and back up saves.

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
