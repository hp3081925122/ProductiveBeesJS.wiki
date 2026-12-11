> **语言 / Language**: [English](World-and-Machine-Extensions) | **简体中文**

# 发电机燃料、破坏生成与额外花朵

以下三大扩展均写在 `kubejs/server_scripts/*.js` 中，支持 `/reload` 实时热重载，并自动同步至客户端用于 JEI 展示。

---

## 1. 蜂蜜发电机自定义燃料（`registerGeneratorFuels`）

为 **蜂蜜发电机（Honey Generator）** 注册自定义流体燃料（自定义发电速率 FE/t 与消耗速率 mB/t）和物品转液体规则，也可关闭本体默认的蜂蜜燃料或默认物品输入。

```js
ProductiveBeesEvents.registerGeneratorFuels(event => {
  // 流体或流体标签, 发电速率 (FE/t), 可选消耗速率 (mB/t，默认 1)
  event.addFluid('minecraft:lava', 120, 4)

  // 物品或物品标签, 目标流体 ID, 产出流体量 (mB), 可选剩余容器物品 ID
  event.addItem('minecraft:sugar', 'productivebees:honey', 250)
  event.addItem('minecraft:magma_cream', 'minecraft:lava', 500)

  // 可选：关闭本体默认蜂蜜发电或默认蜂蜜物品输入
  // event.disableDefaultHoney(true)
  // event.disableDefaultItems(true)
})
```

安装 JEI 后，所有注册的流体燃料与物品转液体规则会自动出现在 **蜂蜜发电机燃料** 独立分类中。

---

## 2. 破坏方块生成蜜蜂（`registerBlockBreakSpawns`）

玩家破坏指定方块或 `#方块标签` 时概率生成指定蜜蜂，支持方块状态属性匹配、数量区间、仇恨开关、创造模式忽略与精准采集排除。

```js
ProductiveBeesEvents.registerBlockBreakSpawns(event => {
  event.add('mypack:amethyst_mythril', 'minecraft:amethyst_cluster', 'mythril')
    .chance(0.15)              // 触发概率 0.0 ~ 1.0
    .count(1, 2)               // 固定数量 count(n) 或区间 count(min, max)
    .angry(false)              // 生成后是否激怒攻击玩家
    .ignoreCreative(true)      // 创造模式是否跳过生成
    .requireNoSilkTouch(true)  // 精准采集挖掘时是否跳过生成
    // .blockProperty('age', '7') // 可选：要求方块状态属性精确匹配

  // 可选：关闭本体内置的可可豆 / 幽暗瓜破坏生成蜜蜂
  // event.disableDefaultSugarbag(true)
  // event.disableDefaultUtheric(true)
})
```

安装 JEI 后，所有注册规则会自动展示在 **破坏方块生成蜜蜂** 独立分类中。

---

## 3. 声明式追加额外花朵（`registerCustomFlowers`）

为任意蜜蜂（含特种蜂如 `productivebees:quarry_bee` 或通配符 `'*'`）声明式追加额外合法花朵方块、喂食槽物品、流体或生物。

```js
ProductiveBeesEvents.registerCustomFlowers(event => {
  event.addBlock('mythril', 'minecraft:budding_amethyst')
  event.addBlock('productivebees:quarry_bee', 'minecraft:deepslate')
  event.addItem('mythril', 'minecraft:amethyst_shard')
  event.addFluid('mythril', 'minecraft:lava')
  event.addEntity('*', '#minecraft:axolotl_always_hostiles')
})
```

若需要按坐标、维度或动态状态判定合法花朵，可配合 [`flowerCheck`](Runtime-Hooks-and-Utilities-zh#flowercheck) 运行时钩子使用。
