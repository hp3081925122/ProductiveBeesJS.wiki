> **语言 / Language**: [English](Recipe-Schemas) | **简体中文**

# 全量配方 Schema（11 类）

全部配方均在 `ServerEvents.recipes` 内通过 `event.recipes.productivebees.*` 注册。

## 智能简写语法

### 蜜蜂 ID 简写
所有接受蜜蜂 ID 的参数均支持短名（`'diamond'`、`'mythril'`）或完整 ID（`'productivebees:diamond'`），短名会自动规范化为 `productivebees:<name>`。

### 蜜脾组件原料简写
在离心机等支持蜜脾的原料位置可直接写：
- `'comb:diamond'` — 自动匹配带 `productivebees:bee_type = "productivebees:diamond"` 组件的 `productivebees:configurable_honeycomb`。
- `'comb_block:diamond'` — 自动匹配对应组件的 `productivebees:comb_block`。

### 概率区间产出语法
在 `centrifuge` 与 `advanced_beehive` 的输出数组中支持：
- 普通物品或蜜脾简写：`'productivebees:wax'`、`'comb:mythril'`
- 概率字符串简写：`'minecraft:amethyst_shard @ 15%'`
- 数量区间 + 概率简写：`'1-3x #c:gems/diamond @ 25%'`
- 对象写法：`{ item: 'minecraft:diamond', min: 1, max: 3, chance: 0.25 }`
- 工具函数：`ProductiveBees.chancedOutput('minecraft:diamond', 1, 3, 0.25)`

---

## 全部 11 类配方示例

```js
ServerEvents.recipes(event => {
  // 1. 离心机（输出数组, 输入原料, 可选流体输出, 可选耗时 ticks）
  event.recipes.productivebees.centrifuge(
    ['1-2x #c:gems/emerald @ 40%', 'productivebees:wax'],
    'comb:diamond',
    Fluid.of('productivebees:honey', 120),
    160
  )

  // 2. 高级蜂箱产出（输出数组, 蜜蜂 ID）
  event.recipes.productivebees.advanced_beehive(
    ['comb:mythril', 'minecraft:amethyst_shard @ 15%'],
    'mythril'
  )

  // 3. 蜜蜂繁殖（子代, 亲本1, 亲本2, 可选概率）
  event.recipes.productivebees.bee_breeding('mythril', 'diamond', 'ender', 0.05)

  // 4. 物品右键转化蜜蜂（目标蜂, 源蜂, 物品, 可选概率）
  event.recipes.productivebees.bee_conversion('mythril', 'diamond', 'minecraft:echo_shard', 0.8)

  // 5. 独居巢诱捕生成（结果蜜蜂数组, 巢穴方块, 群系/标签, 可选诱饵物品）
  event.recipes.productivebees.bee_spawning(
    ['mythril'],
    'productivebees:end_stone_nest',
    '#c:is_end',
    'minecraft:chorus_fruit'
  )

  // 6. 钓鱼钓蜂（蜜蜂 ID, 群系列表, 可选概率）
  event.recipes.productivebees.bee_fishing('mythril', ['minecraft:deep_ocean', 'minecraft:warm_ocean'], 0.05)

  // 7. 采蜜方块转化（蜜蜂数组, 源方块, 目标方块, 可选概率）
  event.recipes.productivebees.block_conversion(['mythril'], 'minecraft:amethyst_block', 'minecraft:budding_amethyst', 0.25)

  // 8. 喂食槽物品转化（产物物品, 蜜蜂数组, 输入物品, 可选概率）
  event.recipes.productivebees.item_conversion('minecraft:heart_of_the_sea', ['mythril'], 'minecraft:nautilus_shell', 0.2)

  // 9. 装瓶机（产物, 流体输入, 物品输入）
  // ProductiveBeesJS 已解除装瓶机 0 号槽玻璃瓶/桶/蜂脾硬编码限制，任意自定义物品输入均可放入加工！
  event.recipes.productivebees.bottler(
    'minecraft:experience_bottle',
    Fluid.of('productivebees:honey', 250),
    'minecraft:glass_bottle'
  )

  // 10. 蜜蜂 NBT 修改（蜜蜂, 物品, 属性名, 最小值, 最大值）
  event.recipes.productivebees.bee_nbt_changer('mythril', 'minecraft:golden_apple', 'health', 10, 40)

  // 11. 真正可运行的自定义孵化器配方（产物, 输入, 催化剂, 可选耗时 ticks）
  // 底层注册为 productivebees_js:incubation，可在孵化器中真实运行并自动显示于 JEI 培育分类。
  event.recipes.productivebees.incubation(
    ProductiveBees.spawnEgg('mythril'),
    'minecraft:egg',
    'minecraft:echo_shard',
    240
  ).inputCount(1).catalystCount(2).energy(40)
})
```

## 自定义孵化器配方链式配置

| 方法 | 说明 | 默认值 |
|---|---|---|
| `.inputCount(count)` | 输入槽消耗数量 | `1` |
| `.catalystCount(count)` | 催化剂槽消耗数量 | `1` |
| `.processingTime(ticks)` | 总孵化耗时（ticks） | `200` |
| `.energy(fePerTick)` | 每 tick 消耗的 FE 能量 | `10` |
