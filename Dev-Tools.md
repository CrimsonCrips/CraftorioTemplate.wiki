# Dev Tools

Every other page on this wiki shows you how to hand-write a datagen bootstrap. **You don't have to, and for most content you shouldn't need to.** Craftorio ships a full set of in-game screens — Dev Tools — that build a contract, effect, upgrade, or an entire skill tree visually, then either write you the exact Java snippet to paste into a bootstrap like the ones this wiki documents, or write a ready-to-use JSON file straight into your addon's `data/<modid>/craftorio/<registry>/` folder, no Java or datagen involved at all. This is the intended, primary workflow for building addon content — the hand-written-bootstrap pages elsewhere on this wiki exist to explain what these screens produce and to cover the handful of things (manual `ActionUpgrade` classes, mainly) that genuinely need a Java class of your own.

This page covers the screens themselves. Everything they *produce* is the same shape covered elsewhere on this wiki — [Making a Contract](Making-a-Contract.md), [Making an Effect](Making-an-Effect.md), [Making an Upgrade](Making-an-Upgrade.md), and [Modifier Targets](Modifier-Targets.md) are still the reference for what each field means; this page is about generating that content without typing it by hand.

## Opening it

Dev Tools only appears for a player in **creative mode**, as a button in the bottom-right corner of the main Craftorio hub screen. It opens a small hub with six options: **Create Contract**, **Create Effect**, **Create Upgrade**, **Create Skill Tree**, **Edit Skill Tree**, and **Get Scanner Stick**.

## The single-item creators

**Create Effect** and **Create Upgrade** are each a single screen: a type selector, the fields that type needs (multiplier/seconds/weight for an effect; cost/target/operation/value for an upgrade), and Generate. If you're building more than one or two upgrades, or you care about how they connect into a tree, skip straight to [the Skill Tree Creator](#the-skill-tree-creator) below instead — it does everything Create Upgrade does, for every node in a whole tree at once, plus the parent links and positions Create Upgrade can't express at all.

**Create Contract** is a three-step wizard, because a contract needs two 100-slot item grids:

