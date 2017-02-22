#Prerequisites

- Visual Studio
- TerraTech

#Cloning the repository
Download the source of the Nuterra repository to a local folder on your computer.

#First time setup
Currently, there is a circular dependency in the build process. Until this is resolved you will need to prepare the first build yourself. In order to do this, you need to download the installer and unpack it in the TerraTech root directory (the folder that contains the .exe).

Open a command window in this folder (shift+right-click -> "Open command window here").
Run the following command after replacing `%REPO%` with the path pointing to the root directory of the cloned Nuterra repository.

```batch
Nuterra.Installer.exe --dir "." --out "%REPO%\lib\Assembly-CSharp.dll" --mode AccessorOnly --accessfile "Nuterra_Data\installer.access.txt"
```

What this will do is run the installer and only apply the modifications necessary to be able to build Nuterra using Visual Studio. After the command has finished there should now be a new file in the `lib` folder of the repository named `Assembly-CSharp.dll`. Finally, you also need to copy over a dll from the TerraTech game to the same `lib` folder. The file is located at `TerraTechWin64_Data/Managed/Newtonsoft.Json.dll`.