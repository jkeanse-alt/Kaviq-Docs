# Kaviq Accessories API — 0.1.0 development reference

This is an experimental, loader-independent declaration API. The inventory,
item persistence, network synchronization, key mapping registration, gameplay
callbacks, renderer registration and cooldown enforcement are not implemented yet.
Do not ship integrations assuming those features are available.

## Registration lifecycle

Register slot groups, slot definitions and accessory item declarations during mod
initialization. Use the exact namespaced item IDs of your own mod. Build the
layout and ability key snapshots only after all providers have registered.
Do not modify registrations during gameplay. There is currently no public Maven
repository or published stable API version.

The package prefix is `studio.kaviq.kaviqaccessories.api`.

## Passive accessory declaration

```java
import studio.kaviq.kaviqaccessories.api.AccessoryAPI;
import studio.kaviq.kaviqaccessories.api.AccessoryId;
import studio.kaviq.kaviqaccessories.api.accessory.AccessoryDefinition;
import studio.kaviq.kaviqaccessories.api.slot.BuiltinSlots;

AccessoryAPI.accessories().register(
    AccessoryDefinition.builder(AccessoryId.parse("example:silver_ring"))
        .slot(BuiltinSlots.RING)
        .build()
);
```

A passive declaration contributes its slot to the active layout but never
contributes an ability key. Passive effect callbacks are planned, not part of
this declaration API.

## Active accessory declaration

```java
import studio.kaviq.kaviqaccessories.api.accessory.VisibilityPolicy;
import studio.kaviq.kaviqaccessories.api.action.ActiveAbility;
import studio.kaviq.kaviqaccessories.api.action.ActivationMode;

AccessoryAPI.accessories().register(
    AccessoryDefinition.builder(AccessoryId.parse("example:dash_ring"))
        .slot(BuiltinSlots.RING)
        .activeAbility(new ActiveAbility(
            AccessoryId.parse("example:dash"),
            ActivationMode.PRESS,
            40
        ))
        .visibilityPolicy(VisibilityPolicy.PLAYER_CONTROLLED)
        .build()
);
```

`PRESS`, `TOGGLE`, `HOLD` and `CHARGE` are input mode declarations.
Cooldowns are expressed in ticks. Currently these are metadata only.

`AccessoryAPI.actions().bindings()` returns one stable shared key descriptor
per base position of a slot used by at least one declared active accessory.
Two different mods using the ring slot still contribute only two ring keys.
A passive-only mod creates none. A custom slot with three positions can
contribute three keys. Keys should be registered once after provider
initialization by a future client adapter, unassigned by default; item
equip/unequip should never change the controls list.

The stable key names are of the form
`key.kaviqaccessories.activate.<namespace>:<path>.<one-based-index>`.
The library's English and Russian language files provide built-in translations.
Custom slot providers may supply corresponding translations.

## Groups and custom slots

```java
import studio.kaviq.kaviqaccessories.api.slot.SlotGroup;
import studio.kaviq.kaviqaccessories.api.slot.SlotType;

var group = AccessoryId.parse("example:runes");
var slot = AccessoryId.parse("example:rune");
AccessoryAPI.groups().register(new SlotGroup(group, 60));
AccessoryAPI.slots().register(
    SlotType.builder(slot).group(group).amount(3).build()
);
```

Register an accessory for that slot to activate it in the layout.
`AccessoryAPI.activeGroups()` returns a sorted, read-only list; empty or
unused groups do not appear. Only registered accessory definitions activate
their compatible slots. A library-only installation has an empty active layout.

| Standard group | Standard slots |
| --- | --- |
| Head | head, face, necklace |
| Body | back, cape, belt |
| Hands | bracelet ×2, ring ×2, gloves |
| Feet | anklet ×2 |
| Charms | charm ×2 |

The ID of every built-in slot is prefixed by `kaviqaccessories:`.
A slot reference uses a zero-based index.

## Visibility policies

- `PLAYER_CONTROLLED`: the player may show or hide a supported renderer;
  the default policy.
- `ALWAYS_HIDDEN`: rendering is disabled by the author.
- `ALWAYS_VISIBLE`: a supported renderer cannot be hidden using this API.

No renderer means no visible model and no toggle in all policies.
Visibility affects rendering only, not equipment or effects.
Player preferences and their synchronization will be implemented in the runtime.

## Limits and next steps

The currently implemented descriptors cover base slot counts only. Runtime
inventory ownership, dynamic slot modifiers, server-authoritative ability
dispatch, real Minecraft key mappings, actual rendering and the switchable
inventory UI are still pending. Accessory declarations are not Minecraft items,
and this library contributes no game items.
