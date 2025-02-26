# Cobblemon: Mega Showdown - Neoforge MDK

This guide provides instructions for modders who wish to add their own custom Mega Evolutions in Cobblemon: Mega Showdown using Neoforge. Follow the steps below to integrate new Mega Stones and assign them to specific Pokémon species.

---

## 1. Assigning a Mega Stone to a Pokémon
To register a custom Mega Stone and associate it with a specific Pokémon species, add the following code inside the `onServerStarting` event:

**File Path:** `/neoforge/src/main/com/example/examplemod/ExampleMod.java`

```java
@SubscribeEvent
public void onServerStarting(ServerStartingEvent event) {
    Utils.MEGA_STONE_IDS.put(ExampleItems.CUSTOM_STONE.asItem(), getSpecies("groudon"));
}
```

### Explanation:
- The `onServerStarting` event is used to register Mega Stones when the server starts.
- `ExampleItems.CUSTOM_STONE.asItem()` refers to the item acting as the Mega Stone.
- `getSpecies("groudon")` links the stone to a specific Pokémon species (replace `"groudon"` with the desired species name).

---

## 2. Creating a Custom Mega Stone
To add a new item that functions as a Mega Stone, modify the following file:

**File Path:** `/neoforge/src/main/com/example/examplemod/item/ExampleItems.java`

```java
public static final DeferredItem<Item> CUSTOM_STONE = ITEMS.register("custom_stone",
        () -> new Item(new Item.Properties()) {
            @Override
            public void appendHoverText(ItemStack stack, TooltipContext context, List<Component> tooltipComponents, TooltipFlag tooltipFlag) {
                tooltipComponents.add(Component.translatable("tooltip.example_mod.custom_stone.tooltip"));
                super.appendHoverText(stack, context, tooltipComponents, tooltipFlag);
            }
        });
```

### Explanation:
- `CUSTOM_STONE` is registered as a new item.
- The `appendHoverText` method adds a tooltip to display extra information when hovering over the item in-game.
- `Component.translatable("tooltip.example_mod.custom_stone.tooltip")` allows localization of tooltips.

---

## 3. Adding the Custom Mega Stone to a Creative Tab
To make your new Mega Stone accessible in the creative inventory, modify the following file:

**File Path:** `/neoforge/src/main/com/example/examplemod/creativeTab/ModCreativeModeTabs.java`

```java
public static final Supplier<CreativeModeTab> EXAMPLE_TAB = CREATIVE_MODE_TAB.register("example_tab",
        () -> CreativeModeTab.builder()
                .icon(() -> new ItemStack(ExampleItems.CUSTOM_STONE.get())) //Tab icon item
                .title(Component.translatable("creativeTab.example_mod.example_tab"))
                .displayItems((itemDisplayParameters, output) -> {
                    output.accept(ExampleItems.CUSTOM_STONE);
                })
                .build());
```

### Explanation:
- `output.accept(ExampleItems.CUSTOM_STONE);` adds the custom Mega Stone to the creative tab.
- `CreativeModeTab.builder().icon(() -> new ItemStack(ExampleItems.CUSTOM_STONE.get()))` sets the tab icon to the custom Mega Stone (can be changed if needed).
- `Component.translatable("creativeTab.example_mod.example_tab")` allows localization for the tab name.

---

This covers the basics of adding custom Mega Stones in Neoforge. The next section will cover the data pack side of the integration.

