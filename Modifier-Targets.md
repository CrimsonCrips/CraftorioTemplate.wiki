# Modifier Targets

[Making an Upgrade](Making-an-Upgrade.md) covers the mechanics of `CraftorioModifierUpgrade` — one generic Java class parametrized by a `ModifierTarget` enum value and an `UpgradeOperation` (`ADD` or `MULTIPLY`). This page catalogs every `ModifierTarget` that currently exists, what it actually affects, and how the ADD/MULTIPLY values combine at the point of use — with a real, working example of each pulled directly from `CraftorioTemplateUpgradeBootstrap.java`.

> **Don't want to type any of this out?** Every row below can be built in-game instead — open the Skill Tree Creator (creative mode, Craftorio hub → Dev Tools → Create Skill Tree or Edit Skill Tree), pick the target from the same dropdown this page documents, and hit Generate for a pasteable Java snippet or a drop-in JSON file. See [Dev Tools](Dev-Tools.md#the-skill-tree-creator) — it's the fastest way to experiment with these formulas without touching a bootstrap file at all, and it's how every example on this page was actually authored.

## The two formulas

Almost every target is read through one of two helper methods in `CraftorioMisc`, and the two behave differently — knowing which one a target uses tells you what sign to pick.

**`applyUpgradeModifier`** (most targets) sums every unlocked upgrade's `ADD` values and every unlocked upgrade's `MULTIPLY` values separately, then combines them as:

```java
double additive = getUpgradeModifierSum(player, target, UpgradeOperation.ADD);
double multiplicative = getUpgradeModifierSum(player, target, UpgradeOperation.MULTIPLY);
return (baseValue + additive) * (1.0 + multiplicative);
```

For a **cost** target (`EXPANSION_COST`, `SHOP_COST`, `CONTRACT_REFRESH_COST`), a *negative* `MULTIPLY` value makes the cost cheaper — `MULTIPLY -0.1` is "10% off." A `MULTIPLY` value of exactly `1.0` does **not** mean "double" — it means `(1.0 + 1.0)`, i.e. triple. This trips people up constantly: think of the value as "how many extra copies of the base," not "the new total multiplier."

**`applySpeedUpgrade`** (only `CONTRACT_REFRESH_SPEED` and `EFFECT_TIMER_SPEED`) works on a tick count and is inverted from what you might expect — a *positive* value makes things *faster* by shrinking the tick count:

```java
double result = Math.max(1, baseTicks - additive);
result = result / (1.0 + multiplicative);
return (int) Math.max(1, Math.round(result));
```

`MULTIPLY 0.1` here divides the wait time by 1.1 — faster, not slower. This is why both of Craftorio's own examples (`contract_speed_1`, `effect_speed_1`) and both of this template's examples use a *positive* `MULTIPLY` value for these two targets, unlike the cost targets above.

`ITEM_TAG_BASE_VALUE` uses the same `(base + additive) * (1 + multiplicative)` shape as `applyUpgradeModifier`, but only sums upgrades whose optional `itemTag` matches the item being valued — see the dedicated section below.

`BET_ODDS` and `BET_BONUS` also use plain `applyUpgradeModifier`, but against a fixed baseline that isn't read from anywhere else in Craftorio — see the dedicated section further down, since they're the two targets most likely to surprise you.

Four targets (`RARER_CONTRACT_CHANCE`, `RARER_EFFECT_CHANCE`, `LOST_BET_REFUND`, `MULT_PER_CONTRACT_DONE`) are read with a plain `getUpgradeModifierSum(player, target, UpgradeOperation.ADD)` — just a flat sum added straight into a probability, a refund fraction, or a per-contract multiplier, with no `MULTIPLY` counterpart in use. Registering a `MULTIPLY`-operation upgrade against one of these four compiles and datagens fine, but the value is silently never read.

## The full catalog

