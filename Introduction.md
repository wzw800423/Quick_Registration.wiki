1. Introduction

Quick Registration is a **library mod for NeoForge** that dramatically reduces boilerplate when registering game objects — blocks, items, fluids, creative tabs, and even **custom crafting stations** (workbench-like blocks with your own recipe types).

Instead of writing dozens of `DeferredRegister.create(...).register(name, () -> new XxxBlock(...))` lines for each mod, you use typed **Builder** APIs that:

* Enforce per-category constructor signatures (tools, armors, ores, fuels, etc.).
* Register **block + BlockItem** together (the "create a block, create its item" pattern).
* Generate **language files (en_us / zh_cn) and crafting recipes** via NeoForge's Datagen system.
* Offer an integrated **FluidBuilder** that registers FluidType, source fluid, flowing fluid, LiquidBlock, and BucketItem in a single call.
* Ship a full **RecipeTypeBuilder + CraftingStationBuilder + Slot-based recipe matching** so you can replicate Eternal Guns Workshop-style (永恒枪械工坊:零) multi-stage crafting with zero hand-written `MenuType`, `BlockEntityType`, or `RecipeSerializer` plumbing.

Quick Registration is **multi-mod-safe**: each consuming mod gets its own `QuickRegistrationAPI` instance keyed by `modId`, so registries never collide.