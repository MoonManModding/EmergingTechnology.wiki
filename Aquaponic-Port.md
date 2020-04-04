### Name
Aquaponic Port

### Id
emergingtechnology:aquaponicport

### Resource Requirements
Water, Energy

### Description
The Aquaponic Port acts as an optional automation port for the Aquaponic Tank multiblock. When placed in the base layer of the Aquaponic Tank, it can accept water and energy, as well as push Nutrient Fluid to adjacent blocks. Items can be automatically inserted into the port which will be placed in the main inventory of the Aquaponic Tank.

### Quirks
- This machine can be placed at any position in the 5x5 base layer of the Aquaponic Tank multiblock.
- This machine will push Nutrient Fluid to adjacent pipes and tanks.
- Items can be pulled and pushed into and out of this block.

### CraftTweaker Recipe
recipes.addShaped("emergingtechnology:aquaponicport", <emergingtechnology:aquaponicport>, [[<ore:stickPlastic>, <emergingtechnology:aquaponicblock>, <ore:stickPlastic>], [<minecraft:bucket>, <minecraft:iron_ingot>, <minecraft:bucket>], [<minecraft:iron_ingot>, <emergingtechnology:machinecase>, <minecraft:iron_ingot>]]);

### Related Machines
- Aquaponic Controller