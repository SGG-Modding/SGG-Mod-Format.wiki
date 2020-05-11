*This page describes the requirements a mod must meet to be considered to be of this format*   
*For information on the format see [On Importing Mods](https://github.com/MagicGonads/sgg-mod-format/wiki/On-Importing-Mods)*

* Mods under this format can be for any of SuperGiantGames' games
* Mods under this format are a folder in `Content/Mods` with a name similar to the full name of the mod.       
* Core mods must contain a [`modfile.txt`](https://github.com/MagicGonads/sgg-mod-format/wiki/Modfiles-%7C-modfile.txt) and 
* Module mods may be included in core mods instead of containing a `modfile.txt`
* Mods may include other mods and may import files outside of the mod folder
* Mods may not include, import, or target files outside of the `Content` folder
* Mods must be importable such that the changes it needs to implement are encapsulated by using [The Mod Importer](https://github.com/MagicGonads/sgg-mod-format/wiki/The-Mod-Importer). 
* Mods may rely on changes to any plaintext equivalents of [`.lua`](https://github.com/MagicGonads/sgg-mod-format/wiki/Import-Type:-LUA), [`.sjson`](https://github.com/MagicGonads/sgg-mod-format/wiki/Import-Type:-SJSON) or [`.xml`](https://github.com/MagicGonads/sgg-mod-format/wiki/Import-Type:-XML) files    
* Mods that rely on changes to any other files cannot be imported and are not part of this format.