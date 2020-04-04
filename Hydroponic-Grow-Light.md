### Name
Hydroponic Grow Light

### Id
emergingtechnology:light

### Resource Requirements
Energy

### Description
The Hydroponic Grow Light can be placed above a grow bed (leaving a 1-block space for the plant to grow) to provide a boost to plant growth.

The growth rate of the plant grown on below this block is determined by the bulb in the light's inventory.

### Quirks
- Placing a bulb (e.g. green bulb) into the grow light can provide a growth boost.
- The north side of this block has an energy output port which will push energy to neighbouring grow lights.
- Right-clicking this block with a bulb in your hand will insert the bulb into the inventory.
- The range of the light's effect can be changed in the configuration.
- You can [add custom bulbs using JSON files.](https://github.com/MoonManModding/EmergingTechnology/wiki/%5BGuide%5D-Custom-Media-Bulbs-Fluids-&-Tissues)

### CraftTweaker Recipe
recipes.addShaped("emergingtechnology:light", <emergingtechnology:light>, [[null, null, null], [<ore:blockGlass>, <ore:blockGlass>, <ore:blockGlass>], [<ore:blockPlastic>, <minecraft:iron_ingot>, <ore:blockPlastic>]]);

### Related Machines
- Hydroponic Grow Bed