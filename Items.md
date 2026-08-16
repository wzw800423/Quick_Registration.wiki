# Chapter 2 · Items
## 2.1 Basic Items

### Java

`public class ModItems {`
    `private static final ItemBuilder ITEMS = MyMod.REG.itemBuilder();`

    `public static final DeferredItem<Item> RUBY =`
            `ITEMS.basic("ruby");`

    `public static final DeferredItem<Item> RUBY_NON_STACKABLE =`
            `ITEMS.nonStackable("ruby_non_stackable");`

    `public static final DeferredItem<Item> RUBY_DURABLE =`
            `ITEMS.durable("ruby_durable", 256);`

    `public static final DeferredItem<Item> RUBY_CUSTOM =`
            `ITEMS.basic("ruby_custom", new Item.Properties().rarity(Rarity.RARE).fireResistant());`
`}`
## 2.2 Fuel & Food

### Java

`// Fuel: burn time in ticks (coal = 1600, lava bucket = 20000)`
`public static final DeferredItem<Item> COAL_DUST = ITEMS.fuel("coal_dust", 200);`

`// Food: provide a configured FoodProperties`
`public static final DeferredItem<Item> BERRY = ITEMS.food("berry",`
        `new FoodProperties.Builder()`
                `.nutrition(4)`
                `.saturationModifier(0.3F)`
                `.build());`
**Note: the fuel() helper is a placeholder. To actually register fuel values in 1.21, attach the DataComponents.FUEL component via a BuildCreativeModeTabContentsEvent or similar listener, or use NeoForge's FuelEvent/ItemComponent events.**

## 2.3 Tools (Sword / Pickaxe / Axe / Shovel / Hoe)
**1.21 simplified tool constructors — they take only a Tier and Item.Properties. Damage and durability come from the Tier.**


### Java

`public class ModTiers {`
    `public static final Tier RUBY = TierHelper.simple(`
            `3,              // level (3 = diamond tier)`
            `1561,           // uses / durability`
            `8.0F,           // speed (mining speed)`
            `3.0F,           // attack damage bonus`
            `12,             // enchantment value`
            `TagKey.create(Registries.BLOCK, ResourceLocation.parse("c:needs_iron_tool")) // incorrect blocks for drops`
    `);`
`}`

`public static final DeferredItem<SwordItem> RUBY_SWORD = ITEMS.sword("ruby_sword", ModTiers.RUBY);`

`// One-call full tool set:`
`public static final ItemBuilder.ToolSet RUBY_TOOLS =`
        `ITEMS.registerToolSet("ruby", ModTiers.RUBY);`
`// → ruby_sword, ruby_pickaxe, ruby_axe, ruby_shovel, ruby_hoe`
## 2.4 Armor
**1.21 requires Holder<ArmorMaterial>. Register the material first, then pass its holder.**


## Java

`public static final DeferredHolder<ArmorMaterial, ArmorMaterial> RUBY_ARMOR_MATERIAL =`
        `ARMOR_MATERIALS.register("ruby", () -> new ArmorMaterial(`
                `/* defensePoints */ List.of(`
                    `new ArmorMaterial.Layer(3, 6, 8, 3, 11),  // boots, leggings, chestplate, helmet, ...body? -- see 1.21 API`
                    `// (use the actual ArmorMaterial.Layer constructor in 1.21.1)`
                `),`
                `/* toughness */ 2.0F,`
                `/* knockbackResistance */ 0.1F,`
                `/* enchantmentValue */ 12,`
                `/* repairIngredient */ () -> Ingredient.of(ModItems.RUBY.get()),`
                `/* layers (visual) */ List.of(`
                    `new ArmorMaterial.Layer(ResourceLocation.fromNamespaceAndPath(MOD_ID, "ruby"))`
                `),`
                `/* tickDurability */ false`
        `));`

`public static final ItemBuilder.ArmorSet RUBY_ARMOR =`
        `ITEMS.registerArmorSet("ruby", RUBY_ARMOR_MATERIAL);`
`// → ruby_helmet, ruby_chestplate, ruby_leggings, ruby_boots`
## 2.5 Spawn Eggs, Buckets & Other Typed Items

### Java

`public static final DeferredItem<SpawnEggItem> RUBY_GOLEM_EGG = ITEMS.spawnEgg(`
        `"ruby_golem_spawn_egg",`
        `() -> ModEntities.RUBY_GOLEM,   // Supplier<EntityType<? extends Mob>>`
        `0xFF0000,                         // primary color`
        `0xFFFFFF                          // secondary color`
`);`

`public static final DeferredItem<FishingRodItem> RUBY_ROD = ITEMS.fishingRod("ruby_fishing_rod");`
`public static final DeferredItem<ArrowItem>      RUBY_ARROW = ITEMS.arrow("ruby_arrow");`
`public static final DeferredItem<PotionItem>     RUBY_POTION = ITEMS.potion("ruby_potion");`
`public static final DeferredItem<FireworkRocketItem> RUBY_FIREWORK = ITEMS.fireworkRocket("ruby_firework");`
`public static final DeferredItem<NameTagItem>    CUSTOM_NAME_TAG = ITEMS.nameTag("custom_name_tag");`
`public static final DeferredItem<CompassItem>    CUSTOM_COMPASS = ITEMS.compass("custom_compass");`
## 2.6 Custom Attribute Items (Weapons)
**For items with custom attack damage (not part of the tool system):**


### Java

`public static final DeferredItem<Item> RUBY_BLADE = ITEMS.weapon("ruby_blade", 6.0);`

`// Full control via builder:`
`public static final DeferredItem<Item> SPECIAL_WEAPON = ITEMS.withAttributes(`
        `"special_weapon",`
        `builder -> builder`
                `.add(Attributes.ATTACK_DAMAGE,`
                     `new AttributeModifier(Item.BASE_ATTACK_DAMAGE_ID, 8.0,`
                             `AttributeModifier.Operation.ADD_VALUE),`
                     `EquipmentSlotGroup.MAINHAND)`
                `.add(Attributes.ATTACK_SPEED,`
                     `new AttributeModifier(Item.BASE_ATTACK_SPEED_ID, -2.4,`
                             `AttributeModifier.Operation.ADD_VALUE),`
                     `EquipmentSlotGroup.MAINHAND),`
        `new Item.Properties().stacksTo(1)`
`);`
