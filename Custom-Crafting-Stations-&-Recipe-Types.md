8. Custom Crafting Stations & Recipe Types

This is the most powerful subsystem in Quick Registration. It lets you build **workbench-like blocks with dedicated recipe types**.

The flow is always:

    RecipeTypeBuilder    → defines the recipe semantics (grid size, matching mode)
         ↓
    CraftingStationBuilder → binds a Block + BlockEntity + MenuType + BlockItem to that RecipeType
         ↓
    DataGenHelper.customRecipes(...) → writes JSON for that RecipeType

### 8.1 Supported recipe-matching modes (`CraftingMode`)

| Mode | Meaning |
| --- | --- |
| `SHAPED_ONLY` | Only fixed-character-pattern recipes (vanilla workbench) |
| `SHAPELESS_ONLY` | Only ingredient-count recipes |
| `BOTH` | Shaped **and** shapeless recipes share the same RecipeType (serializer dispatches by `recipe_format` JSON field) |
| `SLOT_BASED` | Per-slot exact matches: `slot 0 must be receiver, slot 1 must be barrel…`. Used for gun-assembly and ordered crafting. |

### 8.2 Two-stage example: Machining + Gun Assembly

**Step 1 — define the RecipeTypes**

    public final class ModRecipes {
        // Stage 1: Machining table (3 columns × 2 rows) — accepts both shaped & shapeless
        public static final QuickCraftingRecipeEntry MACHINING = REG.recipeTypeBuilder()
                .id("machining_table")
                .grid(3, 2)
                .mode(CraftingMode.BOTH)
                .register();
    
        // Stage 2: Gun assembly table (5 slots × 1 row) — slot-based ordered match
        public static final QuickCraftingRecipeEntry GUN_ASSEMBLY = REG.recipeTypeBuilder()
                .id("gun_assembly_table")
                .grid(5, 1)
                .mode(CraftingMode.SLOT_BASED)
                .register();
    }

**Step 2 — bind one block per RecipeType**

    public final class ModStations {
        public static final CraftingStationEntry MACHINING_TABLE = REG.craftingStationBuilder()
                .name("machining_table")
                .recipe(ModRecipes.MACHINING)
                .strength(3.0F, 8.0F)       // hardness, explosion resistance
                .sound(SoundType.METAL)
                .requiresCorrectToolForDrops()
                .keepInventoryOnBreak(true)  // preserve items in grid when broken
                .creativeTab(() -> ModTabs.MAIN.get())
                .register();
    
        public static final CraftingStationEntry GUN_ASSEMBLY_TABLE = REG.craftingStationBuilder()
                .name("gun_assembly_table")
                .recipe(ModRecipes.GUN_ASSEMBLY)
                .strength(2.5F, 6.0F)
                .sound(SoundType.ANVIL)
                .requiresCorrectToolForDrops()
                .keepInventoryOnBreak(true)
                .creativeTab(() -> ModTabs.MAIN.get())
                .register();
    }

Behind the scenes each `.register()` call:

1. Creates a `QuickCraftingBlock` (extends `BaseEntityBlock`, implements `MenuProvider`).
2. Registers a matching `BlockItem` into the item registry.
3. Builds a `BlockEntityType<QuickCraftingBlockEntity>` — stores `rows × cols` grid slots + 1 result slot, persists everything via NBT, and drops all grid stacks when broken (when `keepInventoryOnBreak = true`).
4. Registers a `MenuType<QuickCraftingMenu>` whose `slotsChanged()` callback calls `RecipeManager.getRecipeFor(recipeType, grid, level)` to compute the output stack and syncs it to the client. Shift-clicking the result slot consumes one item from each matched grid slot (including decrementing tag-matched items by one).

**Step 3 — Datagen recipes**

    .customRecipes(ModRecipes.MACHINING, r -> {
        // Shaped: 3×2 steel sheet → receiver blank
        r.shaped("ak_receiver", ModItems.AK_RECEIVER.get())
                .pattern("SSS")
                .pattern("S S")
                .pattern("SSS")
                .define('S', ModItems.STEEL_PLATE.get())
                .save();
    
        // Shapeless: 2 plates + 1 spring = magazine
        r.shapeless("ak_magazine", ModItems.AK_MAGAZINE.get())
                .requires(ModItems.STEEL_PLATE.get(), 2)
                .requires(ModItems.SPRING.get(), 1)
                .save();
    })
    
    .customRecipes(ModRecipes.GUN_ASSEMBLY, r -> {
        // Slot-based: each slot index must match an exact item OR a tag
        r.slot("assemble_ak47", ModItems.AK47.get())
                .slot(0, ModItems.AK_RECEIVER.get())                    // exact item
                .slot(1, Tags.Items.AK_BARRELS)                          // tag match
                .slot(2, ModItems.AK_PISTOL_GRIP.get())
                .slot(3, Tags.Items.AK_MAGAZINES)
                .slot(4, Tags.ForgeItems.SCOPES)
                .save();
    
        // Shared-tag example: STANAG magazines and AR grips fit all AR-platform builds
        r.slot("assemble_m4a1", ModItems.M4A1.get())
                .slot(0, ModItems.M4_RECEIVER.get())
                .slot(1, Tags.Items.M4_BARRELS)
                .slot(2, Tags.Items.AR_PISTOL_GRIPS)
                .slot(3, Tags.Items.STANAG_MAGAZINES)
                .slot(4, Tags.ForgeItems.SCOPES)
                .save();
    });

Generated JSON for a slot-based recipe:

    {
      "type": "mymod:gun_assembly_table",
      "recipe_format": "slot_based",
      "group": "",
      "slots": [
        { "slot": 0, "item": "mymod:ak_receiver" },
        { "slot": 1, "tag":  "c:ak_barrels" },
        { "slot": 2, "item": "mymod:ak_pistol_grip" },
        { "slot": 3, "tag":  "c:ak_magazines" },
        { "slot": 4, "tag":  "c:scopes" }
      ],
      "result": { "item": "mymod:ak47", "count": 1 }
    }

### 8.3 What you must provide on the client

Quick Registration intentionally does **not** ship screen classes — they are pure rendering (`@OnlyIn(Dist.CLIENT)`), and every pack has a unique visual style. Use the standard `AbstractContainerScreen<QuickCraftingMenu>` registration pattern:

    // In your ClientSetup / client bus listener
    MenuScreens.register(ModStations.MACHINING_TABLE.menuType().get(),
                         MachiningTableScreen::new);
    MenuScreens.register(ModStations.GUN_ASSEMBLY_TABLE.menuType().get(),
                         GunAssemblyScreen::new);

See the vanilla `CraftingScreen` for layout inspiration — the slot indices inside `QuickCraftingMenu` are (in order): result slot (0), grid slots (1..rows×cols), player main inventory, player hotbar.