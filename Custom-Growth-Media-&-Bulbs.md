### Adding Custom Growth Media and Bulbs to Emerging Technology

### Steps
1. Ensure you have least version **1.1.8** of Emerging Technology
2. Navigate to **.minecraft/config/emergingtechnology** folder
3. Create 2 new files, **custom-bulbs.json** and **custom-media.json**
4. In **custom-bulbs.json**, copy the information from the custom bulbs [example file](https://github.com/MoonManModding/EmergingTechnology/blob/master/custom-bulbs.json) and edit to include your new bulb
5. Do the same for the [custom media](https://github.com/MoonManModding/EmergingTechnology/blob/master/custom-media.json) file
6. Play Minecraft.

### JSON Fields Explained
## Custom Media

`[`
    `{`
        `"name": "minecraft:glowstone",`
        `"growthModifier": "5",`
        `"waterUsage": "1",`
        `"boostModifier": "0",`
        `"plants": []`
    `}`
`]`