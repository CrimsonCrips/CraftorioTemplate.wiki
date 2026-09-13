# CraftorioTemplate Wiki

This is an example mod for [Craftorio](https://github.com/CrimsonCrips/Craftorio), showing how to add your own content to it from a separate mod — no fork required.

Most pieces of addable content in Craftorio (contracts, effects, upgrades) are stored in a **NeoForge datapack registry**. That means your addon doesn't need to touch Craftorio's source at all: you write your own datagen classes that register entries under Craftorio's registry keys, and NeoForge merges your JSON output with Craftorio's own at load time, exactly the way vanilla merges recipes or loot tables contributed by different mods.


## Pages

- [Making a Contract](Making-a-Contract.md) — bounty items, data-component matching, rewards, punishments, the contract bootstrap.
- [Making an Effect](Making-an-Effect.md) — the three effect types, the `unobtainable` flag, the effect bootstraps.
- [Making an Upgrade](Making-an-Upgrade.md) — datagen (`CraftorioModifierUpgrade`, attribute upgrades) vs. manual (`ActionUpgrade`) upgrade types, and how a new upgrade shows up in the skill tree automatically.
- [Data Maps](Data-Maps.md) — how Craftorio assigns point values to items/effects/enchantments via real NeoForge Data Maps, with worked addition and replacement examples.

## The shared pattern

All three registries (`CraftorioContract`, `CraftorioEffects`, `CraftorioUpgrade`) are wired into Craftorio's own datagen the same way, in `CraftorioDatagen.java`:

```java
RegistrySetBuilder registryBuilder = new RegistrySetBuilder()
        .add(CraftorioEffects.REGISTRY_KEY, context -> { ... })
        .add(CraftorioContract.REGISTRY_KEY, CraftorioContractBootstrap::bootstrap)
        .add(CraftorioUpgrade.REGISTRY_KEY, CraftorioUpgradeBootstrap::bootstrap);

generator.addProvider(event.includeServer(),
        new DatapackBuiltinEntriesProvider(output, provider, registryBuilder, Set.of(Craftorio.MODID)));
```

