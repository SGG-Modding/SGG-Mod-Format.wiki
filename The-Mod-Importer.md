<table>
	<tr>
		<td><a href = "#installation">Installation</a></td>
	</tr>   
	<tr>
		<td><a href = "#features">Features</a></td>
	</tr>   
</table>

The Mod Importer is a python script designed to implement changes from formatted mod files into the game.   
The goal is to be able to dynamically react to game updates and other mod updates, and making it easier to use multiple mods at the same time.

## Installation

To find your game directory on **Steam**:
1. go to your steam library
1. right click the game
1. click "Properties..."
1. in the "Local Files" tab:
1. "Browse Local Files..."

The Mod Importer requires [Python](https://www.python.org/downloads/) 3.4 or higher.
Install it with recommended/full settings.

0. Install python and install the [SJSON module](https://github.com/MagicGonads/sgg-mod-format/wiki/The-Mod-Importer/#sjson-module) if you need it
1. Save [`modimporter.py`](https://raw.githubusercontent.com/MagicGonads/sgg-mod-format/master/modimporter.py) into the `Content` folder in your game directory

To use it to install mods, see [Installing Mods | The Mods Folder](https://github.com/MagicGonads/sgg-mod-format/wiki/Installing-Mods-%7C-The-Mods-Folder)

### SJSON Module
In order to work with mods that edit `.sjson` files, it will also require the [SJSON module](https://pypi.org/project/SJSON/#description).  
If you never need these mods, you do not need to have the module.   

Method 1: pip  
1. open `cmd` or some other command shell
2. enter the command `pip install sjson`   
   (pip comes with the standard install of python)
   
Method 2: local
1. Download [the module from nexus](https://www.nexusmods.com/hades/mods/26?tab=files&file_id=151)
2. *Extract* `sjson.py` from the downloaded file and place it in the `Content` folder in your game directory

## Features

The Mod Importer loads a custom file type called a [Modfile](https://github.com/MagicGonads/sgg-mod-format/wiki/Modfiles-%7C-modfile.txt)

At the moment, the importer is capable of adding import statements to lua files, and merging data from sjson and xml.

For any such payload for each file it edits, the importer is able to sort mods based on priority, and in the future it will also be able to sort mods based on heirarchy and dependency.

The importer will mark any files it edits, and refreshes them with backed up files until an update replaces them, at which point it 'reacts' by incorporating the update's changes.   
This reaction is not automatic though, it requires the user to re-run the program whenever this needs to happen.   
The loader is able to be ran multiple times without causing issues so it encourages users to run it every now and then to resolve issues.

A small caveat with the current importer is that if the importer edited a base file, and all mods that target that file are removed, it will not undo the payload to that base file because it is not directed to it by anything.
In the future the importer will scan the backups and replace any files that have backups with the backup if they are marked as modified, regardless of if any mods target the file.