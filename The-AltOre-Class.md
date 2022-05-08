# The AltOre Class
The AltOre class is the primary file where you will define your alternate ore.

## Creating your AltOre
Before you can begin using the AltOre parent class to define your biome, you need to [add AltLibrary as a dependency.](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content) Once you have done that, you can make your class inherit from AltOre.
```
using Terraria.ID;
using AltLibrary.Common.AltOres;
using AltLibrary;

namespace AltExample.Content.AltOres
{
    public class ExampleOre : AltOre
    {
        
    }
}
```