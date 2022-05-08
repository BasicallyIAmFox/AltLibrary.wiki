# The AltBiome Class
The AltBiome class is the primary file where you will define your alternate biome, and is the main way to implement AltLibrary's features in your biome. This page will go over all of the fields and variables in AltBiome.

## Creating your AltBiome
Before you can begin using the AltBiome parent class to define your biome, you need to [add AltLibrary as a dependency.](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content) Once you have done that, you can make your class inherit from AltBiome.
```
using Terraria.ID;
using AltLibrary.Common.AltBiomes;
using AltLibrary;

namespace AltExample.Content.AltBiomes
{
    internal class ExampleBiome : AltBiome
    {
        
    }
}
```

## SetStaticDefaults()
Like most ModTypes, AltBiome makes use of SetStaticDefaults to allow you to set most values.

### BiomeType
BiomeType is an enum value that tells the library which biome your AltBiome is an alternative to. There are four possible values for this, being `BiomeType.Evil`, `BiomeType.Hallow`, `BiomeType.Hell`, and `BiomeType.Jungle`. 

### BiomeGrass and BiomeMowedGrass
BiomeGrass is an int representing the TileID of your biome's primary grass block. This field is used by Evil, Hallow, and Jungle alts. The specified block will spread to nearby dirt, or mud in the case of Jungle alts. 

BiomeMowedGrass is an int representing the TileID of your biome's mowed grass, if it has one. This field primarily exists for Hallow alts, but will work for Evil and Jungle alts as well. This is the tile your BiomeGrass will turn into when a Lawnmower is used on it. 

### BiomeOre and BiomeOreBrick
BiomeOre is an int representing the TileID of your biome's associated ore, and BiomeOreBrick is the TileID of that ore's brick. 
For Jungle alts, these blocks slow down the spread of nearby evil biomes, and the ore will grow in the same way that chlorophyte does. 
For Evil alts, the ore will spawn naturally in the world and the brick will be the block that encapsulates the loot from WoF.