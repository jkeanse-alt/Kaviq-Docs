# Java examples

These classes use only current public declarations. Register real Minecraft items separately and call each registration method once. The examples do not grant gameplay effects.

## Built-in ring

```java
package example;

import studio.kaviq.kaviqaccessories.api.AccessoryAPI;
import studio.kaviq.kaviqaccessories.api.AccessoryId;
import studio.kaviq.kaviqaccessories.api.accessory.AccessoryDefinition;
import studio.kaviq.kaviqaccessories.api.slot.BuiltinSlots;

public final class ExampleAccessories {
    public static void register() {
        AccessoryAPI.accessories().register(
            AccessoryDefinition.builder(AccessoryId.parse("example:silver_ring"))
                .slot(BuiltinSlots.RING)
                .build()
        );
    }
}
```

## Custom rune group with author highlight opt-out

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

## Multiple compatible slots and ability metadata

```java
package example;
import studio.kaviq.kaviqaccessories.api.AccessoryAPI;
import studio.kaviq.kaviqaccessories.api.AccessoryId;
import studio.kaviq.kaviqaccessories.api.accessory.AccessoryDefinition;
import studio.kaviq.kaviqaccessories.api.action.ActiveAbility;
import studio.kaviq.kaviqaccessories.api.action.ActivationMode;
import studio.kaviq.kaviqaccessories.api.slot.BuiltinSlots;

public final class ExampleCharm {
    public static void register() {
        AccessoryAPI.accessories().register(
            AccessoryDefinition.builder(AccessoryId.parse("example:dash_charm"))
                .slot(BuiltinSlots.CHARM).slot(BuiltinSlots.NECKLACE)
                .activeAbility(new ActiveAbility(AccessoryId.parse("example:dash"),
                    ActivationMode.PRESS, 40)).build());
    }
}
```

The last example declares metadata only. It does not execute a dash or enforce a cooldown.

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
