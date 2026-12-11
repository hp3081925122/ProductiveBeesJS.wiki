> **语言 / Language**: [English](Runtime-Hooks-and-Utilities) | **简体中文**

# 运行时钩子与全局工具 API

全部运行时钩子均写在 `kubejs/server_scripts/*.js` 中，当脚本未注册监听器时**零额外性能开销**。

---

## 10 大运行时事件钩子

| 事件名 | 触发时机 | 主要字段与修改方法 |
|---|---|---|
| `beePollination` | 蜜蜂完成采蜜 | `level`、`dimension`、`bee`、`beeId`、`flowerPos`、`flowerState`、`flowerBlock`、`cancel()` |
| `beeRelease` | 蜜蜂从蜂箱/独居巢飞出 | `level`、`dimension`、`bee`、`beeId`、`hiveBlockEntity`、`pos`、`state`、`block`、`releaseStatus`、`honeyDelivered`、`simulated`、`cancel()` |
| `validUpgrades` | 机器/蜂箱收集有效升级卡 | `blockEntity`、`blockId`、`blockEntityTypeId`、`validUpgradeIds`、`add(itemId)`、`remove(itemId)`、`clear()` |
| `entityFilter` | 实体过滤升级卡右键生物录入 | `level`、`entity`、`entityId`、`key`、`setKey(newKey)`、`cancel()` |
| `hiveProduce` | 高级蜂箱结算蜜蜂产出 | `level`、`dimension`、`hive`、`pos`、`bee`、`beeId`、`combBlockUpgrade`、`simulated`、`upgradeModifier`、`outputs`、`addOutput(stack)`、`clearOutputs()`、`setOutputs(list)`、`cancel()` |
| `centrifugeComplete` | 离心机/电动/加热离心机结算 | `level`、`centrifuge`、`pos`、`heated`、`powered`、`recipeId`、`input`、`batchMultiplier`、`stripWax`、`itemOutputs`、`fluidOutput`、`addItemOutput(stack)`、`clearItemOutputs()`、`setItemOutputs(list)`、`setFluidOutput(fluid)`、`cancel()` |
| `beeConversion` | 玩家手持物品右键蜜蜂转化 | `level`、`player`、`sourceBee`、`sourceBeeId`、`item`、`resultBeeId`、`consumeItem`、`setResultBeeId(id)`、`setConsumeItem(bool)`、`cancel()` |
| `beeBreeding` | 自然交配、蜂箱幼蜂升级或繁殖室 | `level`、`parent1`、`parent2`、`parent1Id`、`parent2Id`、`offspringBeeId`、`defaultOffspring`、`setOffspringBeeId(id)`、`cancel()` |
| `geneExtract` | 基因提取（`bottler_squash`、`centrifuge_bottle`、`hive_sampler`） | `level`、`pos`、`source`、`bee`、`beeId`、`outputs`、`addOutput(stack)`、`clearOutputs()`、`setOutputs(list)`、`cancel()` |
| `flowerCheck` | 蜜蜂判定目标方块是否为合法花朵 | `level`、`dimension`、`bee`、`beeId`、`flowerPos`、`flowerState`、`flowerBlock`、`defaultResult`、`allow()`、`deny()`、`setAllowed(bool)` |

### 钩子示例

```js
// 允许孵化器安装产能升级卡
ProductiveBeesEvents.validUpgrades(event => {
  if (event.blockId == 'productivebees:incubator') {
    event.add('productivelib:upgrade_productivity')
  }
})

// 离心机完成指定配方时额外追加产物
ProductiveBeesEvents.centrifugeComplete(event => {
  if (String(event.recipeId) == 'mypack:special_comb') {
    event.addItemOutput('3x minecraft:lapis_lazuli')
  }
})

// 动态覆盖花朵合法性判定
ProductiveBeesEvents.flowerCheck(event => {
  if (event.beeId == 'productivebees:mythril') {
    if (event.flowerBlock.id == 'minecraft:emerald_block') event.allow()
    if (event.flowerBlock.id == 'minecraft:diamond_block') event.deny()
  }
})
```

---

## 全局工具对象 `ProductiveBees.*`（27 个方法）

### 物品与原料构造
- `ProductiveBees.comb(beeId, count?)` — 构造可配置蜜脾 `ItemStack`
- `ProductiveBees.combBlock(beeId, count?)` — 构造可配置蜜脾块 `ItemStack`
- `ProductiveBees.combIngredient(beeId)` — 构造带组件匹配的蜜脾 `Ingredient`
- `ProductiveBees.combBlockIngredient(beeId)` — 构造带组件匹配的蜜脾块 `Ingredient`
- `ProductiveBees.spawnEgg(beeId, count?)` — 构造可配置蜜蜂刷怪蛋
- `ProductiveBees.gene(attribute, value, purity, count?)` — 构造基因物品
- `ProductiveBees.typeGene(beeId, purity?)` — 构造蜂种类型基因
- `ProductiveBees.typeHoneyTreat(beeId, purity)` — 构造含蜂种基因的蜂蜜零食
- `ProductiveBees.honeyTreat(geneMap, purity?)` — 构造含多维基因的蜂蜜零食
- `ProductiveBees.beeCage(level, beeId, attributes?)` — 构造装有指定蜜蜂的蜂笼
- `ProductiveBees.sturdyBeeCage(level, beeId, attributes?)` — 构造装有指定蜜蜂的坚固蜂笼
- `ProductiveBees.chancedOutput(itemOrTag, min, max, chance)` — 构造概率区间产出对象

### 实体基因、生成与注册表查询
- `ProductiveBees.getBeeId(entity)` — 获取蜜蜂实体规范化 ID
- `ProductiveBees.isConfigurableBee(entity)` — 判断是否为可配置蜜蜂
- `ProductiveBees.setConfigurableBeeType(entity, beeId, resetAttributes)` — 原地切换可配置蜜蜂类型
- `ProductiveBees.getBeeGene(entity, attribute)` / `getBeeGenes(entity)` — 读取单个或全部 5 维基因
- `ProductiveBees.setBeeGene(entity, attribute, value)` / `setBeeGenes(entity, geneMap)` — 写入蜜蜂实体基因
- `ProductiveBees.readItemGenes(stack)` — 读取基因或蜂蜜零食中的基因数组 `[{ attribute, value, purity }, ...]`
- `ProductiveBees.spawnBee(level, beeId, x, y, z, attributes?)` — 在世界指定坐标生成指定基因蜜蜂
- `ProductiveBees.getConfigurableBeeIds()` / `getAllBeeIds()` — 列出全部可配置/所有蜜蜂 ID
- `ProductiveBees.beeExists(beeId)` — 判断蜜蜂是否存在（同步感知 `event.disable(...)`）
- `ProductiveBees.getBeeData(beeId)` — 读取可配置蜜蜂原始 NBT 定义
- `ProductiveBees.getHiveBeeCount(level, pos)` — 获取高级蜂箱当前蜜蜂数量
- `ProductiveBees.clearRecipeCaches()` — 手动清理本体静态配方缓存（`/reload` 时亦会自动调用）
