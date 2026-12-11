> **Language**: **English** | [简体中文](Runtime-Hooks-and-Utilities-zh)

# Runtime Hooks & Global Utilities

All runtime hooks live in `kubejs/server_scripts/*.js` and carry **zero runtime overhead** when no script listener is attached.

---

## 10 Runtime Event Hooks

| Event | Trigger | Key Properties & Mutators |
|---|---|---|
| `beePollination` | Bee finishes pollinating a flower | `level`, `dimension`, `bee`, `beeId`, `flowerPos`, `flowerState`, `flowerBlock`, `cancel()` |
| `beeRelease` | Bee exits a hive or solitary nest | `level`, `dimension`, `bee`, `beeId`, `hiveBlockEntity`, `pos`, `state`, `block`, `releaseStatus`, `honeyDelivered`, `simulated`, `cancel()` |
| `validUpgrades` | Machine / hive collects valid upgrade cards | `blockEntity`, `blockId`, `blockEntityTypeId`, `validUpgradeIds`, `add(itemId)`, `remove(itemId)`, `clear()` |
| `entityFilter` | Entity Filter upgrade right-clicks an entity | `level`, `entity`, `entityId`, `key`, `setKey(newKey)`, `cancel()` |
| `hiveProduce` | Advanced Beehive computes bee outputs | `level`, `dimension`, `hive`, `pos`, `bee`, `beeId`, `combBlockUpgrade`, `simulated`, `upgradeModifier`, `outputs`, `addOutput(stack)`, `clearOutputs()`, `setOutputs(list)`, `cancel()` |
| `centrifugeComplete` | Centrifuge / Powered / Heated Centrifuge finishes | `level`, `centrifuge`, `pos`, `heated`, `powered`, `recipeId`, `input`, `batchMultiplier`, `stripWax`, `itemOutputs`, `fluidOutput`, `addItemOutput(stack)`, `clearItemOutputs()`, `setItemOutputs(list)`, `setFluidOutput(fluid)`, `cancel()` |
| `beeConversion` | Player right-clicks bee with conversion item | `level`, `player`, `sourceBee`, `sourceBeeId`, `item`, `resultBeeId`, `consumeItem`, `setResultBeeId(id)`, `setConsumeItem(bool)`, `cancel()` |
| `beeBreeding` | Natural mating, hive baby upgrade, or Breeding Chamber | `level`, `parent1`, `parent2`, `parent1Id`, `parent2Id`, `offspringBeeId`, `defaultOffspring`, `setOffspringBeeId(id)`, `cancel()` |
| `geneExtract` | Gene extraction (`bottler_squash`, `centrifuge_bottle`, `hive_sampler`) | `level`, `pos`, `source`, `bee`, `beeId`, `outputs`, `addOutput(stack)`, `clearOutputs()`, `setOutputs(list)`, `cancel()` |
| `flowerCheck` | Bee validates whether a target block is a flower | `level`, `dimension`, `bee`, `beeId`, `flowerPos`, `flowerState`, `flowerBlock`, `defaultResult`, `allow()`, `deny()`, `setAllowed(bool)` |

### Hook Examples

```js
// Allow Productivity Upgrade inside the Incubator
ProductiveBeesEvents.validUpgrades(event => {
  if (event.blockId == 'productivebees:incubator') {
    event.add('productivelib:upgrade_productivity')
  }
})

// Append bonus output on Centrifuge completion
ProductiveBeesEvents.centrifugeComplete(event => {
  if (String(event.recipeId) == 'mypack:special_comb') {
    event.addItemOutput('3x minecraft:lapis_lazuli')
  }
})

// Dynamic flower check override
ProductiveBeesEvents.flowerCheck(event => {
  if (event.beeId == 'productivebees:mythril') {
    if (event.flowerBlock.id == 'minecraft:emerald_block') event.allow()
    if (event.flowerBlock.id == 'minecraft:diamond_block') event.deny()
  }
})
```

---

## Global `ProductiveBees.*` Utilities (27 Methods)

### Item & Ingredient Builders
- `ProductiveBees.comb(beeId, count?)` — Configurable honeycomb `ItemStack`
- `ProductiveBees.combBlock(beeId, count?)` — Configurable comb block `ItemStack`
- `ProductiveBees.combIngredient(beeId)` — Component-aware honeycomb `Ingredient`
- `ProductiveBees.combBlockIngredient(beeId)` — Component-aware comb block `Ingredient`
- `ProductiveBees.spawnEgg(beeId, count?)` — Configurable bee spawn egg `ItemStack`
- `ProductiveBees.gene(attribute, value, purity, count?)` — Gene `ItemStack`
- `ProductiveBees.typeGene(beeId, purity?)` — Bee type gene `ItemStack`
- `ProductiveBees.typeHoneyTreat(beeId, purity)` — Honey Treat carrying a bee type gene
- `ProductiveBees.honeyTreat(geneMap, purity?)` — Honey Treat carrying multiple gene attributes
- `ProductiveBees.beeCage(level, beeId, attributes?)` — Filled Bee Cage containing the configured bee
- `ProductiveBees.sturdyBeeCage(level, beeId, attributes?)` — Filled Sturdy Bee Cage
- `ProductiveBees.chancedOutput(itemOrTag, min, max, chance)` — Chanced output object for recipes

### Entity Genetics, Spawning & Registry Inspection
- `ProductiveBees.getBeeId(entity)` — Returns normalized bee ID
- `ProductiveBees.isConfigurableBee(entity)` — Returns `true` if `ConfigurableBee`
- `ProductiveBees.setConfigurableBeeType(entity, beeId, resetAttributes)` — Converts entity bee type in place
- `ProductiveBees.getBeeGene(entity, attribute)` / `getBeeGenes(entity)` — Read one or all 5 gene attributes
- `ProductiveBees.setBeeGene(entity, attribute, value)` / `setBeeGenes(entity, geneMap)` — Write gene attributes on a bee entity
- `ProductiveBees.readItemGenes(stack)` — Returns `[{ attribute, value, purity }, ...]` from a gene or Honey Treat
- `ProductiveBees.spawnBee(level, beeId, x, y, z, attributes?)` — Spawns a bee with optional gene map
- `ProductiveBees.getConfigurableBeeIds()` / `getAllBeeIds()` — Lists registered bee IDs
- `ProductiveBees.beeExists(beeId)` — Checks if a bee exists (respects `event.disable(...)`)
- `ProductiveBees.getBeeData(beeId)` — Returns raw NBT data for a configurable bee
- `ProductiveBees.getHiveBeeCount(level, pos)` — Returns current bee count inside an Advanced Beehive
- `ProductiveBees.clearRecipeCaches()` — Manually clears Productive Bees' static recipe caches (also runs automatically on `/reload`)
