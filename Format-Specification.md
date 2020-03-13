## Import Header
The mod should begin with a comment that specifies that it is a mod of this format       
> -- IMPORT @ DEFAULT    
 
_OR_   
> -- USE @ DEFAULT

`DEFAULT` can be replaced by the filename of a specific base file such as `"RoomManager.lua"`, `"Campaign.lua"` etc.   
`IMPORT` indicates that the mod is to be loaded after that file is loaded with the `Import` keyword    
`USE` indicates that the mod is to be loaded prior to the file with the `Using` keyword    

## Anchors

Will be relevant later for use with future modloader, ignore for now

## Hooks

Will be relevant later for use with future modloader, ignore for now

## Instructions

Not essential but this section can contain moderate size multiline comments explaining how to install, configure, and utilise the mod (perhaps linking to resources)

## Local Config

```lua
local config = {
	...
}
```
A table that contains all of the mod's config options easily editable by users.    
Create global accessor functions if you want other mods to be able to change these.

## Base Functions

This design pattern should be used if
* You are editing a function from the base files (or any global function) and
* Your change to the base function can happen strictly **before** or **after** its original call context

Then you can create a bunch of local copies of these base functions and then override the global function.    
For example:
```lua
local baseShowHealthUI = ShowHealthUI -- local copy of the base function ShowHealthUI
function ShowHealthUI() -- overwrite the base function (global)
	ShowDepthCounter()
	baseShowHealthUI() -- call the copied base function so its original behaviour is preserved
end
```
(Makes it so it always displays the chamber counter during runs in HADES)

Doing this means that you can add a behaviour to a function call without overwriting the function, this makes your edit more compatible with patches to the game and other mods.
