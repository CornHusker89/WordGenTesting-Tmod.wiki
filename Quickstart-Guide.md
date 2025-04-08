# Overview

Generation Testing (known by the identifier `WorldGenTesting`) is best utilized with [Weak References](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content). Your mod should utilize these to add commands or tests to this mod, and to access methods from this mod. The largest benefit from `Weak References` is that Generation Testing does _not_ have to be loaded for your mod to run. This guide will run through the basics of implementing a weak reference to Generation Testing in your mod.


## Setup

You must add the line `weakReferences = WorldGenTesting` to your `build.txt` to tell tModLoader that your mod can use Generation Testing, but ensures Generation Testing is not _required_ to load your mod.

In your mod's `.csproj`, add the lines:
```
  <ItemGroup>
    <Reference Include="WorldGenTesting">
      <HintPath>(insert filepath to .dll here)</HintPath>
    </Reference>
  </ItemGroup>
```
In my example, the filepath to WorldGenTesting's `.dll` was `..\..\ModReader\WorldGenTesting\WorldGenTesting.dll`, and it might be different for your project. Setting this path in the `.csproj` allows your IDE to read WorldGenTesting's `.dll`, allowing autocomplete and other useful features.

## Implementation

Create a class which inherits from `ModSystem` with the following code:
```
public class TestingHelper : ModSystem {

    [JITWhenModsEnabled("WorldGenTesting")] // this will prevent tModLoader from trying to load Generation Testing's code when the mod is not loaded.
    public void LoadWorldGenTesting()
    {
        // get an instance of the mod, which is used to add commands and tests
        Mod testingMod = ModContent.GetInstance<WorldGenTesting.WorldGenTesting>();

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

## Usage

While in the main menu press tilde (typically just under the `escape` key) to toggle the console, and enter `help` for a list of commands. To run the test above, type the command `test ExampleTest` into the console and press enter. The testing code will be run, and you will get an output looking like this - 