# Overview

This mod is best utilized with [Weak References](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content). Your mod should utilize these to add commands or tests to this mod, and to access methods from this mod. The largest benefit from these is that WorldGenTesting does _not_ have to be loaded for your mod to run. This guide will run through the basics of implementing a weak reference to WorldGenTesting in your mod.


## Setup

You must add the line `weakReferences = WorldGenTesting` to your `build.txt` to tell tModLoader that your mod can use WorldGenTesting, but ensures WorldGenTesting is not required to load your mod.

In your `.csproj`, add the lines:
```
  <ItemGroup>
    <Reference Include="MagicStorage">
      <HintPath>(insert filepath to .dll here)</HintPath>
    </Reference>
  </ItemGroup>
```
In my example, the filepath to the `.dll` was `..\..\ModReader\WorldGenTesting\WorldGenTesting.dll`, and it might be different for your project. This allows for your IDE to read WorldGenTesting's `.dll`, allowing autocomplete and other features.

## Implementation

Within a class which inherits from `ModSystem`, add these 2 functions:
```
[JITWhenModsEnabled("Remnants")]
public void LoadWorldGenTesting()
{
    // get an instance of the console, which is used to add commands and tests
    MenuConsoleSystem console = ModContent.GetInstance<WorldGenTesting.UI.MenuConsoleSystem>();

    Test test1 = 
}

public override void OnModLoad()
{
    if (ModLoader.HasMod("WorldGenTesting"))
        LoadWorldGenTesting();
}
```