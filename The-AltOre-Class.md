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
## UI Graphics
`NameColor` can be used to change the color of your ore's name on the world creation screen.
```
public override Color NameColor => new(0, 255, 0);
```
This example sets the name color to a bright green.

## SetStaticDefaults()
Like most ModTypes, AltOre makes use of SetStaticDefaults to allow you to set most values.

### OreType
`OreType` is an enum value that tells the library which ore tier your AltOre is an alternative to. There are seven possible values for this, being `OreType.Copper`, `OreType.Iron`, `OreType.Silver`, `OreType.Gold`, `OreType.Cobalt`, `OreType.Mythril`, and `OreType.Adamantite`.

### Selectable
`Selectable` is a boolean that determines whether or not your ore will appear as an option on the world creation screen. This value is `true` by default.

### Ore and Bar
`ore` and `bar` are integer values representing your ore's TileID and its bar's ItemID respectively. These are used during world generation to place your ore in the world and its bars into chests.