# Inventory and transaction contracts

`AccessoryInventory<P,S>` is a generic detached core, not a player lookup service. Construct it on its owning thread with an owner, trusted StackAdapter, slot and item registries, and behavior resolver. Never call it concurrently or reentrantly; guarded operations throw IllegalStateException. A position contains a SlotReference and cosmetic flag. Current Minecraft integrations use functional positions only.

| Operation | Contract |
|---|---|
| get / snapshot | Detached copies; snapshot map is unmodifiable |
| equipFrom | Empty compatible position; commit receives source remainder before equipment changes |
| unequipTo | Occupied position; commit receives removed stack before removal |
| swapFrom | Occupied compatible position; source count exactly one; both behavior predicates must pass |
| equip | Low-level trusted operation; caller must commit remainder exactly once |
| unequip | Transfers ownership of returned stack to caller |
| restore | Validates all saved entries before replacing contents; no equip callbacks |
| applyDamage | Functional position only; callback receives copy; empty breaks item, otherwise same ID and count one required |
| tick | Notifies functional equipment |
| death | Returns detached drops and removes non-kept items; caller must retain/spawn drops |
| deathTo | Removes a drop only after sink confirms success |

Commit predicates must be trusted, atomic and return false without side effects on failure. Do not send client-supplied stacks to survival transactions. A false return generally means rejection without equipment change, not a retry guarantee. Do not use `equip` or `unequip` as substitutes for transactional player transfers.

## Minecraft runtime

The Fabric runtime owns player storage, saves equipment and hidden state, transfers data on respawn, and synchronizes layout and snapshots. Invalid restored entries can be quarantined instead of silently discarded. Preserve world backups when removing accessory mods. Survival uses the genuine server inventory cursor; Creative uses a separate request/result protocol and creative-mode checks. The Creative cursor result can be lost if the screen closes before the response; recovery is not complete. Do not claim lossless transfers under every disconnect or mode-change race.

There is no supported public method to retrieve the live inventory of a Minecraft player in this snapshot. Internal holder, network payloads and durability helpers are implementation details.

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
