# Prerequisites
- TerraTech
- Visual Studio
- UnityEditor [5.4.0f3](https://unity3d.com/get-unity/download/archive)

# Cloning the repository
Download the source of the Nuterra repository to a local folder on your computer.

# Build process
The build process is automated to install Nuterra and mod projects into TerraTech. To do this correctly, you need to make a file in the `/build` folder specifying your install location.

**Example** `build/Nuterra.User.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<TerraTech>
  <Executable>C:\Program Files (x86)\Steam\steamapps\common\TerraTech Beta\TerraTechWin64.exe</Executable>
</TerraTech>
```
:warning: **Do not commit/upload this file!** The repository has been configured to ignore commiting this file since each dev may have their own configuration.

# Building assetbundles
The main way that resources are added to Nuterra is by using the UnityEditor to build assetbundles that are loaded when the mod loads. The files that are included in asset bundles are located in `/data/Assets`. Asset bundles are build to `/data/GeneratedAssetBundles` and the default asset bundle is included in the installer code project. To build the asset bundle use the menuitem `Nuterra -> Build assetbundle`. All asset folders are set to be build into an assetbundle named `mod-nuterra`, when adding new folders to the root assets folder, make sure these are build into that assetbundle as well.

![Showing UnityEditor with the menu item highlighted](http://image.prntscr.com/image/c52ed44e5b544e1ba7964f8186895c36.png)