# Data Maps

Contracts, effects, and upgrades are all *datapack registries* — separate JSON-backed lists of whole objects. Item/effect/enchantment **point values** work differently: they're a real [NeoForge Data Map](https://docs.neoforged.net/docs/datamaps/), which attaches a single value directly onto an *existing* vanilla or modded registry entry (an `Item`, a `MobEffect`, an `Enchantment`) rather than registering a new object of its own.

## Declaration

Craftorio declares its data maps in `CraftorioDataMaps.java`:

```java
public static final DataMapType<Item, String> POINT_VALUE = DataMapType.builder(
                ResourceLocation.fromNamespaceAndPath(Craftorio.MODID, "point_value"),
                Registries.ITEM,
                ExtraCodecs.NON_EMPTY_STRING)
        .synced(ExtraCodecs.NON_EMPTY_STRING, false)
        .build();

public static void registerDataMaps(RegisterDataMapTypesEvent event) {
    event.register(POINT_VALUE);
    event.register(EFFECT_POINT_VALUE);
    event.register(ENCHANTMENT_POINT_VALUE);
}
```

The value type is `String`, not a number — this lets point values use the mod's scientific-notation parsing (`"1e4"` etc.) for very large numbers, the same way the server config's `STARTING_POINTS` does.

> **Heads up:** Craftorio also *declares* `ADVANCEMENT_POINT_VALUE` and `ADVANCEMENT_MULTIPLIER_VALUE` as `DataMapType` objects, but never passes them to `event.register(...)`. Advancement points are actually read through a separate, hand-rolled `SimpleJsonResourceReloadListener` (`CraftorioAdvancementPoints`) that parses the same JSON shape manually and does a flat overwrite per key — not the real data map merge behavior described below. If you're overriding an advancement's point value, the mechanism differs from items/effects/enchantments even though the JSON looks identical. Everything below applies to `POINT_VALUE`, `EFFECT_POINT_VALUE`, and `ENCHANTMENT_POINT_VALUE`, which are genuinely registered.

## Reading a value

