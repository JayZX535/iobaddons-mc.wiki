## Advanced Spawn Config
Advanced spawn customization was designed as a workaround to allow dragons to spawn in modded biomes.  It makes use of a json system to add spawn entries to different biomes.  As such, entries must abide by json syntax.
* To add spawns to a biome, you will need to create an entry for that biome.  Biomes are identified via their registry names (i.e. `"minecraft:plains"`, `"byg:coniferous_forest"`, etc.).  A biome entry looks as follows:
```
{
    "biome": "modid:biomename",
    "spawns": []
}
```
* The `"spawns"` entry accepts an array of spawn entries.  Each spawn entry contains four variables: the dragon's entity type (once again taken as a registry name, i.e. `"isleofberk:night_fury"`), the entry's spawn weight, the minimum pack size for the entry, and the maximum pack size for the entry.  All three numbers must be integers.  A spawn entry looks as follows:
```
{
   "dragonType": "isleofberk:dragon_name",
   "spawnWeight": #,
   "minPackSize": #,
   "maxPackSize": #
}
```
* As many different spawn entries can be added to a biome's spawn list as desired, and likewise, as many biome entries can be added to the main list (though repeating biomes is not advised, as it could cause issues).  Both the main biome list and the spawn entry lists contained within are json arrays.  This example illustrates what a completed spawn file might look like:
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
* The above file would add entries to the plains as well as to the grove.  It would add an entry for stingers with a weight of 4 and a pack size of 2-4 and an entry for nadders with a weight of 8 and a pack size of 2-4 to the plains, along with an entry for light furies with a weight of 2 and a pack size of 1-2 to the grove.
* **NOTICE:** The advanced spawn system does  _not_ take effect by default, and must be enabled via the main config (go to `iobaddons-common.toml` and set the `use_ioba_spawns` setting to true).  This is to prevent accidental dragon overspawning, as the default spawn entries the mod generates are a 1:1 match with IoB's defaults.  Using both spawn systems at the same time won't necessarily _break_ anything, it just makes it more confusing.  You probably don't need to turn on the advanced system unless you're dealing with modded biomes, as the normal IoB config should be adequate in other cases.  If using the advanced spawn system, I recommend that you remove all spawn entries from the IoB config.

## Deactivating Default Isle of Berk Spawns
When using IoBAddons' advanced spawning system, it is recommended that you remove all default spawn entries from Isle of Berk (otherwise both sets of spawns will remain active, which could lead to overspawning).  To do so, please ensure your `isleofberk-spawns.toml` is set to the following:
```
# Dragon Spawn Config
[Stinger]
    # Dragon spawn Biomes and Values can be adjusted using this Config.
    # value 1: The spawn Weight, used for the given Biomes.
    # value 2: The Minimum Count to spawn.
    # value 3: The Maximum Count to spawn.
    # value 4: The Biomes to spawn in.
    # If there is a different desired value of weight/counts simply add a new list entry.
    #
    stinger_data = []

["Terrible Terror"]
    # Usage described at the top.
    terrible_terror_data = []

["Deadly Nadder"]
    # Usage described at the top.
    deadly_nadder_data = []

[Gronckle]
    # Usage described at the top.
    gronckle_data = []

["Hideous Zippleback"]
    # Usage described at the top.
    zippleback_data = []

["Light Fury"]
    # Usage described at the top.
    light_fury_data = []

["Night Fury"]
    # Usage described at the top.
    night_fury_data = []

["Monstrous Nightmare"]
    # Usage described at the top.
    nightmare_data = []

[Skrill]
    # Usage described at the top.
    skrill_data = []

["Triple Stryke"]
    # Usage described at the top.
    triple_stryke_data = []
```