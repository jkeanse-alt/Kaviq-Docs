# Quickstart

1. Follow [Installation](INSTALLATION.md).
2. Register a real Minecraft item with ID `example:silver_ring` using your loader's normal item registration. This library does not create it.
3. Add the following class and call `ExampleAccessories.register()` once from your common initialization entrypoint.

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

4. Launch the matching game, obtain your item, open the inventory and click the accessory button. The ring group should expose two positions. Pick up the item and click an empty ring slot.
5. Verify the item is removed from the cursor, appears in the slot and survives reopening the inventory. The registration alone does not grant attributes or render a model.

If the button is missing, verify the exact item ID, registration on both sides, and matching library builds. See [Troubleshooting](TROUBLESHOOTING.md).

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
