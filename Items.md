3. Items

Obtain the item builder via `REG.itemBuilder()`. All methods return a `DeferredItem<T>` — call `.get()` on it (after registration freeze) to retrieve the actual `Item` instance.

### 3.1 Basic items

    ItemBuilder ITEMS = REG.itemBuilder();
    
    // Simple stackable item
    DeferredItem<Item> RUBY = ITEMS.basic("ruby");
    
    // 64-stack limit is the default. Use properties() for custom settings:
    DeferredItem<Item> GEM = ITEMS.basic("rare_gem", new Item.Properties().stacksTo(16));
    
    // Fuel item (NOTE: 1.21 moved burn-time to Data Components;
    // the .fuel() method stores the value and reminds you to add
    // the FUEL component via NeoForge's AttachCapabilities / ItemProperty events)
    DeferredItem<Item> COKE = ITEMS.fuel("coke", 2400);   // 2400 ticks = 1 coal coke burn

### 3.2 Tools

Every tool (sword / pickaxe / axe / shovel / hoe) takes a `Tier` and optional `Item.Properties`. In 1.21.1 the `Tier` alone defines attack damage, attack speed, durability, enchantability, and mining level — no extra numeric parameters are required.

    DeferredItem<SwordItem>   RUBY_SWORD   = ITEMS.sword("ruby_sword",   ModTiers.RUBY);
    DeferredItem<PickaxeItem> RUBY_PICKAXE = ITEMS.pickaxe("ruby_pickaxe", ModTiers.RUBY);
    DeferredItem<AxeItem>     RUBY_AXE     = ITEMS.axe("ruby_axe",       ModTiers.RUBY);
    DeferredItem<ShovelItem>  RUBY_SHOVEL  = ITEMS.shovel("ruby_shovel", ModTiers.RUBY);
    DeferredItem<HoeItem>     RUBY_HOE     = ITEMS.hoe("ruby_hoe",       ModTiers.RUBY);

For convenience, `TierHelper.register(...)` is provided to create custom tiers backed by `Tier` records:

    public static final Tier RUBY = TierHelper.register(
            "ruby",           // name for Holder lookup
            4,                // harvest level (diamond = 4)
            1800,             // durability
            8.0F,             // mining speed
            3.0F,             // attack damage bonus (tools add this on top of their base)
            14,               // enchantability (gold = 22, iron = 14)
            Tags.Blocks.NEEDS_DIAMOND_TOOL,   // incorrect-tool drop tag
            () -> Ingredient.of(ModItems.RUBY.get())  // repair ingredient
    );

### 3.3 Armors

1.21.1 `ArmorItem` requires `Holder<ArmorMaterial>` rather than the raw material. Quick Registration provides `ArmorMaterialHelper.register(...)` which returns the `Holder<ArmorMaterial>` directly.

    Holder<ArmorMaterial> RUBY_MAT = ArmorMaterialHelper.register(
            "ruby",
            Map.of(ArmorItem.Type.HELMET, 4, ArmorItem.Type.CHESTPLATE, 9,
                   ArmorItem.Type.LEGGINGS, 7, ArmorItem.Type.BOOTS, 4),  // defence values
            18,    // enchantability
            SoundEvents.ARMOR_EQUIP_DIAMOND,
            () -> Ingredient.of(ModItems.RUBY.get()),
            List.of(new ArmorMaterial.Layer(ResourceLocation.fromNamespaceAndPath(MOD_ID, "ruby"))),
            0.1F,  // toughness
            0.0F   // knockback resistance
    );
    
    DeferredItem<ArmorItem> RUBY_HELMET     = ITEMS.helmet("ruby_helmet",     RUBY_MAT);
    DeferredItem<ArmorItem> RUBY_CHESTPLATE = ITEMS.chestplate("ruby_chestplate", RUBY_MAT);
    DeferredItem<ArmorItem> RUBY_LEGGINGS   = ITEMS.leggings("ruby_leggings", RUBY_MAT);
    DeferredItem<ArmorItem> RUBY_BOOTS      = ITEMS.boots("ruby_boots",       RUBY_MAT);

### 3.4 Food items

    FoodProperties APPLE_PIE = new FoodProperties.Builder()
            .nutrition(8).saturationModifier(0.6F).build();
    
    DeferredItem<Item> APPLE_PIE_ITEM = ITEMS.food("apple_pie", APPLE_PIE);