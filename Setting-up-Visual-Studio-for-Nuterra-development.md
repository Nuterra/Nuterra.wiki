#Prerequisites

- Visual Studio
- TerraTech

#Cloning the repository
Download the source of the Nuterra repository to a local folder on your computer.

#Nuterra.Build
With each new stable release of TerraTech this step needs to be executed. What needs to happen is that the TerraTech dll needs to be modified such that some of the accessors are changed from private to internal. The easiest way to do this, is to setup the `Nuterra.Build` project with the following debug commandline arguments, replacing `%TT%` with your local TerraTech install directory:
```batch
--dir "%TT%" --data "Nuterra_Data" --out "..\..\..\..\lib\Assembly-CSharp.dll"
```

Now simply run the `Nuterra.Build` project from within Visual Studio and it should quit cleanly, overriding or creating the `Assembly-CSharp.dll` in the `/lib` folder.
After this, you can succesfully compile the `Nuterra` and `Nuterra.Installer` projects.

#Nuterra.Installer
You can also run the installer from within Visual Studio, doing this allows you to hotkey modding your code into TerraTech. Set the debug commandline args for the `Nuterra.Installer` project to the following, replacing `%TT%` with the path to your local TerraTech install directory:
```batch
--dir "%TT%" --data "Nuterra_Data" --nuterra "Nuterra.dll"
```

What this step will not do however, is to copy over the files in the `Nuterra_Data` folder. These needs to be updated manually when modifying them, for example after generating a new assetbundle or changing the default config.