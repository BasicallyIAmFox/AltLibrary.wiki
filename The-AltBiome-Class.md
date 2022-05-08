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
    public class ExampleBiome : AltBiome
    {
        
    }
}
```
## UI Graphics
There are several overridable fields that can be overridden to handle the appearance of an AltBiome on the world creation and world selection screens.

### IconLarge and IconSmall
`IconSmall` is used by all biome types, and should be the path to your biome's basic bestiary icon.
`IconLarge` is primarily intended for Evil biomes, and is the path to the graphic that is shown on the world creation screen's preview in the top right (the one with the bunny).

### WorldIcon
For Jungle and Hell alts, override this field and set it equal to `""`.
```
public override string WorldIcon => "";
```
For Evil and Hallow alts, this should be a path to a folder containing your biome's overlays for the trees of various special seeds.
```
public override string WorldIcon => "YourMod/Assets/WorldIcon/YourBiome/";
```
This example would point to the files `Anniversary.png`, `DontStarve.png`, `Drunk.png`, `DrunkBase.png`, `ForTheWorthy.png`, `Normal.png`, and `NotTheBees.png` inside the `Assets/WorldIcon/YourBiome` folder.

### Loading Bars
Evil and Underworld alts will influence the appearance of the loading bars during world creation.
Evil biomes use the fields `OuterTexture` and `OuterColor`, while Underworld alts use `LowerTexture`.
`OuterTexture` and `LowerTexture` are both strings which should be set to a direct path to your biome's loading bar graphic.
`OuterColor` is a `Color` which will change the color of the inside of the primary loading bar, and in most cases should correspond to your Evil biome's Hardmode spell material. (Cursed Flame, Ichor)
```
public override string OuterTexture => "YourMod/Assets/Loading/YourBiome";
public override Color OuterColor => new(255, 0, 255);
```
This example will set the graphic of the primary loading bar to `YourBiome.png` in the `Assets/Loading/` folder of your mod, and the color of the inside of the loading bar to a vibrant magenta.

## SpreadingTiles and SpecialConversion
`SpreadingTiles` and `SpecialConversion` are fields used by Evil and Hallow alts to define what blocks will spread the biome, as well as any special blocks that the biome can convert.

`SpreadingTiles` is a List<int> which contains the TileIDs that will spread the biome, and in most cases should contain the same tiles that `BiomeStone`, `BiomeIce`, etc. have been set to inside `SetStaticDefaults()`
```
public override List<int> SpreadingTiles => new List<int> { ModContent.TileType<Tiles.YourStone>(), ModContent.TileType<Tiles.YourSand>() };
```
`SpecialConversion` is a Dictionary<int, int> which allows you to make your biome able to spread to blocks that other spreading biomes normally cannot. The first int is the tile that will be converted, and the second is the tile that it will be turned into.
```
public override Dictionary<int, int> SpecialConversion => new Dictionary<int, int> {
   [TileID.ClayBlock] = ModContent.TileType<Tiles.YourClay>(),
   [TileID.Cloud] = ModContent.TileType<Tiles.YourCloud>()
};
```

## SetStaticDefaults()
Like most ModTypes, AltBiome makes use of SetStaticDefaults to allow you to set most values.

### BiomeType
`BiomeType` is an enum value that tells the library which biome your AltBiome is an alternative to. There are four possible values for this, being `BiomeType.Evil`, `BiomeType.Hallow`, `BiomeType.Hell`, and `BiomeType.Jungle`. 

### Selectable
`Selectable` is a boolean that determines whether or not your biome will appear as an option on the world creation screen. This value is `true` by default.

### BiomeGrass and BiomeMowedGrass
`BiomeGrass` is an int representing the TileID of your biome's primary grass block. This field is used by Evil, Hallow, and Jungle alts. The specified block will spread to nearby dirt, or mud in the case of Jungle alts. 

`BiomeMowedGrass` is an int representing the TileID of your biome's mowed grass, if it has one. This field primarily exists for Hallow alts, but will work for Evil and Jungle alts as well. This is the tile your BiomeGrass will turn into when a Lawnmower is used on it. 

### BiomeOre and BiomeOreBrick
`BiomeOre` is an int representing the TileID of your biome's associated ore, and `BiomeOreBrick` is the TileID of that ore's brick. 
For Jungle alts, these blocks slow down the spread of nearby evil biomes, and the ore will grow in the same way that chlorophyte does. 
For Evil alts, the ore will spawn naturally in the world and the brick will be the block that encapsulates the loot from WoF (or alternates.)

### Conversion tile fields
`BiomeStone`, `BiomeIce`, `BiomeSand`, `BiomeSandstone`, `BiomeHardenedSand`, `BiomeThornBush`, and `BiomeJungleGrass` are all int fields for Hallow and Evil alts that represent the blocks that their corresponding vanilla tiles will be converted into. It is important to note that `BiomeJungleGrass` should not be used for Jungle alts, use `BiomeGrass` instead.

### MudToDirt
Intended for Evil alts, `MudToDirt` is a boolean representing whether your spreading biome will convert nearby mud into dirt as the Corruption and Crimson do. 

### Dungeon chest
`BiomeChestItem`, `BiomeChestTile`, and `BiomeChestTileStyle` are int fields representing the ItemID, TileID, and tile style of your special dungeon chest loot item, your dungeon chest itself, and the tile style of your chest tile (if your chest is part of a shared ModTile class with other chests).

### Boss loot
For Hallow alts, `MechDropItemType` should be set to your biome's equivalent to Hallowed Bars. The Mechanical Bosses will drop `MechDropItemType` in the same quantities as Hallowed Bars are dropped in worlds with Hallow.

For Evil alts, the fields `BiomeOreItem`, `SeedType`, and `ArrowType` represent items to be dropped by the Eye of Cthulhu in quantities comparable to EoC's Demonite/Crimtane ore, Corrupt/Crimson seed, and Unholy Arrow drops. If your biome does not have an equivalent to Unholy Arrows, you can leave the `ArrowType` field alone.

### AltarTile
`AltarTile` is an int field which represents either your Evil biome's equivalent to Demon Altars or your Underworld biome's equivalent to Hellforges. 

### BossBulb
If your Jungle alt uses a mechanic similar to Plantera's Bulb, where a boss spawns when a tile on top of mud/grass is broken, you can define `BossBulb` as the TileID of that tile to prevent the spread of the biome's ore (Chlorophyte in the case of the Jungle) from breaking the tile and spawning the boss.

### Blood Moon Critters 
`BloodBunny`, `BloodGoldfish`, and `BloodPenguin` should be set to your Evil biome's equivalent to Corrupt/Vicious critters which Bunnies, Goldfish, and Penguins transform into during a Blood Moon.

### MimicType and MimicKeyType 
`MimicType` is the NPCID of the monster that will spawn when you place a Key of Night or Key of Light into an empty chest, depending on whether your biome is an Evil or a Hallow. 
If you wish for your biome to use a different item in place of the usual key, you can define it using `MimicKeyType`.