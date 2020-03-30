Mod Utility is maintained [here](https://github.com/MagicGonads/sgg-mod-format/blob/master/Any/ModUtil.lua) and mirrored at the [hades nexus](https://www.nexusmods.com/hades/mods/27)

Mod Utility is used by the format for [mapping tables](https://github.com/MagicGonads/sgg-mod-format/wiki/Format-Specification#mapping-tables) among other things.

Mods can control the truth value of `ModUtil.AutoCollapse` to allow ModUtil to automatically check for tables that need to be collapsed when changed by ModUtil functions.
By default it is `true`, but mods may want to set it to `false` temporarily to save the processing required to check.
If so mods should be manually marking the appropriate tables using `ModUtil.MarkForCollapse`

It defines the functions:    
<table>
	<tr>
		<td>ModUtil.LoadOnce( triggerFunction )</td>
		<td>
			  Adds the supplied function to a list of functions to be loaded exactly once on the next load
		</td>
	</tr>   
	<tr>
		<td>ModUtil.InvertTable( Table )</td>
		<td>    
			  Takes a table and returns an inverse index of that table    	
		</td>
	</tr>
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
	<tr>
		<td>﻿ModUtil.WrapBaseFunction( baseFuncName, preFunc, postFunc, modObject )</td>
		<td>    
			  ﻿﻿Takes the name of a global function, optional two functions, and an optional global mod object and wraps the provided functions around the base function, stores callbacks and retains the old references   
		</td>
	</tr>
</table>  