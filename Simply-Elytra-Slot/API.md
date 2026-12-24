# Simply Elytra Slot - Developer API

**API contract:** v1.  
**Package:** `studio.kaviq.simplyelytraslot.api`  
**Mod version:** 0.1.0
**Supported Minecraft versions:** 1.20.1, 1.21.1, 26.1, 26.2, 26.3, 26.4, 26.4.1.
**Supported loaders:** Fabric, Forge, NeoForge.
**Java:** 17 (1.20.1), 21 (1.21.1), 25 (26.x).

Simply Elytra Slot is a standalone gameplay mod with an embedded API. You do not need a separate accessories library. The API concerns only the dedicated elytra slot, not the ordinary chestplate slot.

## Compatibility Matrix

| Minecraft | Fabric | Forge | NeoForge | Java | API |
|---|---|---|---|---|---|
| 1.20.1 | Supported | Supported | Supported | 17 | v1 |
| 1.21.1 | Supported | Supported | Supported | 21 | v1 |
| 26.1 | Supported | Supported | Supported | 25 | v1 |
| 26.2 | Supported | Supported | Supported | 25 | v1 |
| 26.3 | Supported | Supported | Supported | 25 | v1 |
| 26.4 | Supported | Supported | Supported | 25 | v1 |
| 26.4.1 | Supported | Supported | Supported | 25 | v1 |

All 21 targets have passed local builds, artifact verification
and development-client gameplay checks.

Dedicated server testing has been completed for Fabric 26.4.1.
Additional dedicated-server and production runtime validation
is pending for other targets.

Full API-specific integration testing across all targets is pending.

Quick-move (Shift-click) is a known limitation on Fabric 26.3.

Always use the artifact matching your exact Minecraft
version and mod loader.

## Dependency

For local development, download the Simply Elytra Slot JAR for your exact Minecraft version and loader, place it in your project's `libs/` directory, and compile against it:

```groovy
dependencies {
    compileOnly files("libs/<actual-release-jar-name>.jar")
}
```

Install the same compatible mod in the development client and server at runtime. For optional integrations, check whether mod ID `simplyelytraslot` is loaded before loading classes that reference the API. Do not shade or bundle its classes into your mod.

A dedicated Maven repository is not currently available. Until official Maven coordinates are announced, use the local JAR dependency method described above.

## Import

```java
import studio.kaviq.simplyelytraslot.api.ElytraSlotApi;
```

### Read operations

| Method | Result |
|---|---|
| `int API_VERSION` | Current major API contract version (1). |
| `isAvailable(Player player)` | Whether the player has the dedicated slot. |
| `getEquipped(Player player)` | Defensive copy of its item, or `ItemStack.EMPTY`. |
| `hasElytra(Player player)` | Whether the dedicated slot is occupied. |
| `isCompatible(ItemStack stack)` | Whether an item type is eligible for the slot. |
| `canEquip(Player player, ItemStack stack)` | Whether the slot is available, empty and accepts the item. |
| `canUnequip(Player player)` | Whether the slot's item is removable, including binding restrictions. |

Use these methods on the player's owning game thread. Reads on the client reflect the last synchronized server state. The returned stack is a snapshot, not a live reference.

On Minecraft 26.x, compatible items have the vanilla `GLIDER` component and a chest `EQUIPPABLE` component. On Minecraft 1.20.1 and 1.21.1, item eligibility is based on the legacy `ElytraItem` type. Broken gliders are still permitted in the slot, but cannot glide until repaired. No custom flight or rendering integrations are promised for mods that do not use the vanilla components.

### Equip a real item

```java
// Called on the server thread, with a genuine server-owned source stack.
ItemStack source = serverPlayer.getMainHandItem();

ElytraSlotApi.EquipResult result =
    ElytraSlotApi.tryEquip(serverPlayer, source);

if (result == ElytraSlotApi.EquipResult.SUCCESS) {
    // Exactly one item was transferred; source was decremented.
}
```

The method never overwrites an occupied slot. It returns a result describing normal refusal:

- `SUCCESS`
- `SLOT_UNAVAILABLE`
- `SLOT_OCCUPIED`
- `INCOMPATIBLE_ITEM`
- `REENTRANT_CHANGE`

The source must be a legitimate live server-side stack, not a copy of an existing item or an untrusted client packet. On normal refusal it is unchanged. On success exactly one item is transferred. If the source belongs to an external container, the caller is responsible for notifying that container.

### Unequip

```java
ItemStack removed = ElytraSlotApi.tryUnequip(serverPlayer);
if (!removed.isEmpty()) {
    // Ownership of the extracted stack has transferred to the caller.
    // Retain it, insert it into an inventory, or drop it using your server logic.
}
```

The item is removed from the dedicated slot; it is not cloned. Empty, unavailable, bound or re-entrant operations return `ItemStack.EMPTY`. The API never silently deletes an extracted stack or inserts it into a full inventory.

Both mutations require a `ServerPlayer` and the server thread. Normal GUI changes continue to follow vanilla menu rules. Inventory/menu and entity state are synchronized after API mutations.

### Observe changes

```java
ElytraSlotApi.Subscription subscription =
    ElytraSlotApi.onChanged(event -> {
        ServerPlayer player = event.player();
        ItemStack previous = event.previous();
        ItemStack current = event.current();

        // Inspect immutable-by-copy snapshots.
    });

// When your integration is no longer needed:
subscription.close();
```

Listeners run synchronously on the server thread when the authoritative synchronized stack changes. This includes equip/unequip, replacement, durability/component changes, Mending, loading and respawn transfers. Changes within one tick may be coalesced. Unchanged ticks do not trigger an event. Exceptions from a listener are logged and do not roll back completed transfers.

Each event's item getters return defensive snapshots. Do not mutate the same player's dedicated slot through the API from inside its callback; defer that operation to a later server tick. A subscription's `close()` is idempotent.

## Stability and scope

Only the documented members of `ElytraSlotApi` and its nested types constitute the public API. Packages `internal`, `mixin`, `inventory`, and client render implementation are not compatibility contracts.

The API does not expose the mutable backing container, force-item insertion, unsafe swaps, or model offsets for other mods. It preserves vanilla flight, durability, enchantment, sound and rendering behavior.

API contract v1 is intended to remain source-compatible within supported releases for the same Minecraft version and loader. Minecraft type and loader migrations may require rebuilding integrations. Verify the individual target against the project's current compatibility matrix.
