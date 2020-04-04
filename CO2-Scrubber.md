### Name
CO2 Scrubber

### Id
emergingtechnology:scrubber

### Resource Requirements
Water, Energy

### Description
The CO2 Scrubber removes CO2 from the air and stores it in its fluid tanks for use by other machines.

### Quirks
- The Scrubber CO2 amount produced can be increased by inserting a Biochar item in its left slot, which is used up in the process.
- CO2 Diffusers and Algae Bioreactors placed adjacent to this block will automatically receive CO2 from the Scrubber. Pipes from other mods however will need to pull the CO2 from the tanks.

### CraftTweaker Recipe
recipes.addShaped("emergingtechnology:scrubber", <emergingtechnology:scrubber>, [[<minecraft:iron_bars>, <emergingtechnology:turbine>, <minecraft:iron_bars>], [<ore:rodPlastic>, <minecraft:iron_block>, <ore:rodPlastic>], [<ore:blockWool>, <emergingtechnology:machinecase>, <ore:blockWool>]]);

### Related Machines
- CO2 Diffuser
- Algae Bioreactor