> **Language**: **English** | [简体中文](World-and-Machine-Extensions-zh)

# Generator Fuels, Block Spawns & Custom Flowers

All three mechanics are registered in `kubejs/server_scripts/*.js`, sync automatically to clients for JEI display, and support live `/reload`.

---

## 1. Custom Honey Generator Fuels (`registerGeneratorFuels`)

Add custom fluid fuels (with custom FE/t and mB/t burn rates) and item-to-fluid conversion rules for the **Honey Generator**, or disable Productive Bees' default honey fuel / honey item inputs.

```js
ProductiveBeesEvents.registerGeneratorFuels(event => {
  // Fluid or fluid tag, FE/t, optional mB/t (default 1)
  event.addFluid('minecraft:lava', 120, 4)

  // Item or item tag, target fluid ID, fluid amount (mB), optional remainder item ID
  event.addItem('minecraft:sugar', 'productivebees:honey', 250)
  event.addItem('minecraft:magma_cream', 'minecraft:lava', 500)

  // Optional: disable built-in honey fuel or default item conversions
  // event.disableDefaultHoney(true)
  // event.disableDefaultItems(true)
})
```

When JEI is installed, registered fluid fuels and item-to-fluid conversions automatically appear in the **Honey Generator Fuels** category.

---

## 2. Block Break Bee Spawns (`registerBlockBreakSpawns`)

Spawn any bee when a player breaks a matching block or `#block_tag`, with optional block-state property checks, count ranges, anger toggle, creative-mode ignore, and Silk Touch exclusion.

```js
ProductiveBeesEvents.registerBlockBreakSpawns(event => {
  event.add('mypack:amethyst_mythril', 'minecraft:amethyst_cluster', 'mythril')
    .chance(0.15)              // 0.0 ~ 1.0
    .count(1, 2)               // fixed count(n) or range count(min, max)
    .angry(false)              // whether spawned bees aggro the player
    .ignoreCreative(true)      // skip spawning in Creative mode
    .requireNoSilkTouch(true)  // skip when mined with Silk Touch
    // .blockProperty('age', '7') // optional exact block-state property match

  // Optional: disable Productive Bees' built-in cocoa/utheric break spawns
  // event.disableDefaultSugarbag(true)
  // event.disableDefaultUtheric(true)
})
```

When JEI is installed, registered rules automatically appear in the **Block Break Bee Spawns** category showing block, bee, probability, and spawn count.

---

## 3. Declarative Extra Flowers (`registerCustomFlowers`)

Append additional valid flower blocks, items (for Feeding Slabs), fluids, or entities to any bee — including built-in special bees (such as `productivebees:quarry_bee`) or the wildcard `'*'` for all bees.

```js
ProductiveBeesEvents.registerCustomFlowers(event => {
  event.addBlock('mythril', 'minecraft:budding_amethyst')
  event.addBlock('productivebees:quarry_bee', 'minecraft:deepslate')
  event.addItem('mythril', 'minecraft:amethyst_shard')
  event.addFluid('mythril', 'minecraft:lava')
  event.addEntity('*', '#minecraft:axolotl_always_hostiles')
})
```

For dynamic per-position / per-dimension / per-bee logic, combine this with the [`flowerCheck`](Runtime-Hooks-and-Utilities#flowercheck) runtime hook.
