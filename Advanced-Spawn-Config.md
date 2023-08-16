Advanced spawn customization was designed as a workaround to allow dragons to spawn in modded biomes.  It makes use of a json system to add spawn entries to different biomes.  As such, entries must abide by json syntax.
- To add spawns to a biome, you will need to create an entry for that biome.  Biomes are identified via their registry names (i.e. `"minecraft:plains"`, `"byg:coniferous_forest"`, etc.).  A biome entry looks as follows:
```
{
    "biome": "modid:biomename",
    "spawns": [
    ]
  }
```
- The `"spawns"` entry accepts an array of spawn entries.  Each spawn entry contains four variables: the dragon's entity type (once again taken as a registry name, i.e. `"isleofberk:night_fury"`), the entry's spawn weight, the minimum pack size for the entry, and the maximum pack size for the entry.  All three numbers must be integers.  A spawn entry looks as follows:
```
{
   "dragonType": "isleofberk:dragon_name",
   "spawnWeight": #,
   "minPackSize": #,
   "maxPackSize": #
}
```
- As many different spawn entries can be added to a biome's spawn list as desired, and likewise, as many biome entries can be added to the main list (though repeating biomes is not advised, as it could cause issues).  Both the main biome list and the spawn entry lists contained within are json arrays.
-This example illustrates what a completed spawn file might look like:
```[
  {
    "biome": "minecraft:plains",
    "spawns": [
      {
        "dragonType": "isleofberk:stinger",
        "spawnWeight": 4,
        "minPackSize": 2,
        "maxPackSize": 4
      },
      {
        "dragonType": "isleofberk:deadly_nadder",
        "spawnWeight": 8,
        "minPackSize": 2,
        "maxPackSize": 4
      }
    ]
  },
  {
    "biome": "minecraft:grove",
    "spawns": [
      {
        "dragonType": "isleofberk:light_fury",
        "spawnWeight": 2,
        "minPackSize": 1,
        "maxPackSize": 2
      }
    ]
  }
]
```
- The above file would add entries to the plains as well as to the grove.  It would add an entry for stingers with a weight of 4 and a pack size of 2-4 and an entry for nadders with a weight of 8 and a pack size of 2-4 to the plains, along with an entry for light furies with a weight of 2 and a pack size of 1-2 to the grove.
- :exclamation: NOTE: The advanced spawn system does  _not_ take effect by default, and must be enabled via the main config.  This is to prevent accidental dragon overspawning, as the default spawn entries the mod generates are a 1:1 match with IoB's defaults.  Using both spawn systems at the same time won't necessarily _break_ anything, it just makes it more confusing.  You probably don't need to turn on the advanced system unless you're dealing with modded biomes, as the normal IoB config should be adequate in other cases.  If using the advanced spawn system, I recommend that you remove all spawn entries from the IoB config.
 - More info on deactivating IoB spawns: https://discord.com/channels/614526777590546453/1138413508858499082/1139271581881860216
 - More info on how spawn weights work: https://discord.com/channels/614526777590546453/1138413508858499082/1139787148401315931