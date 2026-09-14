# Making an Upgrade

An upgrade is one entry in the `craftorio:upgrade` datapack registry (`CraftorioUpgrade.REGISTRY_KEY`) — a node in the skill tree the player unlocks with points. There are two families: **datagen** upgrade types, which apply a declared numeric value automatically, and **manual** upgrade types, which run your own code once when unlocked.

> ## Use the in-game Skill Tree Creator instead of typing this by hand
>
> Everything on this page — the tree shape, every field on every upgrade, even the on-screen position of each node — can be built visually in creative mode: Craftorio hub → Dev Tools → **Create Skill Tree** (a whole new tree) or **Edit Skill Tree** (loads the live registered tree, including Craftorio's own, for you to extend). Drag out nodes, drag a link from a node's connector onto its parent, fill in the same Target/Operation/Value fields this page documents, and hit Generate for either a pasteable Java snippet shaped exactly like the bootstraps below, or a ready-to-drop-in JSON file with no Java at all.
>
> This is the recommended way to build an upgrade tree, full stop — not a shortcut for people who don't want to learn the Java. The rest of this page still matters even if you never hand-write a bootstrap yourself: it's what the generated code and JSON actually mean, and manual (`ActionUpgrade`) upgrades still need a real Java class, since they run your own code on unlock — Dev Tools can only emit a labeled placeholder for those (see [Dev Tools](Dev-Tools.md#manual-upgrades-need-you-to-fill-in-one-blank) for exactly what that placeholder looks like and what you do with it). See [Dev Tools](Dev-Tools.md#the-skill-tree-creator) for the full walkthrough.

## The upgrade *type* registry

Before an upgrade *instance* can be registered, its Java *class* needs a `MapCodec` entry in `CraftorioUpgradeTypes`:

```java
public static final Supplier<MapCodec<HealthUpgrade>> HEALTH =
        TYPES.register("health", () -> HealthUpgrade.CODEC);
```

Every upgrade class's `codec()` method points back at its own entry here. This is a separate concern from registering an actual upgrade *instance* in a bootstrap — think of `CraftorioUpgradeTypes` as "what kinds of upgrades exist" and the bootstrap as "which specific upgrades are placed in the tree." **A new upgrade Java class always needs exactly one line added here**; a new upgrade *instance* of an existing class does not.

## Datagen upgrades — declare a value, get automatic behavior

### `CraftorioModifierUpgrade` — the generic case

Most upgrades just add or multiply a number into one of Craftorio's existing formulas. `ModifierTarget` is the list of formulas that read these upgrades; `UpgradeOperation` is `ADD` or `MULTIPLY`:

```java
CraftorioModifierUpgrade.of(builder, ModifierTarget.MULTIPLIER, UpgradeOperation.ADD, 0.1)
```

This upgrade doesn't do anything on unlock by itself — instead, every place in Craftorio that cares about a `ModifierTarget` calls `CraftorioMisc.getUpgradeModifierSum(player, target, operation)`, which walks every upgrade the player has unlocked, sums up every `CraftorioModifierUpgrade` matching that target/operation, and folds the result in at the point of use:

```java
multiplier += getUpgradeModifierSum(player, ModifierTarget.MULTIPLIER, UpgradeOperation.ADD);
float multiplyFactor = (float) (1.0 + getUpgradeModifierSum(player, ModifierTarget.MULTIPLIER, UpgradeOperation.MULTIPLY));
```

**If your addon needs a brand-new formula that upgrades should be able to modify** (not one of the existing `ModifierTarget` values), you can't add to Craftorio's enum from outside — but you can add your own custom `ModifierTarget`-shaped system entirely in your own addon: define your own enum, your own sum helper mirroring `getUpgradeModifierSum`, and register `CraftorioModifierUpgrade` instances against Craftorio's *existing* enum only where you want to tap into a formula Craftorio itself already reads.

See [Modifier Targets](Modifier-Targets.md) for a full catalog of every existing `ModifierTarget` — what it affects, which of two different combination formulas it uses (they're not all the same), and a real working example of each.

### `CraftorioAttributeUpgrade` — vanilla attribute upgrades

For upgrades that modify a vanilla `Attribute` (max health, movement speed, attack damage, etc.), extend `CraftorioAttributeUpgrade` instead — it applies a permanent `AttributeModifier` automatically on unlock:

```java
@Override
public void onUnlock(ServerPlayer player, ResourceLocation id) {
    AttributeInstance instance = player.getAttribute(getAttribute());
    if (instance == null) return;
    AttributeModifier.Operation op = operation == UpgradeOperation.ADD
            ? AttributeModifier.Operation.ADD_VALUE
            : AttributeModifier.Operation.ADD_MULTIPLIED_BASE;
    instance.addOrReplacePermanentModifier(new AttributeModifier(id, value, op));
}
```

The only thing a concrete subclass needs to provide is which attribute it targets. Here's the entire `HealthUpgrade` class — this is the complete boilerplate for a new attribute-based upgrade type:

```java
public class HealthUpgrade extends CraftorioAttributeUpgrade {

    public static final MapCodec<HealthUpgrade> CODEC = Common.CODEC.xmap(
            c -> new HealthUpgrade(c.name(), c.icon(), c.parent().orElse(null), c.description(), c.cost(), c.operation(), c.value()),
            h -> new Common(h.getNameKey(), h.getIcon(), h.getParent(), h.getDescriptionKey(), h.getCost(), h.getOperation(), h.getValue())
    );

    public HealthUpgrade(String name, ResourceLocation icon, ResourceLocation parent, String description, BigInteger cost, UpgradeOperation operation, double value) {
        super(name, icon, parent, description, cost, operation, value);
    }

    public static HealthUpgrade of(CraftorioUpgrade.Builder builder, UpgradeOperation operation, double value) {
        return of(builder, operation, value, HealthUpgrade::new);
    }

    @Override
    protected Holder<Attribute> getAttribute() { return Attributes.MAX_HEALTH; }

    @Override
    public MapCodec<? extends CraftorioUpgrade> codec() { return CraftorioUpgradeTypes.HEALTH.get(); }
}
```

To add a new attribute-based upgrade type of your own (say, a knockback-resistance upgrade), copy this pattern: override `getAttribute()` with `Attributes.KNOCKBACK_RESISTANCE`, point `codec()` at a new `CraftorioUpgradeTypes` entry you add, done.

## Manual upgrades — `ActionUpgrade`

For anything that isn't "add/multiply a declared number," extend `ActionUpgrade` and override `activateFunction()`:

```java
public abstract class ActionUpgrade extends CraftorioUpgrade {
    public void activateFunction() { }

    @Override
    public void onUnlock(ServerPlayer player, ResourceLocation id) {
        activateFunction();
    }
}
```

`AdvancementMultiplierUpgrade` is a real example that does real work in `activateFunction()`-equivalent code — on unlock it retroactively scans every advancement the player has already completed and grants the matching multiplier bonus for each one, a one-time bulk effect that wouldn't make sense as a simple declared value:

```java
@Override
public void onUnlock(ServerPlayer player, ResourceLocation id) {
    activateFunction();
    for (AdvancementHolder advancement : player.server.getAdvancements().getAllAdvancements()) {
        AdvancementProgress progress = player.getAdvancements().getOrStartProgress(advancement);
        if (!progress.isDone()) continue;
        double multiplierBonus = CraftorioAdvancementMultipliers.getMultiplier(advancement.id().toString());
        CraftorioMisc.addAdvancementMultiplierBonus(player, multiplierBonus);
    }
}
```

Other `ActionUpgrade` subclasses (like `SinkValueScalingUpgrade`) are pure **unlock gates** with no `onUnlock` side effect at all — the corresponding feature elsewhere in the codebase checks `CraftorioMisc.hasUnlockedUpgrade(player, Craftorio.prefix("sink_value_scaling"))` directly by id before applying its bonus, rather than the upgrade doing anything itself on unlock. Either style is valid: do the work in `activateFunction()`/`onUnlock`, or just check the id later wherever the feature lives.

The boilerplate for a plain gate-style `ActionUpgrade` is minimal — no extra constructor parameters needed since `ActionUpgrade` carries no fields of its own beyond the base `CraftorioUpgrade` ones. This is the real, live [`ExampleManualUpgrade.java`](https://github.com/CrimsonCrips/CraftorioTemplate/blob/master/src/main/java/org/crimsoncrips/craftoriotemplate/skill_tree/ExampleManualUpgrade.java) — unlike the pure-gate examples above, this one *does* override `onUnlock` directly instead of `activateFunction()`, since broadcasting to every online player needs `player.getServer()`, which the no-argument `activateFunction()` has no access to:

```java
public class ExampleManualUpgrade extends ActionUpgrade {

    public static final MapCodec<ExampleManualUpgrade> CODEC = Common.CODEC.xmap(
            c -> new ExampleManualUpgrade(c.name(), c.icon(), c.parent().orElse(null), c.description(), c.cost()),
            u -> new Common(u.getNameKey(), u.getIcon(), u.getParent(), u.getDescriptionKey(), u.getCost())
    );

    public ExampleManualUpgrade(String name, ResourceLocation icon, ResourceLocation parent, String description, BigInteger cost) {
        super(name, icon, parent, description, cost);
    }

    public static ExampleManualUpgrade of(CraftorioUpgrade.Builder builder) {
        return new ExampleManualUpgrade(builder.getName(), builder.getIcon(), builder.getParent(), builder.getDescription(), builder.getCost());
    }

    @Override
    public void onUnlock(ServerPlayer player, ResourceLocation id) {
        for (ServerPlayer target : player.getServer().getPlayerList().getPlayers()) {
            target.sendSystemMessage(Component.literal("Hello"));
        }
    }

    @Override
    public MapCodec<? extends CraftorioUpgrade> codec() {
        return CraftorioTemplateUpgradeTypes.HELLO.get();
    }
}
```

`CraftorioTemplateUpgradeTypes.HELLO` is that new upgrade *type*'s own `TYPES` registration, following exactly the pattern from the section above — see [`CraftorioTemplateUpgradeTypes.java`](https://github.com/CrimsonCrips/CraftorioTemplate/blob/master/src/main/java/org/crimsoncrips/craftoriotemplate/skill_tree/CraftorioTemplateUpgradeTypes.java):

```java
public class CraftorioTemplateUpgradeTypes {

    public static final DeferredRegister<MapCodec<? extends CraftorioUpgrade>> TYPES =
            DeferredRegister.create(CraftorioUpgrade.TYPE_REGISTRY_KEY, Craftoriotemplate.MODID);

    public static final Supplier<MapCodec<ExampleManualUpgrade>> HELLO =
            TYPES.register("hello", () -> ExampleManualUpgrade.CODEC);
}
```

`TYPES.register(modEventBus)` needs calling once, in the mod constructor, the same way `CraftorioUpgradeTypes.TYPES.register(modEventBus)` is called in Craftorio's own — omitting it means `HELLO.get()` throws at registry-bake time, since the `MapCodec` never actually gets added to the type registry.

## The bootstrap, and how it functions

The template's real, live upgrade bootstrap is [`CraftorioTemplateUpgradeBootstrap.java`](https://github.com/CrimsonCrips/CraftorioTemplate/blob/master/src/main/java/org/crimsoncrips/craftoriotemplate/datagen/CraftorioTemplateUpgradeBootstrap.java) — it registers 26 upgrades this way, including one example per `ModifierTarget` (see [Modifier Targets](Modifier-Targets.md)) and one per attribute upgrade type.

An upgrade bootstrap uses `CraftorioUpgrade.builder()` rather than a raw constructor, because the builder is what lets you chain a `.parent(...)` reference:

```java
public static void bootstrap(BootstrapContext<CraftorioUpgrade> context) {
    Holder.Reference<CraftorioUpgrade> root = CraftorioUpgrade.builder()
            .name("misc.craftorio.upgrade_root")
            .icon(DEFAULT_ICON)
            .description("misc.craftorio.upgrade_root_description")
            .cost(0)
            .save(context, id("root"), b -> CraftorioModifierUpgrade.of(b, ModifierTarget.MULTIPLIER, UpgradeOperation.ADD, 0));

    Holder.Reference<CraftorioUpgrade> health1 = CraftorioUpgrade.builder()
            .name("misc.craftorio.upgrade_health_1")
            .icon(DEFAULT_ICON)
            .parent(root)
            .description("misc.craftorio.upgrade_health_1_description")
            .cost(1000)
            .save(context, id("health_1"), b -> HealthUpgrade.of(b, UpgradeOperation.ADD, 2.0));

    CraftorioUpgrade.builder()
            .name("misc.craftorio.upgrade_health_2")
            .icon(DEFAULT_ICON)
            .parent(health1)
            .description("misc.craftorio.upgrade_health_2_description")
            .cost(10000)
            .save(context, id("health_2"), b -> HealthUpgrade.of(b, UpgradeOperation.ADD, 3.0));
}
```

`Builder.save(context, id, factory)` does two things: it calls `context.register(key, factory.apply(this))` (same `context.register` job as the other two registries), and it returns the `Holder.Reference` that was just registered — which you can then pass straight into `.parent(...)` for the next upgrade, chaining as deep a tree as you like (`root → health1 → health2` is a 2-deep chain; Craftorio itself goes 3 deep for `root → contractCompletionScaling → contractCompletionMultPerContract1`). An upgrade with no `.parent(...)` call becomes a root node of its own separate tree.

Manual (`ActionUpgrade`) upgrades slot into the same bootstrap identically — since their `of(Builder)` factory takes no extra arguments, you can pass the method reference directly:

```java
CraftorioUpgrade.builder()
        .name("misc.craftorio.upgrade_sink_value_scaling")
        .icon(DEFAULT_ICON)
        .parent(root)
        .description("misc.craftorio.upgrade_sink_value_scaling_description")
        .cost(10000)
        .save(context, id("sink_value_scaling"), SinkValueScalingUpgrade::of);
```

## Positioning a node in the tree — `.position(x, y)`

By default the skill tree screen lays every node out for you, radially, purely from the parent/child shape described below — you never need to think about coordinates. But `Builder` also has an optional `.position(x, y)` call, which pins a node to an exact spot instead of letting the auto-layout place it:

```java
CraftorioUpgrade.builder()
        .name("misc.craftorio.upgrade_health_1")
        .icon(DEFAULT_ICON)
        .parent(root)
        .description("misc.craftorio.upgrade_health_1_description")
        .cost(1000)
        .position(285.3, 145.4)
        .save(context, id("health_1"), b -> HealthUpgrade.of(b, UpgradeOperation.ADD, 2.0));
```

A few rules worth knowing before you reach for this yourself:

- **Omit it and you get the automatic radial layout**, exactly as before — `.position(...)` is purely opt-in. Internally this is the same as leaving `x`/`y` at their default `0.0, 0.0`, which is indistinguishable from "unset": a non-root node sitting at exactly `(0, 0)` is treated as not having a manual position and falls back to the auto-layout, so there's no way to deliberately pin a non-root node to the exact center — only the root can legitimately sit there.
- **A root node (no `.parent(...)`) is always forced to `(0, 0)`**, unconditionally, regardless of what you pass to `.position(...)` — both in the real skill tree screen and in the Skill Tree Creator's editor, where a loaded root is drag-locked so it can't be moved at all. This is a deliberate, hard-coded rule, not a default you can override.
- This is exactly what the Skill Tree Creator writes for you automatically. Every node you drag on that screen gets its canvas `x`/`y` baked into the exported code or JSON the moment you hit Generate — you never type coordinates by hand unless you're editing a hand-written bootstrap directly. If you're laying out a tree yourself in Java, the fastest way to get sane numbers is still to build it once in the Creator and copy what it generates.
- On the JSON side this shows up as two more optional fields, `"x"` and `"y"`, on every upgrade type (including manual ones) — omitted whenever they're at the default `0.0`, so old JSON written before this feature existed still loads identically.

## How a new upgrade appears in the tree — automatically

The skill tree screen does not have a separate list of "known" upgrades to update. Every time it opens, it reads the *entire live registry* and lays itself out from scratch:

```java
Registry<CraftorioUpgrade> registry = this.minecraft.level.registryAccess().registryOrThrow(CraftorioUpgrade.REGISTRY_KEY);
Map<ResourceLocation, List<ResourceLocation>> children = new HashMap<>();
List<ResourceLocation> roots = new ArrayList<>();

for (Holder.Reference<CraftorioUpgrade> holder : registry.holders().toList()) {
    ResourceLocation id = holder.key().location();
    CraftorioUpgrade upgrade = holder.value();
    Optional<ResourceLocation> parent = upgrade.getParent();
    if (parent.isPresent()) {
        children.computeIfAbsent(parent.get(), k -> new ArrayList<>()).add(id);
    } else {
        roots.add(id);
    }
}
```

It groups every upgrade by its `getParent()`, finds the roots (upgrades with no parent), and recursively lays out each branch radially outward — unless a node has a manual `.position(x, y)` set (previous section), in which case that position wins instead of the computed radial spot. **As long as your upgrade is registered with a `.parent(...)` pointing at any existing upgrade (Craftorio's or your own), it appears in the tree with no separate UI registration step.** Point it at Craftorio's own `root` (or any other node) to attach your addon's whole tree onto Craftorio's, or omit `.parent(...)` entirely to start a new, independent tree of your own.

## Unlocking — validated server-side

When a player clicks purchase, the client sends `UnlockUpgradePacket(upgradeId)`. The server handler re-validates everything rather than trusting the client:

```java
if (CraftorioMisc.hasUnlockedUpgrade(player, message.upgradeId)) return;

if (upgrade.getParent().isPresent() && !CraftorioMisc.hasUnlockedUpgrade(player, upgrade.getParent().get())) {
    player.sendSystemMessage(Component.translatable("misc.craftorio.upgrade_locked_tooltip").withStyle(ChatFormatting.RED));
    return;
}

BigInteger cost = upgrade.getCost();
if (CraftorioMisc.getPoints(player).compareTo(cost) < 0) {
    player.sendSystemMessage(Component.translatable("misc.craftorio.not_enough_points").withStyle(ChatFormatting.RED));
    return;
}

CraftorioMisc.setPoints(points.subtract(cost), player);
CraftorioMisc.unlockUpgrade(player, message.upgradeId);
upgrade.onUnlock(player, message.upgradeId);
```

This is why the parent-lock check matters even though the client UI already greys out locked nodes — a modified client can't skip ahead, since the parent's unlock state is re-checked here before `onUnlock` ever runs.

## Adding your own upgrades from this addon

This exact code is live in the template project at [`CraftorioTemplateUpgradeBootstrap.java`](https://github.com/CrimsonCrips/CraftorioTemplate/blob/master/src/main/java/org/crimsoncrips/craftoriotemplate/datagen/CraftorioTemplateUpgradeBootstrap.java) — it compiles and runs `runData` successfully:

```java
public static void bootstrap(BootstrapContext<CraftorioUpgrade> context) {
    ResourceKey<CraftorioUpgrade> craftorioRoot = ResourceKey.create(CraftorioUpgrade.REGISTRY_KEY, Craftorio.prefix("root"));

    CraftorioUpgrade.builder()
            .name("misc.craftoriotemplate.upgrade_example_upgrade")
            .icon(DEFAULT_ICON)
            .parent(craftorioRoot.location())
            .description("misc.craftoriotemplate.upgrade_example_upgrade_description")
            .cost(5000)
            .save(context, ResourceLocation.fromNamespaceAndPath(Craftoriotemplate.MODID, "example_upgrade"),
                    b -> CraftorioModifierUpgrade.of(b, ModifierTarget.MULTIPLIER, UpgradeOperation.ADD, 0.15));
}
```

Two easy-to-get-wrong details, both caught by actually compiling this: `Builder.parent(...)` only accepts a `Holder.Reference<CraftorioUpgrade>` or a plain `ResourceLocation` — not a `ResourceKey` — so a `ResourceKey` you built yourself (like `craftorioRoot` here, since Craftorio's `root` upgrade was registered in a bootstrap you don't have a `Holder.Reference` for) needs `.location()` first. And `Builder.save(...)`'s second argument is a plain `ResourceLocation`, not a `ResourceKey` — `save` builds the `ResourceKey` internally from the registry it already knows about.

Wire this into your own `RegistrySetBuilder` the same way as the other two registries, and your upgrade appears attached directly onto Craftorio's own tree.

The real bootstrap doesn't stop there — right after this, it captures the `Holder.Reference` this `.save(...)` call returns and parents the `Greeter` manual upgrade from the previous section onto it (`.parent(exampleUpgrade)` instead of `.parent(craftorioRoot.location())`), then registers one more upgrade per `ModifierTarget` and per attribute upgrade type — 26 in total. See [Modifier Targets](Modifier-Targets.md) for that full catalog with real code and JSON for each one.

## What datagen actually produces

`health_1`, a `CraftorioAttributeUpgrade` subclass (`HealthUpgrade`) — note `type` names the upgrade *type* id (`craftorio:health`, from `CraftorioUpgradeTypes`), while `parent` names the *instance* id of another upgrade (`craftorio:root`):

```json
{
  "type": "craftorio:health",
  "parent": "craftorio:root",
  "cost": "1000",
  "description": "misc.craftorio.upgrade_health_1_description",
  "icon": "craftorio:textures/gui/default_contract_icon.png",
  "name": "misc.craftorio.upgrade_health_1",
  "operation": "ADD",
  "value": 2.0
}
```

`multiplier_1`, a plain `CraftorioModifierUpgrade` — one extra field (`target`) compared to `HealthUpgrade`'s JSON, since the generic modifier type needs to say *which* formula it feeds into:

```json
{
  "type": "craftorio:modifier",
  "parent": "craftorio:root",
  "cost": "5000",
  "description": "misc.craftorio.upgrade_multiplier_1_description",
  "icon": "craftorio:textures/gui/default_contract_icon.png",
  "name": "misc.craftorio.upgrade_multiplier_1",
  "operation": "ADD",
  "target": "MULTIPLIER",
  "value": 0.1
}
```

`sink_value_scaling`, an `ActionUpgrade` — no `operation`/`value`/`target` at all, since `ActionUpgrade.Common`'s codec only carries the five base fields every upgrade has, plus the optional `x`/`y` position pair from the previous section — both omitted below since this node never had `.position(...)` called on it, so they're sitting at their default `(0, 0)`:

```json
{
  "type": "craftorio:sink_value_scaling",
  "parent": "craftorio:root",
  "cost": "10000",
  "description": "misc.craftorio.upgrade_sink_value_scaling_description",
  "icon": "craftorio:textures/gui/default_contract_icon.png",
  "name": "misc.craftorio.upgrade_sink_value_scaling"
}
```

This is the clearest illustration of the datagen/manual split from earlier in this page: a `CraftorioModifierUpgrade` or `CraftorioAttributeUpgrade` JSON always carries the numeric payload that makes it self-sufficient at runtime, while an `ActionUpgrade` JSON is just an id, a cost, and a tree position — all of its actual behavior lives in Java code (`activateFunction()`, or a `hasUnlockedUpgrade` check elsewhere), not in the generated data.
