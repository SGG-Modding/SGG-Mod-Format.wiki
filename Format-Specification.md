Mods of this format should ideally assume that they will be placed inside `Mods` folder in `Content/Scripts`

## Import Header
The import header is to tell the future mod loader how to treat this file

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
For example:
```lua
--[[
To install this mod place it inside Content/Scripts/Mods and
add "Import "Mods/MyModName.lua"" to the end of "RoomManager.lua" Or use the mod loader at LINK
]]
```

## Local Config

```lua
local config = {
	...
}
```
A table that contains all of the mod's config options easily editable by users.    
Create global accessor functions if you want other mods to be able to change these.

## Base Functions

Every function from the base game is global meaning you can overwrite them from anywhere in the code.   
So it is possible to edit functions from the base game without having to edit the files those functions are defined in. 

There is a very particular way to do this which is optimum if:
* You are editing a function from the base files (or any global function) and
* Your change to the base function can happen strictly **before** or **after** its original call context

Then you can create a bunch of local copies of these base functions and then override their global functions.     
So might look a bit like:    
```lua
local baseBaseFunctionCall = BaseFunctionCall -- local copy of the base function
function BaseFunctionCall( ... ) -- overwrite the base function (global)
	preBaseFunctionCall( ... ) -- your code here to be executed BEFORE the original call
	baseBaseFunctionCall( ... ) -- call the copied base function so its original behaviour is preserved
        postBaseFunctionCall( ... ) -- your code here to be executed AFTER the original call
end
```

Doing this means that you can add a behaviour to a function call without overwriting the function, this makes your edit more compatible with patches to the game and other mods.   

For example:
```lua
local baseShowHealthUI = ShowHealthUI
function ShowHealthUI()
	ShowDepthCounter() 
	baseShowHealthUI()
end
```
(Makes it so it always displays the chamber counter during runs in HADES)

You can also modify `{...}` (varargs passed to the original function) during the overwritten function to change the behaviour when passed into the original function call.    
For maximum compatibility this should not change the type of any arguments so potential future operations do not cause exceptions or cascading errors.

For example:
```lua
local baseHasResource = HasResource
function HasResource( name, amount )
	if amount then
		return baseHasResource( name, config.PurchaseCost*amount )
	end
	return baseHasResource( name, amount )
end
```
(Modifies the argument `amount` before sending it back into the original function)

Remember that in lua a function has full access to the locals of its call context so you can also modify any of the local variables surrounding where this function is called.    
Be careful if you leverage this though as sometimes a function can be called from multiple places and they are not guarenteed to have even remotely similar locals.   