| `ModifierTarget` | What it affects | Formula | This template's example |
|---|---|---|---|
| `MULTIPLIER` | Your overall Craftorio points multiplier | `applyUpgradeModifier`-shaped, folded directly into `getCraftorioMultiplier` | `ADD 0.15` (`example_upgrade`), `ADD 0.1` (`modifier_target_multiplier`) |
| `ITEM_BASE_VALUE` | Base sink value of every item, before any tag/multiplier bonuses | `applyUpgradeModifier` | `MULTIPLY 0.1` |
| `ITEM_TAG_BASE_VALUE` | Base sink value, but only for items in one specific tag | Same shape, tag-filtered — see below | `MULTIPLY 0.1`, tag `craftorio:copper` |
| `CONTRACT_REFRESH_SPEED` | How often new contract offers appear | `applySpeedUpgrade` (positive = faster) | `MULTIPLY 0.1` |
| `EFFECT_TIMER_SPEED` | How often the passive random-effect timer fires | `applySpeedUpgrade` (positive = faster) | `MULTIPLY 0.1` |
| `PUNISHMENT_DURATION` | Duration of effects granted as contract-failure punishments | `applyUpgradeModifier` (negative = shorter) | `MULTIPLY -0.1` |
| `EFFECT_DURATION` | Duration of ordinary (non-punishment) granted effects | `applyUpgradeModifier` | `MULTIPLY 0.1` |
| `EXPANSION_COST` | Point cost of claiming a chunk **and** of expanding your border — one target covers both, since they always scaled identically | `applyUpgradeModifier` (negative = cheaper) | `MULTIPLY -0.1` |
| `RARER_CONTRACT_CHANCE` | Odds of being offered a higher-value contract | flat `ADD` sum, no `MULTIPLY` | `ADD 0.1` |
| `RARER_EFFECT_CHANCE` | Odds of rolling a better random effect | flat `ADD` sum, no `MULTIPLY` | `ADD 0.1` |
| `SHOP_COST` | Shop item prices | `applyUpgradeModifier` (negative = cheaper) | `MULTIPLY -0.1` |
| `CONTRACT_REFRESH_COST` | Point cost of manually refreshing your contract offers early | `applyUpgradeModifier`, clamped at zero (negative = cheaper) | `MULTIPLY -0.1` |
| `LOST_BET_REFUND` | Fraction of your bet refunded as points if you lose a Double Or Nothing gamble | flat `ADD` sum | `ADD 0.1` |
| `MULT_PER_CONTRACT_DONE` | Per-contract multiplier bonus added on top of the configured base rate | flat `ADD` sum | `ADD 0.001` |
| `BET_ODDS` | Odds of winning the Double Or Nothing coin flip | `applyUpgradeModifier`, baseline `0.5` — see below | `ADD 0.1` |
| `BET_BONUS` | Payout multiplier applied to your escrowed bet on a Double Or Nothing win | `applyUpgradeModifier`, baseline `2.0` — see below | `ADD 0.5` |

