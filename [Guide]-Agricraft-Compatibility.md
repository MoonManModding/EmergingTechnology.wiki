### Adding the Hydroponic Grow Bed to Agricraft

1. Add the grow bed as a valid soil. Go to **config/agricraft/json/defaults/resource/soils** and add a new file, named something like hydroponic_soil.json. In the file copy and paste the contents from [here](https://github.com/MoonManModding/EmergingTechnology/blob/master/src/main/resources/compatibility/agricraft/hydroponic_soil.json)

2. Add the new hydroponic soil to the soils array in each crop you want to work with the grow bed. For example, in **config\agricraft\json\defaults\resource\plants** open up petinia_plant.json and around half-way through is a requirement section. The third entry is soils, to which you can add the new soil:

"soils": [
      "gravel_soil",
      "hydroponic_soil"
    ],
 

3. Done! Any issues [let me know](https://github.com/MoonManModding/EmergingTechnology/issues)