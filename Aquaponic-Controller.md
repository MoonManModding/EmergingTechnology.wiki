### Name
Aquaponic Controller

### Id
emergingtechnology:aquaponic

### Resource Requirements
Water, Energy

### Description
The Aquaponic Controller is the main control block of the Aquaponic Tank multiblock.

It must be placed in the outer-center position of the Aquaponic Tank multiblock facing outwards to function.

### Quirks
- Aquaponic Ports placed in the base layer of the Aquaponic Tank multiblock will use the Aquaponic Controllers energy, fluid and item inventories.

### CraftTweaker Recipe
recipes.addShaped("emergingtechnology:aquaponic", <emergingtechnology:aquaponic>, [[<minecraft:iron_ingot>, <emergingtechnology:aquaponicblock>, <minecraft:iron_ingot>], [<emergingtechnology:circuit>, <emergingtechnology:aquaponicport>, <emergingtechnology:circuit>], [<minecraft:iron_ingot>, <minecraft:iron_block>, <minecraft:iron_ingot>]]);

### Related Machines
- Water Filler
- Aquaponic Port