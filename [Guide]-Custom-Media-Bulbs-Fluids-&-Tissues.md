## Adding Custom Growth Media and Bulbs to Emerging Technology
### Steps
1. Ensure you have least version **1.1.8** of Emerging Technology
2. Navigate to **.minecraft/config/emergingtechnology** folder
3. Create 3 new files, **custom-bulbs.json**, **custom-media.json** and **custom-fluids.json**
4. In **custom-bulbs.json**, copy the information from the custom bulbs [example file](https://github.com/MoonManModding/EmergingTechnology/blob/master/examples/custom-bulbs.json) and edit to include your new bulb
5. Do the same for the [custom media](https://github.com/MoonManModding/EmergingTechnology/blob/master/examples/custom-media.json) file and [custom fluid](https://github.com/MoonManModding/EmergingTechnology/blob/master/examples/custom-fluids.json) file
6. Play Minecraft.

## JSON Fields Explained
### Custom Media

* **name** - The registry name of the item or block you wish to use as a medium. This can be from Minecraft itself (minecraft:glowstone) or other mods (galacticraft:meteoric_iron_ore)
* **growthModifier**- Every 10 ticks or so, the grow bed will roll a random number between 0 and 100. If this number is below the growthModifier value, the plant is forced to perform an extra tick (not a guaranteed growth, just an _extra chance at growth_).
* **waterUsage** - How much water this medium consumes from the grow bed every ~10 ticks
* **boostModifier** - If you have specific plants set in the **plants** array, this modifier will be added to the growthModifier when rolling. E.g. You have added terracotta as a medium and put carrots in the **plants** array. If your **growthModifier** is 10 and your **boostModifier** is 6, the chance of a successful roll is roughly 16% when growing carrots on a bed with terracotta as its growth medium.
* **plants** - A comma-seperated list of plants which the above boostModifier applies to. Only plants in this list will receive the benefits of the boostModifier.

### Custom Bulbs
* **color** - The color of the bulb. Can be set to 0 (white), 1 (red), 2 (green), 3 (blue) and 4 (purple).
All other fields are the same as the custom growth media above, except the **waterUsage** is replaced with **energyUsage**.

### Custom Fluids
* **name** - The name of the fluid. For example "nitrogen", "hydrogen".
* **growthModifier** - Same as for media & bulbs
* **boostModifier** - Same as for media & bulbs
* **plants** - Same as for media & bulbs

### Custom Tissues
[Example](https://github.com/MoonManModding/EmergingTechnology/blob/master/examples/custom-tissues.json)
* **name** - The display name for the syringe and sample items
* **entityId** - The id of the entity from Minecraft/other mods
* **result** - The id of the item produced from this creature in the Tissue Scaffolder



