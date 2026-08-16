4. Blocks

Use `REG.blockBuilder()`. **Every block registration also registers the corresponding `BlockItem`** under the same id, so you never forget the item.

### 4.1 Basic blocks

    BlockBuilder BLOCKS = REG.blockBuilder();
    
    DeferredBlock<Block> RUBY_BLOCK = BLOCKS.basic("ruby_block", 5.0F);  // hardness 5

### 4.2 Ore

`ore(name, hardness)` adds `requiresCorrectToolForDrops()` and a sensible strength value. Remember to add loot-table entries via DataProvider or your own `LootModifier` — ores don't drop themselves unless you add Silk Touch.

    DeferredBlock<Block> RUBY_ORE        = BLOCKS.ore("ruby_ore", 4.0F);          // overworld ore
    DeferredBlock<Block> DEEPSLATE_RUBY_ORE = BLOCKS.ore("deepslate_ruby_ore", 4.5F);
    DeferredBlock<Block> NETHER_RUBY_ORE = BLOCKS.ore("nether_ruby_ore", 3.0F);

### 4.3 Wood / Stone variants

For every block registered through these helpers, the linked BlockItem is registered automatically. (NOTE: these helpers create `Block` instances; shape-sensitive variants like slabs need a custom class or can be registered via `.custom(name, properties, Block::new)`.)

    DeferredBlock<Block> OAK_TABLE    = BLOCKS.table("oak_table", 2.0F, SoundType.WOOD);
    DeferredBlock<Block> RUBY_PILLAR  = BLOCKS.pillar("ruby_pillar", 4.0F);

### 4.4 Full control

If you need a custom Block subclass, use `.registerBlock(name, factory, properties)` and `.registerBlockItem(name, itemFactory)` manually.