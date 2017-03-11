# Modifications Nuterra makes
Nuterra changes the original game code in two major ways: changes in visibility of the object mode and changes in methods 
(IL) code.

## Changes in visibility of the object model
Both the build-tool and the installer apply these changes. These changes consist of changes in visibility of types, methods, properties and fields. Besides this, the tools will also add new properties to wrap hidden fields such that they are read-only for mods.

## Changes in methods (IL) code
In order for Nuterra to support its mod-api, some of the original behavior of the game needs to be changed in order to support features Nuterra adds and allow for change of that behavior at will of mods. For this purpose the Nuterra installer modifies some of the original code of the game. Most often these changes are to redirect the original code to Nuterra code. These redirects come in different forms, some of which are to completely replace the original code, while others are to simply call a Nuterra function and then resume default operation. The `Hooker` class in the installer project is responsible for applying the necessary changes in the Terra Tech code base. 

# Hooks
Nuterra exposes most modifiable behavior in the `Hooks` class. This is a static class which contains events that mods can subscribe to in order to be notified when a specific piece of behavior happens in Terra Tech. An example of this is the `Hooks.Modules.Drill.CanFire` event. This event allows you to surpress the fireing of drill blocks or force it.

# Bootstrapper
Instead of merging the entirety of Nuterra into Terra Tech, only the hooks system and a bootstrapper are put into the Terra Tech assembly. This bootstrapper will load the Nuterra assembly when the game starts. This is done to minimize the amount of code to be merged into the original Terra Tech assembly, which shortens the build-time. As a side-goal we want to support reloading of the Nuterra assembly in the future as well.