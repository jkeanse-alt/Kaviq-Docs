# Slot system

All built-in IDs use `kaviqaccessories:`. Groups are ordered Head (10), Body (20), Hands (30), Feet (40), General (50; displayed as Talismans in the current UI).

| Constant | Group | Positions | Order |
|---|---|---:|---:|
| `HEAD` | Head | 1 | 10 |
| `FACE` | Head | 1 | 20 |
| `NECKLACE` | Head | 1 | 30 |
| `BACK` | Body | 1 | 40 |
| `CAPE` | Body | 1 | 50 |
| `BRACELET` | Hands | 2 | 60 |
| `RING` | Hands | 2 | 70 |
| `GLOVES` | Hands | 1 | 80 |
| `BELT` | Body | 1 | 90 |
| `ANKLET` | Feet | 2 | 100 |
| `CHARM` | General | 2 | 110 |

11 types, 15 base positions. Only types referenced by registered accessory definitions appear in the active layout. An empty library installation has no active groups. A `SlotReference` index is zero-based; its constructor rejects negative indices, while the inventory validates the upper bound.

## Custom group and slot

```java
package example;

import studio.kaviq.kaviqaccessories.api.AccessoryAPI;
import studio.kaviq.kaviqaccessories.api.AccessoryId;
import studio.kaviq.kaviqaccessories.api.accessory.AccessoryDefinition;
import studio.kaviq.kaviqaccessories.api.slot.SlotGroup;
import studio.kaviq.kaviqaccessories.api.slot.SlotType;

public final class ExampleRunes {
    public static void register() {
        var group = AccessoryId.parse("example:runes");
        var slot = AccessoryId.parse("example:rune");
        AccessoryAPI.groups().register(new SlotGroup(group, 60));
        AccessoryAPI.slots().register(SlotType.builder(slot)
            .group(group).amount(3).order(100).cosmeticSupported(false).build());
        AccessoryAPI.accessories().register(
            AccessoryDefinition.builder(AccessoryId.parse("example:fire_rune"))
                .slot(slot).highlightEnabled(false).build());
    }
}
```

Register group, slot and item declaration once. Slot builder defaults: general group, amount 1, order 1000, cosmeticSupported true. Amount must be 1–64. Duplicate IDs fail. Use your own namespace. Cosmetic metadata exists but the current player UI and network do not support separate cosmetic equipment.

The UI uses `group.example.runes` for a custom group title; the `SlotGroup.translationKey()` helper currently returns `slot_group.example.runes` instead. Supply the UI key if localizing the current build. Custom icon registration is not implemented; do not assume a custom slot gets its own icon. Avoid renaming IDs or reducing slot counts in existing worlds without a migration plan.

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
