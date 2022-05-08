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