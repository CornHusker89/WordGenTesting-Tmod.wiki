# Overview

Generation Testing (known by the identifier `WorldGenTesting`) is best utilized with [Weak References](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content). Your mod should utilize these to add commands or tests to this mod, and to access methods from this mod. The largest benefit from `Weak References` is that Generation Testing does _not_ have to be loaded for your mod to run. This guide will run through the basics of implementing a weak reference to Generation Testing in your mod.


# Setup

You must add the line `weakReferences = WorldGenTesting` to your `build.txt` to tell tModLoader that your mod can use Generation Testing, but ensures Generation Testing is not _required_ to load your mod.

In your mod's `.csproj`, add the lines:
```
  <ItemGroup>
    <Reference Include="WorldGenTesting">
      <HintPath>(insert filepath to .dll here)</HintPath>
    </Reference>
  </ItemGroup>
```
To get Generation Testing's `.dll`, you must go to ingame, then Main Menu > Manage Mods > Generation Testing > Press it's `?` > Extract. This will create a `.dll` for Generation Testing and show it's filepath. The filepath you need to put into the `.csproj` is a shortened version, and `..\..\ModReader\WorldGenTesting\WorldGenTesting.dll`, should work once you've extracted the Generation Testing.

In some IDEs, you must also link the assembly (`.dll`) to enable autocomplete and other features. However, this is IDE-specific so I won't provide instructions for that here. A google search is typically enough to find a method for your IDE.

# Implementation

Create a class which inherits from `ModSystem` with the following code:
```
public class TestingHelper : ModSystem {

    [JITWhenModsEnabled("WorldGenTesting")] // this will prevent tModLoader from trying to load Generation Testing's code when the mod is not loaded.
    public void LoadWorldGenTesting()
    {
        // get an instance of the mod, which is used to add commands and tests
        var testingMod = ModContent.GetInstance<WorldGenTesting.WorldGenTesting>();

        testingMod.AddTest(new Test(
            ModContent.GetInstance<ExampleMod>(), // get an instance of YOUR mod
            () => {
                // execute any code here

                // return null for a successful test, and a string for a failure. the string should contain a helpful message explaining what went wrong.
                return null;
            },
            "ExampleTest" // name the test anything you like
        ));
    }

    public override void OnModLoad()
    {
        if (ModLoader.HasMod("WorldGenTesting"))
            LoadWorldGenTesting();
    }
}
```
This code will add the test `ExampleTest` to the console when your mod is loaded.

# Usage

In the main menu press `tilde` (typically just under the `escape` key) to toggle the console and enter `help` for a list of commands. To run the test above, type the command `test ExampleTest` into the console and press enter. The testing code will be run, and you will get an output looking like this. ![](https://github.com/user-attachments/assets/f58df593-29dc-4513-9097-120b22168af0) You can also enter `test ExampleTest <number of counts>` (example: `test ExampleTest 3`) to execute a test any number of times.


# Further Steps

Generation Testing includes a few helpful methods for easily testing world generation inside `TestingHelper.cs`, like `TakeScreenshot` and `MakeWorld`. Creating worlds then taking screenshots of generation in small regions (such as around a house) is an effective way of mass-scale testing. _Protip - include world seeds in filenames so you can recreate anything you see!_

Note - `TakeScreenshot` saves into `Terraria/tModLoader/SavedGenerationScreenshots/<filename>.png` and does not take into account a few tile properties, such as slopes, some styles, paint, and liquids.

A practical example of using this can be found in my other mod, https://github.com/CornHusker89/SpawnHouses-Tmod (in `ModHelper.cs` and `Testing/SpawnHousesTesting.cs`)

# Troubleshooting

If you get a message like this - ![](https://github.com/user-attachments/assets/5e4f9565-c4d8-4fb6-8403-fe9e56b21af7) This means you need to include `weakReferences = WorldGenTesting` in you mod's `build.txt`.
