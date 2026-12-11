> **语言 / Language**: [English](Home) | **简体中文**

# ProductiveBeesJS 维基文档

**ProductiveBeesJS**（`productivebees_js`）是面向 **Minecraft 1.21.1 NeoForge** 的 **Productive Bees（资源蜜蜂）** 全功能 **KubeJS 7** 附属模组，覆盖全部 10 大本体配方 Schema、真正可运行的自定义孵化器配方、声明式新增/修改/禁用蜜蜂、热重载机器与世界机制扩展、10 大运行时事件钩子、27 个全局工具方法、热重载静态缓存修复与可选 JEI 集成。

## 核心功能总览

| 模块 | 主要能力 |
|---|---|
| **11 大配方 Schema** | 覆盖全部 10 类本体配方 + 真正可运行的自定义孵化器配方（`productivebees_js:incubation`）；支持 `'comb:<bee>'` / `'comb_block:<bee>'` 简写、`'min-max x item @ chance%'` 概率区间产出，并解除装瓶机输入槽硬编码限制。 |
| **声明式蜜蜂系统** | `ProductiveBeesEvents.registerBees`（启动期）与 `serverBees`（热重载）支持 `create` 新增、跨子目录增量 `modify` 与彻底 `disable`，自动生成多语言译名、默认蜂箱/离心配方与真实生效的 `.passiveEffect(...)` 被动药水光环。 |
| **机器与世界扩展** | 自定义蜂蜜发电机流体/物品燃料（`registerGeneratorFuels`）、破坏方块生成蜜蜂（`registerBlockBreakSpawns`）与声明式额外花朵（`registerCustomFlowers`），前两项自动提供独立 JEI 分类。 |
| **10 大运行时钩子** | `beePollination`、`beeRelease`、`validUpgrades`、`entityFilter`、`hiveProduce`、`centrifugeComplete`、`beeConversion`、`beeBreeding`、`geneExtract`、`flowerCheck`；未监听时零额外开销。 |
| **全局工具与热重载修复** | `ProductiveBees.*` 全局对象（27 个物品/基因/实体/刷怪辅助方法），并在 `/reload` 时自动清理本体静态配方缓存。 |

## 文档导航

1. [快速上手](Getting-Started-zh) — 前置依赖、脚本位置与完整入门示例。
2. [全量配方 Schema（11 类）](Recipe-Schemas-zh) — 全部 11 类配方完整写法、蜜脾简写、概率区间语法与孵化器/装瓶机说明。
3. [声明式新增、修改与禁用蜜蜂](Custom-Bees-zh) — `BeeDefinitionBuilder` 全量链式方法、渲染器、基因、被动光环与自动翻译/配方。
4. [发电机燃料、破坏生成与额外花朵](World-and-Machine-Extensions-zh) — 三大热重载扩展机制与可选 JEI 展示。
5. [运行时钩子与全局工具 API](Runtime-Hooks-and-Utilities-zh) — 10 个运行时事件字段/方法表与 27 个 `ProductiveBees.*` 工具函数。

## 相关链接

- **GitHub 仓库**：https://github.com/hp3081925122/ProductiveBeesJS
- **ProbeJS 类型提示**：模组内已自动附带 `docs/productivebees_js.d.ts`
