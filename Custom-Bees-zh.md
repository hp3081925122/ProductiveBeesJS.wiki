> **语言 / Language**: [English](Custom-Bees) | **简体中文**

# 声明式新增、修改与禁用蜜蜂

推荐在 `kubejs/startup_scripts` 中使用 `ProductiveBeesEvents.registerBees`（自动同步双端、生成多语言译名、加入创造标签页与初始 JEI）；若只需要服务端热重载覆写，也可在 `kubejs/server_scripts` 中使用 `ProductiveBeesEvents.serverBees`。

## 事件入口方法

| 方法 | 说明 |
|---|---|
| `event.create(beeId, bee => ...)` / `event.bee(...)` | 声明一只全新可配置蜜蜂（自动规范化为 `productivebees:<name>`）。 |
| `event.modify(beeId, bee => ...)` | 跨子目录增量修改任意本体蜜蜂，仅覆写显式设置的字段，其余字段完整保留。 |
| `event.disable(...beeIds)` / `event.remove(...beeIds)` | 彻底禁用一只或多只蜜蜂，并令 `productivebees:bee_exists` 条件返回 `false`，同步关闭其关联配方。 |

## 构建器全量方法一览

### 外观与渲染
- `.primaryColor(color)`、`.secondaryColor(color)`、`.tertiaryColor(color)`、`.colors(p, s, t)`（支持 `'#4fd1e8'` 十六进制或整数 RGB）
- `.particleColor(color)`、`.particleType('drip' | 'pop' | 'lava' | 'portal' | 'rising')`、`.colorCycle(bool)`
- `.renderer('default' | 'default_crystal' | 'default_shell' | 'default_foliage' | 'elvis' | 'small' | 'slim' | 'tiny' | 'thicc' | 'translucent_with_center')`
- `.renderTransform('none' | 'flipped')`、`.beeTexture(path)`、`.translucent(bool)`、`.useGlowLayer(bool)`、`.model(id)`、`.animation(id)`

### 花朵、体型与特性
- `.flowerTag(tag)`、`.flowerBlock(blockId)`、`.flowerItem(itemId)`、`.flowerFluid(fluidOrTag)`、`.flowerEntityTag(entityTag)`、`.flowerType('blocks' | 'entity_types')`、`.nestingPreference(blockTag)`
- `.size(float)`、`.pollinatedSize(float)`、`.speed(float)`、`.attack(damage)`、`.breedingItem(itemOrTag, count?)`、`.selfbreed(bool)`、`.createComb(bool)`
- `.attackResponse('fire' | 'lava')`、`.postPollination('amber_encase' | 'bonemeal' | 'force_grow_crop' | 'sus')`
- 布尔特性：`.fireproof()`、`.withered()`、`.blinding()`、`.draconic()`、`.slimy()`、`.teleporting()`、`.munchies()`、`.redstoned()`、`.stringy()`、`.stingless()`、`.waterproof()`、`.coldResistant()`、`.selfheal()`、`.irradiated()`
- `.invulnerableTo(...damageMsgIds)`

### 5 维基因与真实生效的被动药水光环
- `.productivity('normal' | 'medium' | 'high' | 'very_high')`
- `.endurance('weak' | 'normal' | 'medium' | 'strong')`
- `.temper('passive' | 'normal' | 'aggressive' | 'hostile')`
- `.behavior('diurnal' | 'nocturnal' | 'metaturnal')`
- `.weatherTolerance('none' | 'rain' | 'any')`
- `.attribute(attr, value)`
- `.passiveEffect(effectId, durationTicks)` — **ProductiveBeesJS 已修复本体 `BeeEffect` 反序列化使用 `Holder.direct` 导致的异常**，自定义与修改蜜蜂的被动药水光环可真实给予附近玩家标准注册药水效果。

### 多语言译名与一键默认配方
- `.group(name)`、`.displayName(enName)` / `.displayName(langCode, text)`、`.description(enDesc)` / `.description(langCode, text)`、`.descriptionKey(langKey)`
- `.withDefaultHiveProduce(pollenChance?)` — 自动生成该蜜蜂的高级蜂箱产蜜脾配方。
- `.withCentrifugeOutput(itemOrTag, chance?)` / `.withCentrifugeOutput(itemOrTag, min, max, chance)` — 为自动生成的离心配方追加产物。
- `.withCentrifugeFluid(fluidOrTag, amount)`、`.withCentrifugeTime(ticks)`
- `.rawProperty(key, value)` — 直接写入任意原生 JSON 字段。

## 示例：增量修改与禁用本体蜜蜂

```js
ProductiveBeesEvents.registerBees(event => {
  // 无需关心 gems/ 子目录，直接增量修改本体钻石蜂
  event.modify('diamond', bee => {
    bee.weatherTolerance('any')
      .passiveEffect('minecraft:night_vision', 240)
  })

  // 彻底禁用末影龙蜂并自动关闭其 bee_exists 条件配方
  event.disable('draconic')
})
```