1. **Bounty** — a 10×10 grid for required items. Next takes you to Rewards.
2. **Rewards** — a second 10×10 grid, plus the Reward Rolls field (see [Making a Contract](Making-a-Contract.md#craftoriocontractitemreward--what-the-player-gets) for what that number does). Back/Next move between steps without losing anything you've placed.
3. **Details** — id, seconds, reward points, weight, claim/offer thresholds, punishment, required mod, and Generate.

Every field on every screen shows a greyed example (`e.g. 1000 or 1e6`) when empty — that's a hint, not a value; leaving a field blank falls back to a sane default at generation time (documented per-field on the pages above), except `Id`, which is the one field you always have to fill in yourself.

### Exponents for large numbers

Any point-valued field (Reward Points, Claim/Offer thresholds, Upgrade Cost) accepts scientific notation — `1e8`, `5e7`, `1e309` — the same syntax `scientificToInt(...)` parses everywhere else in Craftorio's own bootstraps. You don't need to type out `100000000`.

### Populating the item grids

The Bounty and Rewards screens each have:

- **Copy From Inventory** — duplicates every stack in your own inventory into the currently-visible grid (doesn't remove them from your inventory — it's a copy, not a move).
- **Browse Items** — opens a searchable catalog of every item in the game, including data-component variants (every potion, every tipped arrow, enchanted books) — the same catalog the real creative inventory's search tab uses. Clicking an entry drops it straight into the grid and returns you to the wizard.
- **Clear** — empties only the grid you're currently looking at (Bounty stays untouched while you're clearing Rewards, and vice versa).
- **Trash slot** — a red-outlined slot near the player inventory. Anything dropped on it is destroyed immediately, exactly like the creative inventory's own trash slot.

### Mod Id

Every screen that registers something (Effect, Upgrade, Contract's Details step) has a **Mod Id** field, right under **Id**. This is the namespace the generated code or JSON uses — leave it blank and generated code falls back to a literal `"yourmodid"` placeholder you'd have to find-and-replace yourself; fill in your own mod's id (e.g. `craftoriotemplate`) and the generated `ResourceLocation.fromNamespaceAndPath(...)` calls (and, for upgrades, the `misc.<modid>.upgrade_...` lang keys) use it directly.

### Export: Code vs. Export: JSON

Every generate-capable screen has an Export toggle, cycling between two output modes:

- **Export: Code** — writes a `.txt` file containing a Java snippet shaped exactly like the bootstraps on the other wiki pages: `context.register(ResourceKey.create(...), new CraftorioContract(...))` for a contract, `new GeneralMultiplierEffect(...)` (or `Tag`/`Shop`) for an effect, `CraftorioUpgrade.builder()....save(context, ..., b -> ...)` for an upgrade. Paste it straight into a bootstrap method like the ones this wiki walks through. In a contract's bounty/reward lines, ordinary items use `CraftorioMisc.toItem("namespace:path")` — a one-line shorthand for the same `BuiltInRegistries.ITEM.get(ResourceLocation.parse(...))` lookup — **except** Effect Runes and any subclass of `EffectRune`, which keep the fully-spelled-out `BuiltInRegistries.ITEM.get(...)` form instead. Contract and Upgrade output ends with a comment reminding you which static imports the snippet needs (`CraftorioMisc.scientificToInt`, and for contracts also `CraftorioMisc.toItem`) — Effect output needs neither, since a multiplier is just a `float`.

- **Export: JSON** — skips Java entirely. It builds the real object in memory and serializes it through the exact same `Codec`/`dispatchCodec()` Craftorio's own datagen uses, so the JSON is byte-for-byte what `runData` would have produced from the equivalent bootstrap call. Drop the file straight into `src/main/resources/data/<yourmodid>/craftorio/contract/` (or `effect/`, `upgrade/`) and you're done — no bootstrap class, no `RegistrySetBuilder`, no `runData` step at all. This is the same trick the "shared pattern" section on the [Home](Home.md) page describes: the runtime registry is populated purely by reading JSON back in, so a hand-placed (or Dev-Tools-generated) file works identically to one datagen wrote.

### Where the output goes

Both modes write to a **`craftorio_dev_tools`** folder created next to your `config`, `saves`, and `mods` folders — the root of your game instance, not inside whichever world you happened to be in. Files are named `<kind>_<id>_<timestamp>.txt` or `.json`. The Dev Tools screen's own help button (top-right "?", same one the search/browse screens use) repeats this location and the Code/JSON distinction in-game.

## The Skill Tree Creator

Everything above builds *one* piece of content at a time. The Skill Tree Creator is different — it's a whole node-graph editor for building or editing an entire upgrade tree at once, parent links and node positions included, and it's the tool every code example on the [Making an Upgrade](Making-an-Upgrade.md) and [Modifier Targets](Modifier-Targets.md) pages was actually built with. If you only read one section of this page, make it this one.

Two ways to open it from the Dev Tools hub:

- **Create Skill Tree** — an empty canvas, for building a new tree (or a new branch of one) from scratch.
- **Edit Skill Tree** — loads the *entire live registered tree* onto the canvas first, Craftorio's own upgrades included, positioned exactly where they already render in the real skill tree screen. Use this to extend Craftorio's tree, or your own addon's tree from an earlier session, rather than starting over.

### The canvas

- **Left-click drag** a node to move it.
- **Drag from the small dot below a node** onto another node to set that node as its parent — the same connector-drag gesture, just visual instead of a `.parent(...)` call.
- **Right-click drag** empty space to pan.
- **Scroll the mouse wheel** to zoom, from 0.2× out to 3.5× in — the same range in both this screen and the real skill tree, so you can check a dense area of a tree you're editing at roughly the density the player will actually see.
- **Shift-click** a node to add it to a multi-selection without losing your current one; drag any selected node and the whole selection moves together, keeping their relative positions.
- A node with no parent link is a **root**, shown with a blue border and marked `R`. **The root of a tree you loaded with Edit Skill Tree is drag-locked** — you can select it to see its details, but it cannot be moved, matching the hard rule from [Making an Upgrade](Making-an-Upgrade.md#positioning-a-node-in-the-tree--positionx-y) that a root always sits at exactly `(0, 0)`. A brand-new, not-yet-parented node you just created with New Node *isn't* treated as a root for this purpose — it's just unlinked — so you can freely drag it into position before connecting it to a parent.

### Per-node fields

Select a node and the sidebar shows Category (modifier/attribute), Target, Operation, Value, and — only when the target needs it — Item Tag, plus Id/Cost/Name/Description. This is the exact field set [Modifier Targets](Modifier-Targets.md) documents, with the same seconds-not-ticks convention for `CONTRACT_REFRESH_SPEED`, `EFFECT_TIMER_SPEED`, `PUNISHMENT_DURATION`, and `EFFECT_DURATION`'s `ADD` values (type `10` for 10 seconds; the screen converts to ticks for you at Generate time — see [Modifier Targets](Modifier-Targets.md#the-two-formulas)). The Cost field has its own toggle button to flip between plain digits and scientific notation (`1e8`) for anything with a lot of zeros.

### Manual upgrades need you to fill in one blank

If you opened Edit Skill Tree and the loaded tree contains a manual (`ActionUpgrade`) upgrade — one that runs real Java on unlock, like [`ExampleManualUpgrade`](Making-an-Upgrade.md#manual-upgrades--actionupgrade) — it still appears on the canvas, labeled and drag-linkable like any other node, but **its Category/Target/Operation/Value/Item Tag fields are locked**, with an on-screen note explaining why: the screen has no way to know what your hand-written `activateFunction()` or `onUnlock` actually does, so there's nothing for those fields to mean.

Generate still produces *something* for a manual node — a labeled reference stub, not a working registration:

- **Export: Code** emits a real `.save(context, id, b -> ...)` call with every field filled in correctly (name, parent, cost, position included), but the factory itself is a placeholder: `b -> /* TODO: your manual upgrade factory */ null`. You have to manually replace that `null` with your actual class's `of` method (e.g. `DoubleOrNothingUnlockUpgrade::of`) before this compiles into anything meaningful.
- **Export: JSON** emits a real upgrade JSON with every field except `type`, which is deliberately the placeholder string `"TODO_your_manual_upgrade_type"` — replace it with whatever id you registered your manual upgrade's `MapCodec` under in your own `CraftorioUpgradeTypes`-equivalent class.

Skip either replacement and you don't get a silently-wrong upgrade — you get a hard crash. A `.save(...)` call whose factory returns `null` throws a `NullPointerException` the moment the registry bootstraps (at `runData` time, and at every subsequent server/client boot), because `Builder.save(...)` unconditionally calls `.setPosition(...)` on whatever the factory handed back. If you see that crash, this is almost always why — search your bootstrap for a leftover `/* TODO: your manual upgrade factory */ null` you forgot to replace after pasting Skill Tree Creator output. **The screen itself now warns you about this too**: any time the current tree contains a manual node, a banner appears above the canvas reminding you the export needs this manual step, and the help panel ("?", top-right) repeats it as a permanent tip.

### Position, exported automatically

Every node's on-canvas `x`/`y` is baked into the Generate output without you doing anything extra — `.position(...)` in the code export, `"x"`/`"y"` fields in the JSON export — using the exact mechanism [Making an Upgrade](Making-an-Upgrade.md#positioning-a-node-in-the-tree--positionx-y) documents. A root node's position is always forced to `(0, 0)` in the export too, regardless of where it happens to sit on your screen, since it's drag-locked there in the first place.

### Everything else is shared

Mod Id, the Export: Code / Export: JSON toggle, scientific-notation cost entry, and the `craftorio_dev_tools` output folder all work identically to the single-item creators described above — see [Mod Id](#mod-id), [Export: Code vs. Export: JSON](#export-code-vs-export-json), and [Where the output goes](#where-the-output-goes). Code export for a non-manual node also declares a variable rather than an unassigned statement — `Holder.Reference<CraftorioUpgrade> healthUpgrade = CraftorioUpgrade.builder()...` — specifically so you can copy several generated nodes into one bootstrap and reference an earlier one's variable directly in a later one's `.parent(...)`, the same chaining pattern [Making an Upgrade](Making-an-Upgrade.md#the-bootstrap-and-how-it-functions) walks through by hand.

## A real example: `craftorio:redstone_related`

Craftorio ships a new item tag this release, `craftorio:redstone_related` — every vanilla redstone component (dust, repeaters, comparators, pistons, observers, buttons, pressure plates, rails, copper bulbs, and more).

The Bounty/Reward grids only hold concrete item stacks (via Browse Items or Copy From Inventory), so the wizard itself always generates per-item `contract_item` lines — it has no UI for a tag-matched bounty line like `CraftorioContractItem(amount, TagKey<Item>)` (see [Making a Contract](Making-a-Contract.md#the-pieces) for that constructor). JSON export isn't limited to what the wizard's grids can express, though: since it's just `CraftorioContract.CODEC` under the hood, any JSON matching that shape works, tag-matched lines included. This is the real, verified file committed at [`example_hand_written_json_contract.json`](https://github.com/CrimsonCrips/CraftorioTemplate/blob/master/src/main/resources/data/craftoriotemplate/craftorio/contract/example_hand_written_json_contract.json) in this template — hand-written directly (not wizard output, since the wizard can't produce a tag line), with no Java bootstrap entry anywhere for it, and it loads at server boot exactly like one the wizard did generate:

```json
{
  "basePointValue": "700",
  "description": "registry.example_hand_written_json_contract.description",
  "icon": "craftorio:textures/gui/default_contract_icon.png",
  "itemBounty": [
    {
      "amountRequired": 32,
      "contract_tag": "#craftorio:redstone_related"
    }
  ],
  "itemRewards": [
    {
      "amountGiving": 3,
      "rewardingItem": {
        "count": 1,
        "id": "minecraft:emerald"
      }
    }
  ],
  "max_point_threshold": "1000000",
  "name": "registry.example_hand_written_json_contract.title",
  "seconds": 600,
  "weight": 10
}
```

Compare this to `example_item_tag_contract.json` on the [Making a Contract](Making-a-Contract.md) page — same shape, same `contract_tag` field with the `#` prefix, just a different tag. The difference is that file is *generated* (from the Java bootstrap, via `runData`), while this one is committed straight into `src/main/resources` with no generator behind it at all. Both get read back in through the identical `CraftorioContract.CODEC` at load time, which is why a hand-written file works exactly as well as a datagen'd one, or one Dev Tools wrote for you.

Server boot confirms it loads with the rest of the registry (`Done (...)`, no registry errors) exactly like every other example on this wiki.
