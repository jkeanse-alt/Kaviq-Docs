# Behavior hooks

`AccessoryBehavior<P,S>` is a public generic contract. The Minecraft runtime currently resolves implementations through an **internal** registry, not a supported public registration facade. Third-party mods should not depend on `internal.minecraft.AccessoryBehaviorRegistry` as a stable integration point.

| Hook | Contract | Default |
|---|---|---|
| canEquip(context) | Pure predicate before equip | true |
| canUnequip(context) | Pure predicate before removal | true |
| onEquip(context) | After committed equipment | no-op |
| onUnequip(context) | After committed removal | no-op |
| onTick(context) | Each core tick for functional equipment | no-op |
| onBreak(context) | After damage removes stack | no-op |
| deathPolicy(context) | Requested death handling | DEFAULT |

`AccessoryContext` exposes owner, slot, cosmetic and a detached stack copy. Editing the copy does not update equipped items. Do not reenter the same inventory from callbacks. Predicates must not mutate state. Notification callback runtime exceptions are logged; committed transactions are not rolled back. Predicate failures may propagate. Restore does not fire equip hooks. Death removal does not fire ordinary unequip hooks in the current core.

Death policies: DEFAULT follows keepInventory; DROP requests a drop; KEEP retains; DESTROY removes without a drop. Explicit overrides are disabled by default in the Minecraft runtime. Server approval is required; there is no supported public configuration facade for overrides yet.

A public behavior registration and player inventory access facade are prerequisites for a stable gameplay integration guide. Until then, the generic core can be used with a trusted adapter and owner in isolated tests.

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
