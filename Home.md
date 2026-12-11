> **Language**: **English** | [简体中文](Home-zh)

# ProductiveBeesJS Wiki

**ProductiveBeesJS** (`productivebees_js`) is a comprehensive **KubeJS 7** addon for **Productive Bees** on **Minecraft 1.21.1 NeoForge**. It exposes every Productive Bees recipe type, real custom Incubator recipes, declarative bee registration/modification/disabling, hot-reloadable machine & world mechanics, 10 runtime event hooks, 27 global utility methods, reload cache fixes, and optional JEI integration.

## Core Capabilities

| Area | Highlights |
|---|---|
| **11 Recipe Schemas** | All 10 built-in Productive Bees recipe types plus real runnable `incubation` recipes (`productivebees_js:incubation`), `'comb:<bee>'` / `'comb_block:<bee>'` shorthands, `'min-max x item @ chance%'` outputs, and custom Bottler input slot support. |
| **Declarative Bees** | `ProductiveBeesEvents.registerBees` (startup) and `serverBees` (reloadable) to `create`, incrementally `modify` (regardless of subdirectory), or `disable` bees with automatic lang keys, default hive/centrifuge recipes, and working `.passiveEffect(...)` auras. |
| **Machine & World Extensions** | Custom Honey Generator fluid & item fuels (`registerGeneratorFuels`), block-break bee spawning (`registerBlockBreakSpawns`), and extra valid flowers (`registerCustomFlowers`), with dedicated JEI categories. |
| **10 Runtime Hooks** | `beePollination`, `beeRelease`, `validUpgrades`, `entityFilter`, `hiveProduce`, `centrifugeComplete`, `beeConversion`, `beeBreeding`, `geneExtract`, and `flowerCheck` — zero overhead when no listener is registered. |
| **Utilities & Reload Fixes** | Global `ProductiveBees.*` helper (27 methods for combs, spawn eggs, genes, honey treats, bee cages, entity genetics, and spawning) plus automatic static recipe cache cleanup on `/reload`. |

## Documentation Pages

1. [Getting Started](Getting-Started) — Requirements, script layout, and a complete end-to-end example.
2. [Recipe Schemas (All 11 Types)](Recipe-Schemas) — Full syntax for every recipe schema, comb shorthands, chanced outputs, and custom Incubator/Bottler support.
3. [Custom, Modified & Disabled Bees](Custom-Bees) — All `BeeDefinitionBuilder` methods, renderers, genetics, passive effects, and auto-generated recipes/lang.
4. [Generator Fuels, Block Spawns & Flowers](World-and-Machine-Extensions) — Hot-reloadable extensions and optional JEI categories.
5. [Runtime Hooks & Utilities](Runtime-Hooks-and-Utilities) — All 10 runtime events and all 27 `ProductiveBees.*` methods.

## Links

- **GitHub Repository**: https://github.com/hp3081925122/ProductiveBeesJS
- **ProbeJS Type Definitions**: Bundled automatically via `docs/productivebees_js.d.ts`
