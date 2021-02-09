*This page describes the requirements a mod must meet to be considered to be of this format*   
*For information on the format see [On Importing Mods](https://github.com/MagicGonads/sgg-mod-format/wiki/On-Importing-Mods)*   
*For a list of mods that are in the format see [Importable Mods List](https://github.com/MagicGonads/sgg-mod-format/wiki/Importable-Mods-List)*

* Mods can be for any of SuperGiantGames' games
* Mods are a folder in `Content/Mods` with a name similar to the full name of the mod which is unique to that mod.     
* Core mods must contain [`modfile.txt`](https://github.com/MagicGonads/sgg-mod-format/wiki/Modfiles-%7C-modfile.txt)
* The changes mods implement must be able to be made using [The Mod Importer](https://github.com/MagicGonads/sgg-mod-format/wiki/The-Mod-Importer). 
* Mods may rely on changes to any plaintext equivalents of [`lua`](https://github.com/MagicGonads/sgg-mod-format/wiki/Import-Type:-LUA), [`sjson`](https://github.com/MagicGonads/sgg-mod-format/wiki/Import-Type:-SJSON) or [`xml`](https://github.com/MagicGonads/sgg-mod-format/wiki/Import-Type:-XML), `csv` or `json` files. Or provides novel `pkg` to be copied into the game.
* Module mods may be included by core mods instead of containing `modfile.txt`
* Mods may include other mods and may import files outside of the mod folder
* Mods may not include, import, or target files outside of the `Content` folder

Keep in mind the format changes with new tools, purposes, and updates to the importer.