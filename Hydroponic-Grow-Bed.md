### Name
Hydroponic Grow Bed

### Id
emergingtechnology:hydroponic

### Resource Requirements
Water or Nutrient Fluid or Lava, Energy (configurable)

### Description
The Hydroponic Grow Bed can grow plants on its top side when supplied with a fluid, typically water. Water can be inserted via any side of the block.

The growth rate of the plant grown on top of this block is determined by the fluid and growth medium.

### Quirks
- Placing a growth medium (e.g. dirt) into the grow bed can provide a growth boost.
- The north side of this block has a fluid output port which will push fluids to neighbouring grow beds.
- Right-clicking this block with a growth medium in your hand will insert the growth medium into the inventory
- Right-clicking this block with a bucket of water will fill it with water.
- You can [add custom growth media using JSON files.](https://github.com/MoonManModding/EmergingTechnology/wiki/%5BGuide%5D-Custom-Media-Bulbs-Fluids-&-Tissues)

### CraftTweaker Recipe
recipes.addShaped("emergingtechnology:hydroponic", <emergingtechnology:hydroponic>, [[<ore:blockPlastic>, <minecraft:iron_ingot>, <ore:blockPlastic>], [<minecraft:iron_ingot>, <ore:stickPlastic>, <minecraft:iron_ingot>], [<minecraft:iron_ingot>, <emergingtechnology:machinecase>, <minecraft:iron_ingot>]]);

### Related Machines
- Water Filler
- Hydroponic Grow Light
- Harvester
- Nutrient Injector
- CO2 Diffuser