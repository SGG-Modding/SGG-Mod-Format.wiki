*This is not a tutorial on how to install mods, for that see [Installing Mods | The Mods Folder](https://github.com/MagicGonads/sgg-mod-format/wiki/Installing-Mods-%7C-The-Mods-Folder)*

<table>
	<tr>
		<td><a href = "#advantages">Advantages</a></td>
	</tr>   
	<tr>
		<td><a href = "#limitations">Limitations</a></td>
	</tr>   
</table>


This is a page discussing the methods and motivations behind the format and its advantages and limitations    
*to be expanded upon*

## Advantages

1. Base lua files do not need to be overwritten aside from the one import statement
1. ^ Multiple mods can edit the same base file without needing to be merged
1. Mods are encouraged to be built in a way that makes them more customisable using standard configs.
1. Feature Control means that compatibility issues can be partially resolved in a modular way.
1. Updates will not force reinstallation of mods (may only mean that the import statement needs to be added back)
1. Updates will not force mods to update as often
1. Mods do not need to include all the things that they did not edit from the base
1. Mods can edit eachother
1. The loader can map sjson and xml files so many of the advantages for lua scripts also apply to that too:
   * Same capabilities as mapping data tables
   * Don't need to include things not edited from the base
   * Mods can edit eachother
   * Re-installation is simple (but not as simple as for lua files)

## Limitations

There are limitations to this format:
1. It is not possible to delete specific hook calls from the base files or other mod files   
  (or overwrite/replace/modify specific hook calls)
1. Changes to other asset files cannot be incorporated into this format directly    
  (sjson and xml are among incorporable asset files)
1. It is not possible to add your own code to the middle of an existing function without overwriting it entirely   
  (use feature control and store the old reference to better manage this)
1. Raw (umnergable) assets like images/audio/font seemingly can't be imported/swapped from within the code so would need to be swapped by a loader

It remains a priority to eliminate/mitigate them as soon as possible, however they will probably require intervention by the devs or patching the game executables.