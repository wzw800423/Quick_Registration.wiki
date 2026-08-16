7. Data Generation (Datagen)

All Datagen helpers are channelled through `DataGenHelper.create(GatherDataEvent, modId)` — this ensures providers are registered on the correct `includeServer` / `includeClient` phases.

Register the listener in your mod constructor:

    // In MyMod(IEventBus bus)
    bus.addListener(MyMod::gatherData);
    
    private static void gatherData(GatherDataEvent event) {
        DataGenHelper.create(event, MyMod.MOD_ID)
    
            // ── 7.1 Language files ─────────────────────────────────
            .enLang(lang -> {
                lang.item(ModItems.RUBY,        "Ruby");
                lang.block(ModBlocks.RUBY_BLOCK, "Block of Ruby");
                lang.block(ModBlocks.RUBY_ORE,   "Ruby Ore");
                lang.fluid(ModFluids.RUBY_WATER.source(),     "Ruby Water");
                lang.fluidBucket(ModFluids.RUBY_WATER.bucket(), "Ruby Water Bucket");
                lang.fluidType(ModFluids.RUBY_WATER.fluidType(), "Ruby Water");
                lang.creativeTab("main", "My Mod");
                lang.block(ModStations.ARCANE_WORKBENCH.getBlock(), "Arcane Workbench");
            })
            .zhCnLang(lang -> {
                lang.item(ModItems.RUBY,        "红宝石");
                lang.block(ModBlocks.RUBY_BLOCK, "红宝石块");
                lang.creativeTab("main", "我的模组");
            })
    
            // ── 7.2 Vanilla recipes (crafting table, furnace, etc.) ──
            .recipes(recipes -> {
                recipes.shaped("ruby_block", ModBlocks.RUBY_BLOCK.get())
                        .pattern("###").pattern("###").pattern("###")
                        .define('#', ModItems.RUBY.get())
                        .unlockedBy("has_ruby", ModItems.RUBY.get())
                        .save();
    
                recipes.shapeless("ruby_from_block", ModItems.RUBY.get(), 9)
                        .requires(ModBlocks.RUBY_BLOCK.get())
                        .unlockedBy("has_ruby_block", ModBlocks.RUBY_BLOCK.get())
                        .save();
    
                recipes.smelting("ruby_from_ore", ModItems.RUBY.get())
                        .ingredient(ModBlocks.RUBY_ORE.get())
                        .experience(0.7F)
                        .cookingTime(200)
                        .save();
            })
    
            // ── 7.3 Custom station recipes (see §8) ─────────────────
            .customRecipes(ModRecipes.ARCANE, r -> {
                r.shaped("magic_ruby", ModItems.MAGIC_RUBY.get())
                        .pattern(" R ").pattern("RLR").pattern(" R ")
                        .define('R', ModItems.RUBY.get())
                        .define('L', Items.LAPIS_LAZULI)
                        .save();
            })
    
            // ── 7.4 Fluid models (blockstate + block model + bucket model) ──
            .fluidModels(fluids -> {
                fluids.register(ModFluids.RUBY_WATER);
                fluids.register(ModFluids.MOLTEN_RUBY);
            });
    }

### 7.1 Quick Recipe Cheatsheet

| Type | Method | Notes |
| --- | --- | --- |
| Shaped (fixed pattern) | `.shaped(name, result[, count])` | `.pattern() × N` + `.define(char, item/tag)` |
| Shapeless | `.shapeless(name, result[, count])` | `.requires(item/tag[, count])` |
| Smelting | `.smelting(name, result)` | `.ingredient(x).experience(f).cookingTime(t)` |
| Blasting | `.blasting(name, result)` | Same fields, 2× smelting speed by convention |
| Smoking | `.smoking(name, result)` | Food only, 2× smelting speed |
| Campfire | `.campfire(name, result)` | Food only, 3× smelting time |
| Stonecutting | `.stonecutting(name, result)` | `.ingredient(x)` |

**NOTE on `unlockedBy`:** The builder API accepts and stores the condition; Quick Registration translates the "has item" / "has tag" condition into a valid advancement via `RecipeProvider.has(item)`. This is identical semantics to vanilla recipe providers.

### 7.2 What Quick Registration does **NOT** generate

* Block models for ordinary blocks (`blockstates/*.json`, `models/block/*.json`, `models/item/*.json`)
* Block loot tables
* Fluid still/flowing PNG textures (those are pure art assets)

You still author these manually or with a dedicated model-data provider. Quick Registration intentionally skips them to keep model/texture customisation simple (the "place your PNGs at X and reference Y model" workflow is friendlier than fighting a generator).