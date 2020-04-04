### Name
Harvester

### Id
emergingtechnology:harvester

### Resource Requirements
Energy

### Description
The Harvester can automatically harvest adjacent (North, South, East, West) plants grown on Grow Beds. It can also replant them when supplied with seeds in its top left slot.

Harvested items are placed in the slots on the right.

### Quirks
- The Harvester will try to place any harvested seeds in its seed slot, before trying to place them in the output slots.
- Harvesters will push energy to adjacent Harvesters.

### CraftTweaker Recipe
recipes.addShaped("emergingtechnology:harvester", <emergingtechnology:harvester>, [[<ore:stickPlastic>, <minecraft:heavy_weighted_pressure_plate>, <ore:stickPlastic>], [<ore:blockPlastic>, <minecraft:diamond>, <ore:blockPlastic>], [<minecraft:obsidian>, <emergingtechnology:machinecase>, <minecraft:obsidian>]]);

### Related Machines
- Hydroponic Grow Bed