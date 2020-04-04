### Name
Aquaponic Port

### Id
emergingtechnology:aquaponicport

### Resource Requirements
Water, Energy

### Description
The Aquaponic Port acts as an optional automation port for the Aquaponic Tank multiblock. When placed in the base layer of the Aquaponic Tank, it can accept water and energy, as well as push Nutrient Fluid to adjacent blocks. Items can be automatically inserted into the port which will be placed in the main inventory of the Aquaponic Tank.

### Quirks
- Placing a growth medium (e.g. dirt) into the grow bed can provide a growth boost.
- The north side of this block has a fluid output port which will push fluids to neighbouring grow beds.
- Right-clicking this block with a growth medium in your hand will insert the growth medium into the inventory
- Right-clicking this block with a bucket of water will fill it with water.

### CraftTweaker Recipe
recipes.addShaped("emergingtechnology:aquaponicport", <emergingtechnology:aquaponicport>, [[<ore:stickPlastic>, <emergingtechnology:aquaponicblock>, <ore:stickPlastic>], [<minecraft:bucket>, <minecraft:iron_ingot>, <minecraft:bucket>], [<minecraft:iron_ingot>, <emergingtechnology:machinecase>, <minecraft:iron_ingot>]]);

### Related Machines
- Aquaponic Controller