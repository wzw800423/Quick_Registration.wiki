6. Creative Mode Tabs

    CreativeTabBuilder TABS = REG.creativeTabBuilder();
    
    DeferredHolder<CreativeModeTab, CreativeModeTab> MAIN = TABS
            .name("main")                           // used in translation key: "itemGroup.mymod.main"
            .title(Component.translatable("itemGroup.mymod.main"))
            .icon(() -> new ItemStack(ModItems.RUBY.get()))
            .displayItems((params, output) -> {
                output.accept(ModItems.RUBY.get());
                output.accept(ModBlocks.RUBY_BLOCK.get());
                output.accept(ModFluids.RUBY_WATER.bucket().get());
                ModBlocks.entries().forEach(b -> output.accept(b.get()));
            })
            .register();

Then attach items/blocks to a tab via the builder's `.creativeTab(...)` method, or in the callback above.