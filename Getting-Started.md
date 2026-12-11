> **Language**: **English** | [简体中文](Getting-Started-zh)

# Getting Started

## Requirements

- **Minecraft**: `1.21.1` (NeoForge)
- **Required Dependencies**:
  - `KubeJS` (KubeJS 7)
  - `Productive Bees` (bundles `ProductiveLib`)
- **Optional Integrations**:
  - `JEI` — enables custom Incubator recipe display plus dedicated categories for Honey Generator Fuels and Block Break Bee Spawns.
  - `ProbeJS` — picks up bundled `docs/productivebees_js.d.ts` for full TypeScript autocomplete.

## Script Locations

- `kubejs/startup_scripts/*.js` — Use `ProductiveBeesEvents.registerBees` here so custom bees sync to both client and server, generate translations, appear in creative tabs, and register into JEI on startup.
- `kubejs/server_scripts/*.js` — Use `ServerEvents.recipes`, `ProductiveBeesEvents.serverBees`, `registerGeneratorFuels`, `registerBlockBreakSpawns`, `registerCustomFlowers`, and all 10 runtime event hooks here. Changes apply live on `/reload`.

## Minimal End-to-End Example

### 1. Define a Custom Bee (`kubejs/startup_scripts/bees.js`)

```js
ProductiveBeesEvents.registerBees(event => {
  event.create('mythril', bee => {
    bee.colors('#4fd1e8', '#1d3c4e', '#8af3ff')
      .particleColor('#4fd1e8')
      .particleType('rising')
      .renderer('default_crystal')
      .flowerTag('c:storage_blocks/diamond')
      .size(0.85)
      .speed(1.2)
      .fireproof(true)
      .stingless(true)
      .productivity('high')
      .endurance('strong')
      .behavior('metaturnal')
      .weatherTolerance('any')
      .passiveEffect('minecraft:haste', 200)
      .group('Custom')
      .displayName('en_us', 'Mythril Bee')
      .displayName('zh_cn', '秘银蜂')
      .description('en_us', 'Harvests arcane crystal blocks to produce Mythril Combs.')
      .withDefaultHiveProduce(0.05)
      .withCentrifugeOutput('minecraft:diamond', 1, 2, 0.35)
      .withCentrifugeOutput('productivebees:wax', 1, 1, 1.0)
      .withCentrifugeFluid('productivebees:honey', 150)
      .withCentrifugeTime(200)
  })
})
```

### 2. Add Recipes & Mechanics (`kubejs/server_scripts/bees.js`)

```js
ServerEvents.recipes(event => {
  // Custom Incubator recipe producing a Mythril Bee Spawn Egg
  event.recipes.productivebees.incubation(
    ProductiveBees.spawnEgg('mythril'),
    'minecraft:egg',
    'minecraft:echo_shard',
    240
  ).inputCount(1).catalystCount(2).energy(40)
})

// Allow Lava as a Honey Generator fuel and Sugar as a Honey item source
ProductiveBeesEvents.registerGeneratorFuels(event => {
  event.addFluid('minecraft:lava', 120, 4)
  event.addItem('minecraft:sugar', 'productivebees:honey', 250)
})

// Spawn Mythril Bees when breaking Amethyst Clusters without Silk Touch
ProductiveBeesEvents.registerBlockBreakSpawns(event => {
  event.add('mypack:amethyst_mythril', 'minecraft:amethyst_cluster', 'mythril')
    .chance(0.15)
    .count(1, 2)
    .requireNoSilkTouch(true)
})
```

Run `/reload` in-game to apply any `server_scripts` edits — ProductiveBeesJS automatically clears stale Productive Bees recipe caches so changes take effect immediately.
