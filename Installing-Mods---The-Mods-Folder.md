## Content Folder

Within the `Content` folder inside the game directory:    
![Content Folder](https://raw.githubusercontent.com/MagicGonads/sgg-mod-format/master/Images/ContentFolder.png)
- Green: Folders typically containing files mods can edit
- Blue: Files from the Mod Importer (not part of the base game)
- Yellow: Files created/managed exclusively by the Mod Importer (not part of the base game)

The Mods folder is not part of the base game and needs to be created by the user.
This folder is where the Mod Importer will look to find mods.

## Mods Folder

![Mods Folder](https://raw.githubusercontent.com/MagicGonads/sgg-mod-format/master/Images/ModsFolder.png)    
Each mod in the `Mods` folder is itself a folder, mods should name this folder similar to the full name of the mod.   
When a mod is distributed it should be zipped containing this folder, allowing users to place that `.zip` in the `Mods` folder and *extract* it.