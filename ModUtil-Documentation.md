Mod Utility is maintained [here](https://github.com/MagicGonads/sgg-mod-format/blob/master/Any/ModUtil.lua) and mirrored at the [hades nexus](https://www.nexusmods.com/hades/mods/27)

Mod Utility is used by the format for [mapping tables](https://github.com/MagicGonads/sgg-mod-format/wiki/Format-Specification#mapping-tables) among other things.

Mods can control the truth value of `ModUtil.AutoCollapse` to allow ModUtil to automatically check for tables that need to be collapsed when changed by ModUtil functions.
By default it is `true`, but mods may want to set it to `false` temporarily to save the processing required to check.
If so mods should be manually marking the appropriate tables using `ModUtil.MarkForCollapse`

## Module Contents

### Variables
<table>
	<tr>
		<td>ModUtil.AutoCollapse </td><td> boolean</td>
		<td>    
			  If ModUtil will automatically check for tables that need to be collapsed when changed by ModUtil functions 	
		</td>
	</tr>
	<tr>
		<td>ModUtil.Mods </td><td> table</td>
		<td>    
			  List of the registered mod objects in the order registered in
		</td>
	</tr>
	<tr>
		<td>ModUtil.ModOverrides </td><td> table</td>
		<td>    
			  List by global of mods that used StoreOverride on the global before overwriting it
		</td>
	</tr>
	<tr>
		<td>ModUtil.WrapCallbacks </td><td> table</td>
		<td>    
			  List by global function name of lists of mods that wrapped the function
		</td>
	</tr>
	<tr>
		<td>ModUtil.Anchors </td><td> table</td>
		<td>    
			  Contains all the screen elements / obstacles / components created and managed by ModUtil
		</td>
	</tr>
</table>

#### Setup Functions:
<table>
	<tr>
		<td>ModUtil.RegisterMod( modName )</td>
		<td>    
			  Registers/creates a global table , adds it to save ignores, and tracks it.   	
		</td>
	</tr>
</table>

#### Data Functions:
<table>
	<tr>
		<td>ModUtil.InvertTable( Table )</td>
		<td>    
			  Takes a table and returns an inverse index of that table    	
		</td>
	</tr>
	<tr>
		<td>ModUtil.StoreOverride( globalName , modObject )</td>
		<td>    
			  Stores the current value of the global in the modObject and registers it with ModUtil    	
		</td>
	</tr>
	<tr>
		<td>ModUtil.SafeGet( Table, IndexArray )</td>
		<td>    
			  Takes a table and optionally an array of sequential indexes and gets the value at the end of the chain or nil if an index doesn't exist    
		</td>
	</tr>
	<tr>
		<td>ModUtil.SafeSet( Table, IndexArray, Value )</td>
		<td>    
			  Takes a table and required array of sequential indexes and sets the value at the end of the chain or does nothing if an index doesn't exist    
		</td>
	</tr>
	<tr>
		<td>ModUtil.MapNilTable( InTable, NilTable )</td>
		<td>    
			  Takes a table and maps all of the chained entries of NilTable that exist in InTable to nil    
		</td>
	</tr>
	<tr>
		<td>ModUtil.MapSetTable( InTable, SetTable )</td>
		<td>    
			  Takes a table and maps all of the chained entries of SetTable to entries in InTable   
		</td>
	</tr>
</table>

#### Interrupt Functions
<table>  
	<tr>
		<td>ModUtil.LoadOnce( triggerFunction )</td>
		<td>
			  Adds the supplied function to a list of functions to be loaded exactly once on the next load
		</td>
	</tr>   
	<tr>
		<td>ModUtil.LoadFuncs( triggerArgs )</td>
		<td>
			  Loads the internal list of functions exactly once supplied with triggerArgs
		</td>
	</tr> 
	<tr>
		<td>﻿ModUtil.WrapBaseFunction( baseFuncName, wrapFunc, modObject )</td>
		<td>    
			  ﻿﻿Takes the name of a global function, a local function, and an optional global mod object and wraps the provided functions around the base function, stores callbacks and retains the old references   
		</td>
	</tr>
</table> 

#### Miscellaneous Functions
<table>
	<tr>
		<td>ModUtil.RandomColor(rng)</td>
		<td>    
			  Returns a random color from Color table    	
		</td>
	</tr>
</table>

#### Management Functions
<table>
	<tr>
		<td>ModUtil.IsUnKeyed( Table )</td>
		<td>    
			  Takes a table and returns whether it has no non-numeric keys   
		</td>
	</tr>
	<tr>
		<td>ModUtil.AutoIsUnKeyed( Table )</td>
		<td>    	
			  Takes a table and returns whether it has no non-numeric keys used internally by ModUtil based on config    
		</td>
	</tr>
	<tr>
		<td>ModUtil.MarkForCollapse( Table, IndexArray )</td>
		<td>    
			  Takes a table and optionally an array of sequential indexes and marks the table at the end of the chain for collapsing by ModUtil    
		</td>
	</tr>
	<tr>
		<td>ModUtil.CollapseMarked()</td>
		<td>    
			  Collapses all the tables marked by ModUtil and clears the list of tables marked for collapse    
			  ModUtil automatically collapses marked tables on every load    
		</td>
	</tr>
</table>

### Hades Specific Functions 
<table>
	<tr>
		<td>ModUtil.Hades.PrintStack( text, color, bgcol, delay, sound)</td>
		<td>    
			  Prints `text` to a list visible on a panel at the base of the screen. (Displays multiple prints at once)
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.PrintDisplay( text , delay, color )</td>
		<td>    
			  Prints text to the top left corner of the screen. (Can only display one at a time)
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.PrintOverhead(text, delay, color, dest)</td>
		<td>    
			  Prints text above dest (defaults to the player). (Can only display one at a time)
		</td>
	</tr>
</table>