Any code (yours or Craftorio's) reads a data map value straight off the registry holder:

```java
String value = itemStack.getItem().builtInRegistryHolder().getData(CraftorioDataMaps.POINT_VALUE);
```

`getData(...)` returns `null` if nothing set a value for that item — Craftorio's own `checkValue` falls back to `BigInteger.ZERO` in that case.

## Writing values in datagen

You don't hand-write the JSON — you use `DataMapProvider`, the same as Craftorio's own `CraftorioPointsDeterminer`. This exact class is live at [`CraftorioTemplatePointsProvider.java`](https://github.com/CrimsonCrips/CraftorioTemplate/blob/master/src/main/java/org/crimsoncrips/craftoriotemplate/datagen/CraftorioTemplatePointsProvider.java):

```java
public class CraftorioTemplatePointsProvider extends DataMapProvider {

    public CraftorioTemplatePointsProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> lookupProvider) {
        super(output, lookupProvider);
    }

    @Override
    protected void gather(HolderLookup.Provider provider) {
        Builder<String, Item> pointValue = this.builder(CraftorioDataMaps.POINT_VALUE);
        // entries go here
    }

    @Override
    public String getName() {
        return "CraftorioTemplate Data Maps";
    }
}
```

(Use `gather(HolderLookup.Provider provider)`, not the older no-argument `gather()` — the latter still compiles but is deprecated. `getName()` is optional but gives your provider a distinct label in the `runData` build log instead of the generic "Data Maps" every `DataMapProvider` uses by default.)

Register it as a normal datagen provider in your `GatherDataEvent` handler — no `RegistrySetBuilder` needed here, data maps aren't registry entries themselves:

```java
event.getGenerator().addProvider(event.includeServer(), new CraftorioTemplatePointsProvider(output, provider));
```

### `Builder.add(...)` and the JSON it produces

```java
Builder<T, R> add(Holder<R> object, T value, boolean replace, ICondition... conditions)
Builder<T, R> add(ResourceLocation id, T value, boolean replace, ICondition... conditions)
Builder<T, R> add(TagKey<R> tag, T value, boolean replace, ICondition... conditions)
```

Passing `replace = false` (Craftorio's own datagen always does this) produces a plain value in the JSON:

```json
{
  "values": {
    "minecraft:diamond": "120"
  }
}
```

Passing `replace = true` produces the object form instead:

```json
{
  "values": {
    "minecraft:diamond": { "value": "999", "replace": true }
  }
}
```

For a plain (non-`Advanced`) `DataMapType` like `POINT_VALUE` — which is what Craftorio uses — that per-entry `replace` flag doesn't actually change anything: when two data packs both set a value for the same item, NeoForge's default merge behavior always takes whichever one it resolves *last*, regardless of the flag. The `replace` flag only matters for an `AdvancedDataMapType` configured with a custom merger (for example one that would otherwise *combine* two list values instead of overwriting) — Craftorio doesn't use `AdvancedDataMapType` for point values, so you can leave `replace` as `false` and it behaves identically either way.

## Addition — giving a value to an item that has none

"Addition" just means: the item has no existing `craftorio:point_value` entry from any loaded pack, so there's nothing to conflict with. This is the normal case for your addon's own new items, or for a *third* mod's items that Craftorio itself never assigned a value to. `create:brass_ingot` is a real example of the latter — Craftorio's own `CraftorioExternalPointsDeterminer` sets up the machinery to assign Create items point values but currently has every line commented out, so no Create item has a value yet.

## Replacement — overriding a value Craftorio already assigned

"Replacement" means targeting an item that **already** has a `craftorio:point_value` entry — most commonly a vanilla item, since Craftorio assigns point values to most of the vanilla item set out of the box (`minecraft:diamond` is `"120"` by default).

Both together, exactly as they appear in the live `CraftorioTemplatePointsProvider.gather(...)`:

```java
@Override
protected void gather(HolderLookup.Provider provider) {
    Builder<String, Item> pointValue = this.builder(CraftorioDataMaps.POINT_VALUE);

    pointValue.add(ResourceLocation.fromNamespaceAndPath("create", "brass_ingot"), "300", false);

    pointValue.add(Items.DIAMOND.builtInRegistryHolder(), "9999", false);
}
```

Note `Items.DIAMOND` on its own is a plain `Item`, not a `Holder<Item>` — `Builder.add(...)` needs one of `Holder<Item>` / `ResourceLocation` / `ResourceKey<Item>` / `TagKey<Item>`, so a vanilla `Items.X` constant needs `.builtInRegistryHolder()` first. Registering an item you don't own (`create:brass_ingot`, by raw `ResourceLocation` since you don't have a Java reference to Create's item) works exactly the same way — there's nothing special about owning the item you're assigning a value to.

Running `runData` on this produces exactly what you'd expect from the two calls above:

```json
{
  "values": {
    "create:brass_ingot": "300",
    "minecraft:diamond": "9999"
  }
}
```

**This generates `data/craftorio/data_maps/item/point_value.json`** — not `data/<your_modid>/...`. Unlike contracts/effects/upgrades (where `DatapackBuiltinEntriesProvider` explicitly splits output by contributing namespace), `DataMapProvider`'s output path is always derived from the data map *type's own declared id* (`craftorio:point_value`), regardless of whose datagen populated it. Verified directly: running this exact provider from a separate addon project produces a file at that same `craftorio`-namespaced path inside the addon's own `src/generated/resources` — a completely different file on disk than Craftorio's own copy, since they live in separate projects/JARs.

This is intentional, not a bug: once packaged, your mod's JAR and Craftorio's JAR each contain their own file at that identical internal path (`data/craftorio/data_maps/item/point_value.json`). Minecraft's resource system stacks same-path files across different JARs rather than letting one silently replace the other — `DataMapLoader` reads every JAR's copy as a list and merges their entries using the rules described above, rather than picking just one. So both mods' entries survive; your `minecraft:diamond` override wins per the last-processed-wins merge rule, no special JSON field required for the common case.

Just don't try to redirect this to your own namespace manually (e.g. by hand-building a `data/<your_modid>/data_maps/item/point_value.json`) expecting it to merge the same way — the data map loader matches files by combining the file's own namespace with the data map's path, so a file under your namespace would resolve to a *different* id (`<your_modid>:point_value`) that nothing has registered, and get silently ignored with a log warning.

`EFFECT_POINT_VALUE` (keyed on `MobEffect`) and `ENCHANTMENT_POINT_VALUE` (keyed on `Enchantment`) work identically — same `Builder<String, R>` API, same addition/replacement behavior, just a different registry type.

## Craftorio's own file, for comparison

A single `DataMapProvider` writes one JSON file per data map, no matter how many `.add(...)` calls you made — every entry lands in the same file's `values` object. Here's a real excerpt of Craftorio's own generated `data/craftorio/data_maps/item/point_value.json`, produced from hundreds of `addItemValue(...)` calls in `CraftorioPointsDeterminer`:

```json
{
  "values": {
    "#c:concrete_powders": "2",
    "#c:dyes": "2",
    "#craftorio:copper": "135",
    "minecraft:diamond": "120",
    "minecraft:gold_ingot": "40"
  }
}
```

Tag-keyed entries (from `pointValue.add(TagKey<Item>, ...)`) serialize with a `#` prefix exactly like tag references anywhere else in Minecraft's data format; plain item entries are just their id. Craftorio's own file and your addon's file (both landing at the same `data/craftorio/data_maps/item/point_value.json` path, but in separate JARs, per the explanation above) are never one shared file you'd hand-edit — they stay two independent files on disk right up until NeoForge stacks and merges them at runtime.
