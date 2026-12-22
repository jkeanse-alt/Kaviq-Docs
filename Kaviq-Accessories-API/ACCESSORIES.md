# Accessory declarations

`AccessoryDefinition` describes an existing item ID and a nonempty immutable set of compatible slot IDs. Use repeated `.slot(...)` calls for alternatives, not duplicate registrations. The registry rejects a second declaration for the same item. Unknown slots are detected when the active layout or action bindings are derived.

| Builder method | Default | Meaning |
|---|---|---|
| `slot(AccessoryId)` | None | Adds a compatible slot type; at least one required |
| `visibilityPolicy(VisibilityPolicy)` | PLAYER_CONTROLLED | Rendering intent metadata |
| `activeAbility(ActiveAbility)` | None | Optional input metadata, not executed |
| `highlightEnabled(boolean)` | true | Allows server-advertised UI highlight rules |

The four-argument constructor remains available and enables highlighting. The five-argument constructor allows explicit control. All registered IDs should refer to real items. No item tags, automatic attributes, recipes or renderer are created by registration. Vanilla elytra is reserved and cannot be equipped through this inventory, even if declared.

## Visibility

`PLAYER_CONTROLLED`, `ALWAYS_HIDDEN`, `ALWAYS_VISIBLE` resolve display intent through `canToggle(hasRenderer)` and `isVisible(hasRenderer, playerWantsVisible)`. Without a renderer, both return false. Actual renderer registration is not implemented. The current eye button may appear on occupied slots without a renderer; server toggle accepts only player-controlled definitions. Hidden state does not remove equipment or disable effects.

## Ability metadata

`ActiveAbility(id, mode, cooldownTicks)` requires a nonnegative cooldown. Modes: PRESS, TOGGLE, HOLD, CHARGE. `actions().bindings()` derives one descriptor per position for slot types with active declarations. `findAbility(item, ref)` checks slot compatibility and bounds. Neither registers actual key mappings nor executes abilities or cooldowns. See [Roadmap](ROADMAP.md).

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