Every row above is registered for real in [`CraftorioTemplateUpgradeBootstrap.java`](https://github.com/CrimsonCrips/CraftorioTemplate/blob/master/src/main/java/org/crimsoncrips/craftoriotemplate/datagen/CraftorioTemplateUpgradeBootstrap.java) — `runData` and a server boot both pass clean with all 16 registered.

## ITEM_TAG_BASE_VALUE needs one more argument

Every other target uses the 4-argument `CraftorioModifierUpgrade.of(builder, target, operation, value)`. `ITEM_TAG_BASE_VALUE` is the one exception — it needs a `TagKey<Item>` too, via the 5-argument overload:

```java
CraftorioUpgrade.builder()
        .name("misc.craftoriotemplate.upgrade_modifier_target_item_tag_base_value")
        .icon(DEFAULT_ICON)
        .parent(rootLocation)
        .description("misc.craftoriotemplate.upgrade_modifier_target_item_tag_base_value_description")
        .cost(100)
        .save(context, id("modifier_target_item_tag_base_value"),
                b -> CraftorioModifierUpgrade.of(b, ModifierTarget.ITEM_TAG_BASE_VALUE, UpgradeOperation.MULTIPLY, 0.1, CraftorioItemTagGen.COPPER));
```

Which generates:

```json
{
  "type": "craftorio:modifier",
  "parent": "craftorio:root",
  "cost": "100",
  "description": "misc.craftoriotemplate.upgrade_modifier_target_item_tag_base_value_description",
  "icon": "craftorio:textures/gui/default_contract_icon.png",
  "item_tag": "#craftorio:copper",
  "name": "misc.craftoriotemplate.upgrade_modifier_target_item_tag_base_value",
  "operation": "MULTIPLY",
  "target": "ITEM_TAG_BASE_VALUE",
  "value": 0.1
}
```

The extra `item_tag` field is what scopes this specific upgrade's bonus to only items in `craftorio:copper` — an item outside that tag never sees this upgrade's value at all, regardless of how many players have it unlocked.

## BET_ODDS and BET_BONUS — the Double Or Nothing pair

Every other target in this catalog feeds a formula that already exists elsewhere in Craftorio (a points multiplier, a cost, a speed). `BET_ODDS` and `BET_BONUS` are different: they're read only by the Sinker's Double Or Nothing gamble (`SinkerMenu.flipDoubleOrNothing`), against a fixed baseline that has nothing else backing it:

```java
double headsChance = CraftorioMisc.applyUpgradeModifier(player, ModifierTarget.BET_ODDS, 0.5);
boolean heads = forceHeads || player.getRandom().nextDouble() < headsChance;

if (heads) {
    double headsBonusMultiplier = CraftorioMisc.applyUpgradeModifier(player, ModifierTarget.BET_BONUS, 2.0);
    escrowPoints = new BigDecimal(escrowPoints).multiply(BigDecimal.valueOf(headsBonusMultiplier))
            .setScale(0, RoundingMode.HALF_UP).toBigInteger();
}
```

`BET_ODDS` starts at a coin-flip 50% (`0.5`) and an `ADD 0.1` upgrade pushes it to 60% — stack enough of these and it's entirely possible to push the odds past 100%, at which point the flip is guaranteed heads (there's no clamp). `BET_BONUS` starts at a `2.0`× payout (true "double or nothing") and an `ADD 0.5` upgrade pushes a win to 2.5× the escrowed bet instead of 2×.

Unlike `RARER_CONTRACT_CHANCE`/`RARER_EFFECT_CHANCE`, both of these go through the full `applyUpgradeModifier` — a `MULTIPLY`-operation upgrade works on either of them too, scaling the *entire* baseline-plus-additive result rather than adding a flat amount.

## The rest, in one pattern

Every other target follows the exact same shape, just swapping `target`/`operation`/`value`. This template registers all of them through one small helper to avoid retyping the same five `.builder()...save(...)` lines by hand for each:

```java
private static void modifierExample(BootstrapContext<CraftorioUpgrade> context, ResourceLocation rootLocation, String idSuffix, ModifierTarget target, UpgradeOperation operation, double value) {
    CraftorioUpgrade.builder()
            .name("misc.craftoriotemplate.upgrade_modifier_target_" + idSuffix)
            .icon(DEFAULT_ICON)
            .parent(rootLocation)
            .description("misc.craftoriotemplate.upgrade_modifier_target_" + idSuffix + "_description")
            .cost(100)
            .save(context, id("modifier_target_" + idSuffix), b -> CraftorioModifierUpgrade.of(b, target, operation, value));
}
```

Called once per row of the table above, e.g.:

```java
modifierExample(context, rootLocation, "rarer_contract_chance", ModifierTarget.RARER_CONTRACT_CHANCE, UpgradeOperation.ADD, 0.1);
```

Which generates:

```json
{
  "type": "craftorio:modifier",
  "parent": "craftorio:root",
  "cost": "100",
  "description": "misc.craftoriotemplate.upgrade_modifier_target_rarer_contract_chance_description",
  "icon": "craftorio:textures/gui/default_contract_icon.png",
  "name": "misc.craftoriotemplate.upgrade_modifier_target_rarer_contract_chance",
  "operation": "ADD",
  "target": "RARER_CONTRACT_CHANCE",
  "value": 0.1
}
```

If Craftorio ever adds a new `ModifierTarget`, wiring an example for it is exactly this: one call to `modifierExample(...)` (or the 5-arg form if it needs a tag), no new Java class required — that's the entire point of `CraftorioModifierUpgrade` being generic. Or skip the Java entirely and add it through the Skill Tree Creator instead, per the callout at the top of this page.
