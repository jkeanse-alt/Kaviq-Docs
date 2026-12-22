# Public API reference

Development snapshot. All types below are in `studio.kaviq.kaviqaccessories.api` or its subpackages. Java record components have same-name accessors, value equality, hashCode and toString. Constructors reject null where explicitly validated. Internal packages are not supported integration contracts. See the topical guides for semantics.

## Type index

- [AccessoryAPI](#accessoryapi)

- [AccessoryId](#accessoryid)

- [AccessoryBehavior](#accessorybehavior)

- [AccessoryDefinition](#accessorydefinition)

- [DeathPolicy](#deathpolicy)

- [VisibilityPolicy](#visibilitypolicy)

- [ActionBinding](#actionbinding)

- [ActivationMode](#activationmode)

- [ActiveAbility](#activeability)

- [AccessoryContext](#accessorycontext)

- [AccessoryInventory](#accessoryinventory)

- [StackAdapter](#stackadapter)

- [AccessoryActionRegistry](#accessoryactionregistry)

- [AccessoryRegistry](#accessoryregistry)

- [SlotGroupRegistry](#slotgroupregistry)

- [SlotRegistry](#slotregistry)

- [ActiveSlotGroup](#activeslotgroup)

- [BuiltinSlotGroups](#builtinslotgroups)

- [BuiltinSlots](#builtinslots)

- [SlotGroup](#slotgroup)

- [SlotLayout](#slotlayout)

- [SlotReference](#slotreference)

- [SlotType](#slottype)

## AccessoryAPI

Package: `studio.kaviq.kaviqaccessories.api`.

```java
public final class AccessoryAPI;
public static SlotRegistry slots();
public static SlotGroupRegistry groups();
public static AccessoryRegistry accessories();
public static AccessoryActionRegistry actions();
public static List<ActiveSlotGroup> activeGroups();
public static AccessoryId id(String path);
```

## AccessoryId

Package: `studio.kaviq.kaviqaccessories.api`.

```java
public record AccessoryId( String namespace, String path ) implements Comparable<AccessoryId>;
public static AccessoryId of(String namespace, String path);
public static AccessoryId parse(String value);
public String toString();
public int compareTo(AccessoryId other);
```

## AccessoryBehavior

Package: `studio.kaviq.kaviqaccessories.api.accessory`.

```java
public interface AccessoryBehavior<P,S>;
default boolean canEquip(AccessoryContext<P,S> context);
default boolean canUnequip(AccessoryContext<P,S> context);
default void onEquip(AccessoryContext<P,S> context);
default void onUnequip(AccessoryContext<P,S> context);
default void onTick(AccessoryContext<P,S> context);
default void onBreak(AccessoryContext<P,S> context);
default DeathPolicy deathPolicy(AccessoryContext<P,S> context);
```

## AccessoryDefinition

Package: `studio.kaviq.kaviqaccessories.api.accessory`.

```java
public record AccessoryDefinition( AccessoryId itemId, Set<AccessoryId> slots, VisibilityPolicy visibilityPolicy, Optional<ActiveAbility> activeAbility, boolean highlightEnabled );
public AccessoryDefinition(AccessoryId itemId, Set<AccessoryId> slots, VisibilityPolicy visibilityPolicy, Optional<ActiveAbility> activeAbility);
public static Builder builder(AccessoryId itemId);
public boolean hasActiveAbility();
public static final class Builder;
public Builder highlightEnabled(boolean enabled);
public Builder slot(AccessoryId slot);
public Builder visibilityPolicy(VisibilityPolicy policy);
public Builder activeAbility(ActiveAbility ability);
public AccessoryDefinition build();
```

## DeathPolicy

Package: `studio.kaviq.kaviqaccessories.api.accessory`.

```java
public enum DeathPolicy;
```

Values: DEFAULT, DROP, KEEP, DESTROY.

## VisibilityPolicy

Package: `studio.kaviq.kaviqaccessories.api.accessory`.

```java
public enum VisibilityPolicy;
public boolean canToggle(boolean hasRenderer);
public boolean isVisible(boolean hasRenderer, boolean playerWantsVisible);
```

Values: PLAYER_CONTROLLED, ALWAYS_HIDDEN, ALWAYS_VISIBLE.

## ActionBinding

Package: `studio.kaviq.kaviqaccessories.api.action`.

```java
public record ActionBinding(SlotReference slot);
public String translationKey();
```

## ActivationMode

Package: `studio.kaviq.kaviqaccessories.api.action`.

```java
public enum ActivationMode;
```

Values: PRESS, TOGGLE, HOLD, CHARGE.

## ActiveAbility

Package: `studio.kaviq.kaviqaccessories.api.action`.

```java
public record ActiveAbility(AccessoryId id, ActivationMode mode, int cooldownTicks);
public String translationKey();
```

## AccessoryContext

Package: `studio.kaviq.kaviqaccessories.api.inventory`.

```java
public record AccessoryContext<P,S>(P owner, SlotReference slot, boolean cosmetic, S stack);
```

## AccessoryInventory

Package: `studio.kaviq.kaviqaccessories.api.inventory`.

```java
public final class AccessoryInventory<P,S>;
public record Position(SlotReference slot, boolean cosmetic);
public record EquipResult<S>(boolean accepted, S remainder);
public AccessoryInventory(P owner, StackAdapter<S> adapter, SlotRegistry slots, AccessoryRegistry items, Function<AccessoryId,AccessoryBehavior<P,S>> behaviors);
public Optional<S> get(Position p);
public Map<Position,S> snapshot();
public boolean equipFrom(Position p, S source, java.util.function.Predicate<S> commit);
public boolean unequipTo(Position p, java.util.function.Predicate<S> commit);
public boolean swapFrom(Position p,S source,java.util.function.Predicate<S> commit);
public void restore(Map<Position,S> saved);
public EquipResult<S> equip(Position p,S source);
public Optional<S> unequip(Position p);
public boolean applyDamage(Position p,Function<S,S> damage);
public void tick();
public List<S> death(boolean keepInventory,boolean allowOverrides);
public void deathTo(boolean keepInventory, boolean allowOverrides, java.util.function.Predicate<S> drop);
```

## StackAdapter

Package: `studio.kaviq.kaviqaccessories.api.inventory`.

```java
public interface StackAdapter<S>;
S copy(S stack);
boolean isEmpty(S stack);
int count(S stack);
AccessoryId itemId(S stack);
boolean isReserved(S stack);
S withCount(S stack, int count);
```

## AccessoryActionRegistry

Package: `studio.kaviq.kaviqaccessories.api.registry`.

```java
public final class AccessoryActionRegistry;
public AccessoryActionRegistry(SlotRegistry slots, AccessoryRegistry accessories);
public List<ActionBinding> bindings();
public Optional<ActiveAbility> findAbility(AccessoryId item, SlotReference ref);
```

## AccessoryRegistry

Package: `studio.kaviq.kaviqaccessories.api.registry`.

```java
public final class AccessoryRegistry;
public synchronized AccessoryDefinition register(AccessoryDefinition accessory);
public synchronized Optional<AccessoryDefinition> find(AccessoryId item);
public synchronized List<AccessoryDefinition> values();
```

## SlotGroupRegistry

Package: `studio.kaviq.kaviqaccessories.api.registry`.

```java
public final class SlotGroupRegistry;
public synchronized SlotGroup register(SlotGroup group);
public synchronized Optional<SlotGroup> find(AccessoryId id);
public synchronized List<SlotGroup> values();
```

## SlotRegistry

Package: `studio.kaviq.kaviqaccessories.api.registry`.

```java
public interface SlotRegistry;
SlotType register(SlotType type);
Optional<SlotType> find(AccessoryId id);
boolean contains(AccessoryId id);
List<SlotType> values();
int size();
```

## ActiveSlotGroup

Package: `studio.kaviq.kaviqaccessories.api.slot`.

```java
public record ActiveSlotGroup(SlotGroup group, List<SlotType> slots);
```

## BuiltinSlotGroups

Package: `studio.kaviq.kaviqaccessories.api.slot`.

```java
public final class BuiltinSlotGroups;
public static final AccessoryId HEAD = id("head");
public static final AccessoryId BODY = id("body");
public static final AccessoryId HANDS = id("hands");
public static final AccessoryId FEET = id("feet");
public static final AccessoryId GENERAL = id("general");
public static SlotGroupRegistry createRegistry();
```

## BuiltinSlots

Package: `studio.kaviq.kaviqaccessories.api.slot`.

```java
public final class BuiltinSlots;
public static final AccessoryId HEAD = AccessoryAPI.id("head");
public static final AccessoryId FACE = AccessoryAPI.id("face");
public static final AccessoryId NECKLACE = AccessoryAPI.id("necklace");
public static final AccessoryId BACK = AccessoryAPI.id("back");
public static final AccessoryId CAPE = AccessoryAPI.id("cape");
public static final AccessoryId BRACELET = AccessoryAPI.id("bracelet");
public static final AccessoryId RING = AccessoryAPI.id("ring");
public static final AccessoryId GLOVES = AccessoryAPI.id("gloves");
public static final AccessoryId BELT = AccessoryAPI.id("belt");
public static final AccessoryId ANKLET = AccessoryAPI.id("anklet");
public static final AccessoryId CHARM = AccessoryAPI.id("charm");
public static synchronized void initialize();
```

## SlotGroup

Package: `studio.kaviq.kaviqaccessories.api.slot`.

```java
public record SlotGroup(AccessoryId id, int order);
public String translationKey();
```

## SlotLayout

Package: `studio.kaviq.kaviqaccessories.api.slot`.

```java
public final class SlotLayout;
public static List<ActiveSlotGroup> activeGroups( SlotRegistry slots, SlotGroupRegistry groups, AccessoryRegistry accessories );
```

## SlotReference

Package: `studio.kaviq.kaviqaccessories.api.slot`.

```java
public record SlotReference(AccessoryId type, int index);
```

## SlotType

Package: `studio.kaviq.kaviqaccessories.api.slot`.

```java
public record SlotType( AccessoryId id, AccessoryId group, int amount, int order, boolean cosmeticSupported );
public static final int MAX_BASE_AMOUNT = 64;
public static Builder builder(AccessoryId id);
public String translationKey();
public static final class Builder;
public Builder group(AccessoryId group);
public Builder amount(int amount);
public Builder order(int order);
public Builder cosmeticSupported(boolean value);
public SlotType build();
```

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
