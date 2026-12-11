> **语言 / Language**: [English](Getting-Started) | **简体中文**

# 快速上手

## 环境与依赖

- **Minecraft**：`1.21.1`（NeoForge）
- **必选前置**：
  - `KubeJS`（KubeJS 7）
  - `Productive Bees`（内嵌 `ProductiveLib`）
- **可选联动**：
  - `JEI` — 自动在原生培育分类展示自定义孵化器配方，并新增“蜂蜜发电机燃料”与“破坏方块生成蜜蜂”两个独立分类。
  - `ProbeJS` — 自动读取模组内置的 `docs/productivebees_js.d.ts` 提供完整类型补全。

## 脚本目录分工

- `kubejs/startup_scripts/*.js`：放置 `ProductiveBeesEvents.registerBees`，这样自定义蜜蜂会自动同步双端、生成中英文译名、进入创造标签页与初始 JEI。
- `kubejs/server_scripts/*.js`：放置 `ServerEvents.recipes`、`ProductiveBeesEvents.serverBees`、`registerGeneratorFuels`、`registerBlockBreakSpawns`、`registerCustomFlowers` 与全部 10 个运行时事件钩子；修改后直接执行 `/reload` 即时生效。

## 完整入门示例

### 1. 启动期注册自定义蜜蜂（`kubejs/startup_scripts/bees.js`）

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
      .description('zh_cn', '采集高纯度魔力晶体并产出秘银蜜脾。')
      .withDefaultHiveProduce(0.05)
      .withCentrifugeOutput('minecraft:diamond', 1, 2, 0.35)
      .withCentrifugeOutput('productivebees:wax', 1, 1, 1.0)
      .withCentrifugeFluid('productivebees:honey', 150)
      .withCentrifugeTime(200)
  })
})
```

### 2. 服务端注册配方与扩展机制（`kubejs/server_scripts/bees.js`）

```js
ServerEvents.recipes(event => {
  // 真正可运行的自定义孵化器配方：鸡蛋 + 2x 回响碎片 -> 秘银蜂刷怪蛋
  event.recipes.productivebees.incubation(
    ProductiveBees.spawnEgg('mythril'),
    'minecraft:egg',
    'minecraft:echo_shard',
    240
  ).inputCount(1).catalystCount(2).energy(40)
})

// 蜂蜜发电机自定义岩浆燃料与糖转蜂蜜规则
ProductiveBeesEvents.registerGeneratorFuels(event => {
  event.addFluid('minecraft:lava', 120, 4)
  event.addItem('minecraft:sugar', 'productivebees:honey', 250)
})

// 无精准采集破坏紫水晶簇概率生成秘银蜂
ProductiveBeesEvents.registerBlockBreakSpawns(event => {
  event.add('mypack:amethyst_mythril', 'minecraft:amethyst_cluster', 'mythril')
    .chance(0.15)
    .count(1, 2)
    .requireNoSilkTouch(true)
})
```

修改 `server_scripts` 后在游戏内执行 `/reload` 即可生效——ProductiveBeesJS 会自动清理 Productive Bees 本体未清空的静态配方缓存。
