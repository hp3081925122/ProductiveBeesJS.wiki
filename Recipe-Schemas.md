> **Language**: **English** | [简体中文](Recipe-Schemas-zh)

# Recipe Schemas (All 11 Types)

All recipe schemas live under `event.recipes.productivebees.*` inside `ServerEvents.recipes`.

## Shorthands & Smart Parsing

### Bee IDs
Any bee ID parameter accepts either a short name (`'diamond'`, `'mythril'`) or a full ID (`'productivebees:diamond'`). Short names are normalized to `productivebees:<name>`.

### Comb-Aware Ingredients
Whenever an ingredient accepts a honeycomb or honeycomb block, you can write:
- `'comb:diamond'` — automatically matches `productivebees:configurable_honeycomb` with `productivebees:bee_type = "productivebees:diamond"`.
- `'comb_block:diamond'` — automatically matches `productivebees:comb_block` with `productivebees:bee_type = "productivebees:diamond"`.

### Chanced Range Outputs
Outputs in `centrifuge` and `advanced_beehive` support:
- Plain item / comb shorthand: `'productivebees:wax'`, `'comb:mythril'`
- Chance string shorthand: `'minecraft:amethyst_shard @ 15%'`
- Range + chance string shorthand: `'1-3x #c:gems/diamond @ 25%'`
- Object literal: `{ item: 'minecraft:diamond', min: 1, max: 3, chance: 0.25 }`
- Helper call: `ProductiveBees.chancedOutput('minecraft:diamond', 1, 3, 0.25)`

---

## All 11 Schemas

```js
ServerEvents.recipes(event => {
  // 1. Centrifuge (outputs, ingredient, optional fluidOutput, optional processingTime)
  event.recipes.productivebees.centrifuge(
    ['1-2x #c:gems/emerald @ 40%', 'productivebees:wax'],
    'comb:diamond',
    Fluid.of('productivebees:honey', 120),
    160
  )

  // 2. Advanced Beehive Produce (outputs, beeId)
  event.recipes.productivebees.advanced_beehive(
    ['comb:mythril', 'minecraft:amethyst_shard @ 15%'],
    'mythril'
  )

  // 3. Bee Breeding (offspring, parent1, parent2, optional offspringChance)
  event.recipes.productivebees.bee_breeding('mythril', 'diamond', 'ender', 0.05)

  // 4. Bee Conversion (resultBee, sourceBee, item, optional chance)
  event.recipes.productivebees.bee_conversion('mythril', 'diamond', 'minecraft:echo_shard', 0.8)

  // 5. Solitary Nest Spawning (results, ingredientNest, biomes, optional spawnItem)
  event.recipes.productivebees.bee_spawning(
    ['mythril'],
    'productivebees:end_stone_nest',
    '#c:is_end',
    'minecraft:chorus_fruit'
  )

  // 6. Bee Fishing (bee, biomes, optional chance)
  event.recipes.productivebees.bee_fishing('mythril', ['minecraft:deep_ocean', 'minecraft:warm_ocean'], 0.05)

  // 7. Block Conversion (bees, fromBlock, toBlock, optional chance)
  event.recipes.productivebees.block_conversion(['mythril'], 'minecraft:amethyst_block', 'minecraft:budding_amethyst', 0.25)

  // 8. Feeding Slab Item Conversion (resultItem, bees, inputItem, optional chance)
  event.recipes.productivebees.item_conversion('minecraft:heart_of_the_sea', ['mythril'], 'minecraft:nautilus_shell', 0.2)

  // 9. Bottler (result, fluidInput, itemInput)
  // ProductiveBeesJS lifts the Bottler slot 0 glass-bottle/bucket/comb hardcode so any custom itemInput works!
  event.recipes.productivebees.bottler(
    'minecraft:experience_bottle',
    Fluid.of('productivebees:honey', 250),
    'minecraft:glass_bottle'
  )

  // 10. Bee NBT Changer (bee, item, attribute, min, max, optional method)
  event.recipes.productivebees.bee_nbt_changer('mythril', 'minecraft:golden_apple', 'health', 10, 40)

  // 11. Real Custom Incubator Recipe (output, input, catalyst, optional processingTime)
  // Saved as productivebees_js:incubation, runnable in Incubator & displayed in JEI Incubator tab.
  event.recipes.productivebees.incubation(
    ProductiveBees.spawnEgg('mythril'),
    'minecraft:egg',
    'minecraft:echo_shard',
    240
  ).inputCount(1).catalystCount(2).energy(40)
})
```

## Custom Incubator Builder Options

| Method | Description | Default |
|---|---|---|
| `.inputCount(count)` | Required stack size in the input slot | `1` |
| `.catalystCount(count)` | Required stack size in the catalyst slot | `1` |
| `.processingTime(ticks)` | Total incubation duration in ticks | `200` |
| `.energy(fePerTick)` | FE consumed per tick while incubating | `10` |
