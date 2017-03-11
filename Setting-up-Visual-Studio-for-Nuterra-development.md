# Prerequisites
- TerraTech
- Visual Studio
- UnityEditor [5.4.0f3](https://unity3d.com/get-unity/download/archive)

# Cloning the repository
Download the source of the Nuterra repository to a local folder on your computer.

# Nuterra.Build
With each new stable release of TerraTech this step needs to be executed. What needs to happen is that the TerraTech dll needs to be modified such that some of the accessors are changed from private to internal. The easiest way to do this, is to setup the `Nuterra.Build` project with the following debug commandline arguments, replacing `%TT%` with your local TerraTech install directory:
```batch
--dir "%TT%" --data "Nuterra_Data" --out "..\..\..\..\lib\Assembly-CSharp-original.dll"
```

Now simply run the `Nuterra.Build` project from within Visual Studio and it should quit cleanly, overriding or creating the `Assembly-CSharp.dll` in the `/lib` folder.
After this, you can succesfully compile the `Nuterra` and `Nuterra.Installer` projects.

# Nuterra.Installer
You can also run the installer from within Visual Studio, doing this allows you to hotkey modding your code into TerraTech. Set the debug commandline args for the `Nuterra.Installer` project to the following, replacing `%TT%` with the path to your local TerraTech install directory:
```batch
--dir "%TT%" --data "Nuterra_Data" --nuterra "Nuterra.dll" --out "..\..\..\..\lib\Assembly-CSharp.dll"
```

What this step will not do however, is to copy over the files in the `Nuterra_Data` folder. These needs to be updated manually when modifying them, for example after generating a new assetbundle or changing the default config.

# Building assetbundles
The main way that resources are added to Nuterra is by using the UnityEditor to build assetbundles that are loaded when the mod loads. The files that are included in asset bundles are located in `/data/Assets`. Asset bundles are build to `/data/GeneratedAssetBundles` and the default asset bundle is included in the installer code project. To build the asset bundle use the menuitem `Nuterra -> Build assetbundle`. All asset folders are set to be build into an assetbundle named `mod-nuterra`, when adding new folders to the root assets folder, make sure these are build into that assetbundle as well.

![Showing UnityEditor with the menu item highlighted](http://image.prntscr.com/image/c52ed44e5b544e1ba7964f8186895c36.png)