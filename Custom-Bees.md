> **Language**: **English** | [简体中文](Custom-Bees-zh)

# Custom, Modified & Disabled Bees

Use `ProductiveBeesEvents.registerBees` in `kubejs/startup_scripts` (recommended — syncs to client, generates lang keys, creative tab items, and JEI entries) or `ProductiveBeesEvents.serverBees` in `kubejs/server_scripts` for hot-reloadable overrides.

## Event Methods

| Method | Description |
|---|---|
| `event.create(beeId, bee => ...)` / `event.bee(...)` | Defines a brand-new configurable bee (normalized to `productivebees:<name>`). |
| `event.modify(beeId, bee => ...)` | Incrementally patches any built-in bee regardless of its data subdirectory; only touched fields are overwritten. |
| `event.disable(...beeIds)` / `event.remove(...beeIds)` | Disables one or more bees and causes `productivebees:bee_exists` conditions to return `false`, automatically turning off dependent recipes. |

## Complete Builder Reference

### Appearance & Model
- `.primaryColor(color)`, `.secondaryColor(color)`, `.tertiaryColor(color)`, `.colors(p, s, t)` — accepts hex strings (`'#4fd1e8'`) or integer RGB.
- `.particleColor(color)`, `.particleType('drip' | 'pop' | 'lava' | 'portal' | 'rising')`, `.colorCycle(bool)`
- `.renderer('default' | 'default_crystal' | 'default_shell' | 'default_foliage' | 'elvis' | 'small' | 'slim' | 'tiny' | 'thicc' | 'translucent_with_center')`
- `.renderTransform('none' | 'flipped')`, `.beeTexture(path)`, `.translucent(bool)`, `.useGlowLayer(bool)`, `.model(id)`, `.animation(id)`

### Flowers, Size & Behavior
- `.flowerTag(tag)`, `.flowerBlock(blockId)`, `.flowerItem(itemId)`, `.flowerFluid(fluidOrTag)`, `.flowerEntityTag(entityTag)`, `.flowerType('blocks' | 'entity_types')`, `.nestingPreference(blockTag)`
- `.size(float)`, `.pollinatedSize(float)`, `.speed(float)`, `.attack(damage)`, `.breedingItem(itemOrTag, count?)`, `.selfbreed(bool)`, `.createComb(bool)`
- `.attackResponse('fire' | 'lava')`, `.postPollination('amber_encase' | 'bonemeal' | 'force_grow_crop' | 'sus')`
- Boolean traits: `.fireproof()`, `.withered()`, `.blinding()`, `.draconic()`, `.slimy()`, `.teleporting()`, `.munchies()`, `.redstoned()`, `.stringy()`, `.stingless()`, `.waterproof()`, `.coldResistant()`, `.selfheal()`, `.irradiated()`
- `.invulnerableTo(...damageMsgIds)`

### Genetics & Working Passive Potion Auras
- `.productivity('normal' | 'medium' | 'high' | 'very_high')`
- `.endurance('weak' | 'normal' | 'medium' | 'strong')`
- `.temper('passive' | 'normal' | 'aggressive' | 'hostile')`
- `.behavior('diurnal' | 'nocturnal' | 'metaturnal')`
- `.weatherTolerance('none' | 'rain' | 'any')`
- `.attribute(attr, value)`
- `.passiveEffect(effectId, durationTicks)` — **ProductiveBeesJS fixes Productive Bees' broken `Holder.direct` deserialization**, so passive potion auras cleanly apply standard registered effects to nearby players!

### Translations, Metadata & Auto-Generated Recipes
- `.group(name)`, `.displayName(enName)` / `.displayName(langCode, text)`, `.description(enDesc)` / `.description(langCode, text)`, `.descriptionKey(langKey)`
- `.withDefaultHiveProduce(pollenChance?)` — automatically generates an Advanced Beehive produce recipe yielding this bee's comb.
- `.withCentrifugeOutput(itemOrTag, chance?)` / `.withCentrifugeOutput(itemOrTag, min, max, chance)` — adds outputs to the auto-generated centrifuge recipe.
- `.withCentrifugeFluid(fluidOrTag, amount)`, `.withCentrifugeTime(ticks)`
- `.rawProperty(key, value)` — writes any raw JSON property directly onto the bee definition.

## Example: Modify & Disable Built-in Bees

```js
ProductiveBeesEvents.registerBees(event => {
  // Incrementally patch built-in Diamond Bee without guessing its gems/ folder
  event.modify('diamond', bee => {
    bee.weatherTolerance('any')
      .passiveEffect('minecraft:night_vision', 240)
  })

  // Completely disable Draconic Bee and its bee_exists recipes
  event.disable('draconic')
})
```
