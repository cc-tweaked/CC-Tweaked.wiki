CC: Tweaked has some relatively basic support for CraftTweaker. We currently expose the following API for customising turtle upgrades. This should allow you to add upgrades and remove and replace existing ones.

## `dan200.computercraft.turtle`

### `dan200.computercraft.turtle.removeUpgrade(id: String)`
Remove an upgrade with a specific name.

#### Example
```zenscript
dan200.computercraft.turtle.removeUpgrade("minecraft:diamond_pickaxe"); # Disable the mining upgrade
```

### `dan200.computercraft.turtle.removeUpgrade(stack: IItemStack)`
Remove an upgrade which is crafted with a specific item.

#### Example
```zenscript
dan200.computercraft.turtle.removeUpgrade(<item:minecraft:diamond_pickaxe>); # Disable the mining upgrade
```

### `dan200.computercraft.turtle.addTool(id: String, craftItem: IItemStack[, toolItem: IItemStack][, kind: string])`
Add a new turtle tool upgrade (such as a pickaxe or sword). One may choose to have the tool crafted with a different item than the tool itself, for instance crafting a diamond pick upgrade with an iron one.

"kind" allows you to specify which type of tool this is. This may be "axe", "hoe", "shovel", "sword" or the generic (and default) "tool". Kinds define special behaviour a tool might have, such as hoes tilling dirt when calling `turtle.dig()`.

#### Example
```zenscript
# Add an iron pick upgrade
dan200.computercraft.turtle.addTool("minecraft:iron_pickaxe", <item:minecraft:iron_pickaxe>);

# Add a diamond pick tool crafted with an iron one
dan200.computercraft.turtle.addTool("minecraft:another_pickaxe", <item:minecraft:iron_pickaxe>, <item:minecraft:diamond_pickaxe>);

# Add a diamond sword upgrade, crafted with a stick
dan200.computercraft.turtle.addTool("minecraft:some_sword", <minecraft:stick>, <minecraft:iron_sword>, "sword");
```