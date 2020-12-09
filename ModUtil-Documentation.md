Mod Utility is maintained [here](https://github.com/MagicGonads/sgg-mod-format/blob/master/Any/ModUtil) and mirrored at the [hades nexus](https://www.nexusmods.com/hades/mods/27)

Mod Utility is used by the format for [mapping tables](https://github.com/MagicGonads/sgg-mod-format/wiki/Import-Type:-LUA#mapping-tables) and [wrapping functions](https://github.com/MagicGonads/sgg-mod-format/wiki/Import-Type:-LUA#wrapping-functions) among other things.

It is confirmed to work on both Pyre and Hades

## Module Contents

### Variables
<table>
	<tr>
		<td>ModUtil.config.AutoCollapse </td><td> boolean</td>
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
		<td>ModUtil.Overrides </td><td> table</td>
		<td>    
			  List by mirrored index of information about mods that override the value.
		</td>
	</tr>
	<tr>
		<td>ModUtil.WrapCallbacks </td><td> table</td>
		<td>    
			  List by mirrored index of information about mods that wrap the function.
		</td>
	</tr>
	<tr>
		<td>ModUtil.PerFunctionEnv </td><td> table</td>
		<td>    
			  List by mirrored index of duplicated function environments.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Anchors </td><td> table</td>
		<td>    
			  Contains all the screen components that are created and managed by ModUtil and their data
		</td>
	</tr>
	<tr>
		<td>ModUtil.GlobalConnector </td><td> table</td>
		<td>    
			  String that replaces "." when converting paths to global elements (default "__")
		</td>
	</tr>
	<tr>
		<td>ModUtil.FuncsToLoad </td><td> table</td>
		<td>    
			  Functions that will be ran once on the next load.
		</td>
	</tr>
	<tr>
		<td>ModUtil.MarkedForCollapse </td><td> table</td>
		<td>    
			  Tables that will be collapsed on the next load.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Transistor</td><td> table</td>
		<td>    
			  Table of Transistor specific contents, will be nil if the game isn't Transistor.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Pyre</td><td> table</td>
		<td>    
			  Table of Pyre specific contents, will be nil if the game isn't Pyre.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades</td><td> table</td>
		<td>    
			  Table of Hades specific contents, will be nil if the game isn't Hades.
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
	<tr>
		<td>ModUtil.GlobaliseModFuncs( modObject )</td>
		<td>    
			  Creates globals that point to every extant function in the mod (so buttons can call them)	
		</td>
	</tr>
</table>

#### Data Functions:
<table>
	<tr>
		<td>ModUtil.ValueString( o )</td>
		<td>    
			  Returns string formated for displaying this object as the value of a table	
		</td>
	</tr>
	<tr>
		<td>ModUtil.KeyString( o )</td>
		<td>    
			  Returns string formated for displaying this object as the key of a table
		</td>
	</tr>
	<tr>
		<td>ModUtil.TableKeysString( o )</td>
		<td>    
			  Returns a string displaying the keys of the table
		</td>
	</tr>
	<tr>
		<td>ModUtil.ToString( o )</td>
		<td>    
			  Returns recursive string representation of object for display
		</td>
	</tr>
	<tr>
		<td>ModUtil.ToStringLimited( o, n, m, t, j )</td>
		<td>    
			  Returns string representation of object for display, reduced if a table: up to n items from the m'th item onwards (both parameters can be given as tables to specify for different recursion depths), of type matching the string in t[j] or any type if t[j] = true or if t[j][type], recurses while incrementing j if t has more elements.
		</td>
	</tr>
	<tr>
		<td>ModUtil.ChunkText( text, chunkSize, maxChunks )</td>
		<td>    
			  Splits text into a table of lines so that the text fits in a certain size	
		</td>
	</tr>
	<tr>
		<td>ModUtil.InvertTable( Table )</td>
		<td>    
			  Takes a table and returns an inverse index of that table    	
		</td>
	</tr>
	<tr>
		<td>ModUtil.NewTable( Table, key )</td>
		<td>    
			  Creates a new empty table at Table[key] if there isn't already something there   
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
		<td>ModUtil.PathGet( Path )</td>
		<td>    
			  Returns the value at the path.    
		</td>
	</tr>
	<tr>
		<td>ModUtil.PathSet( Path, Value )</td>
		<td>    
			  Sets the value at the path.    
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
		<td>ModUtil.PathNilTable( Path, NilTable )</td>
		<td>    
			  Takes a table at the path and maps all of the chained entries of NilTable that exist in it to nil    
		</td>
	</tr>
	<tr>
		<td>ModUtil.PathSetTable( Path, SetTable )</td>
		<td>    
			  Takes a table at the path and maps all of the chained entries of SetTable to entries in it   
		</td>
	</tr>
	<tr>
		<td>ModUtil.GlobalisePath( Path )</td>
		<td>    
			  Takes a path and creates a global at the joined path that points to the object at the path.
		</td>
	</tr>
	<tr>
		<td>ModUtil.GlobaliseFuncs( Table, Path )</td>
		<td>    
			  Takes a table and creates globals that point to every function in it (so buttons can call them). Path must be the path to the table.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Override( baseTable, IndexArray, Value, modObject )</td>
		<td>    
			  Stores the current value of the item in the base table at the end of the index chain into ModUtil along with the new value and the mod object, then overwrites the value.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Restore( baseTable, IndexArray )</td>
		<td>    
			  Restores the previous value of the item in the base table at the end of the index chain since the last override. Returns the current override.
		</td>
	</tr>
	<tr>
		<td>ModUtil.BaseOverride( basePath , Value, modObject )</td>
		<td>    
			  Stores the current value of the global at Path into ModUtil along with the new value and the mod object and overwites the value.   	
		</td>
	</tr>
	<tr>
		<td>ModUtil.BaseRestore( basePath )</td>
		<td>    
			  Restores the previous value of the global at Path since the last override. Returns the current override.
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
		<td>﻿ModUtil.WrapFunction( funcTable, IndexArray, wrapFunc, modObject )</td>
		<td>    
			  ﻿﻿Finds the function at the end of the index chain in the given table, a local function, and an optional global mod object and wraps the provided function around the table function, stores callbacks and retains the old references   
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.RewrapFunction( funcTable, IndexArray )</td>
		<td>    
			  ﻿Takes a function at the end of the index chain in the given table,﻿ iterates its the WrapCallback stack, reconstructing the wraps on top of a possibly changed base function.
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.UnwrapFunction( funcTable, IndexArray )</td>
		<td>    
			  ﻿﻿Restores the function at the end of the index chain in the given table to what it was before the latest wrap. Returns the current wrap.
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.WrapBaseFunction( baseFuncPath, wrapFunc, modObject )</td>
		<td>    
			  ﻿﻿Takes the path to a global function, a local function, and an optional global mod object and wraps the provided function around the base function, stores callbacks and retains the old references   
		</td>
	</tr>
	</tr>
		<td>﻿ModUtil.RewrapBaseFunction( baseFuncPath )</td>
		<td>    
			  ﻿﻿Takes the path to a global function, iterates over its WrapCallback stack, reconstructing the wraps on top of a possibly changed base function.
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.UnwrapBaseFunction( baseFuncPath )</td>
		<td>    
			  ﻿﻿Restores the global function at the end of path to what it was before the latest wrap. Returns the current wrap.
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.WrapWithinFunction( baseTable, indexArray, envIndexArray, wrapFunc, modObject )</td>
		<td>    
			  Wrap a function, so that you can insert code that runs before/after that function whenever
		it's called from within a particular other function, and modify the return value if needed.
		Generally, you should use ModUtil.WrapBaseWithinFunction for a more modder-friendly interface.
		</td>
		<td>
		baseTable	- the base table for function and environment lookups (usually _G)
		indexArray	- the list of indices identifying the function within with the wrap will apply
		envIndexArray	- the list of indices identifying the function whose calls will be wrapped
		wrapFunc	- the wrapping function
		modObject	- (optional) the mod performing the wrapping, for debug purposes
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.RewrapFunction( funcTable, IndexArray )</td>
		<td>    
			  ﻿Takes a function at the end of the index chain in the given table,﻿ iterates its the WrapCallback stack, reconstructing the wraps on top of a possibly changed base function.
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.UnwrapFunction( funcTable, IndexArray )</td>
		<td>    
			  ﻿﻿Restores the function at the end of the index chain in the given table to what it was before the latest wrap. Returns the current wrap.
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.WrapBaseFunction( baseFuncPath, wrapFunc, modObject )</td>
		<td>    
			  ﻿﻿Takes the path to a global function, a local function, and an optional global mod object and wraps the provided function around the base function, stores callbacks and retains the old references   
		</td>
	</tr>
	</tr>
		<td>﻿ModUtil.RewrapBaseFunction( baseFuncPath )</td>
		<td>    
			  ﻿﻿Takes the path to a global function, iterates over its WrapCallback stack, reconstructing the wraps on top of a possibly changed base function.
		</td>
	</tr>
	<tr>
		<td>﻿ModUtil.UnwrapBaseFunction( baseFuncPath )</td>
		<td>    
			  ﻿﻿Restores the global function at the end of path to what it was before the latest wrap. Returns the current wrap.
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
	<tr>
		<td>ModUtil.JoinIndexArrays( A, B )</td>
		<td>    
			  Joins the index array B to the end of the index array A
		</td>
	</tr>
	<tr>
		<td>ModUtil.PathArray( Path )</td>
		<td>    
			  Converts a path (string sequence of indexes separated by ".") to an index array (sequence of indexes in a table)
		</td>
	</tr>
	<tr>
		<td>ModUtil.JoinPath( Path )</td>
		<td>    
			  Joins a path (string sequence of indexes separated by ".") by replacing each "." with the global connector (default "__")
		</td>
	</tr>
</table>

### Hades Specific Contents
<table>
	<tr>
		<td>ModUtil.Hades.PrintStackHeight</td>
		<td>    
			  Number of lines of text visible the next time a fresh print stack is created
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.PrintStackCapacity</td>
		<td>    
			  Number of lines of text stored in the buffer of the next fresh print stack created
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.PrintStackChunks( text, linespan, delay, color, bgcol, fontsize, font, sound )</td>
		<td>    
			  Prints block/paragraph text to a list visible on a panel at the base of the screen. (Displays multiple prints at once)
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.PrintStack( text, delay, color, bgcol, fontsize, font, sound )</td>
		<td>    
			  Prints text to a list visible on a panel at the base of the screen. (Displays multiple prints at once)
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.PrintDisplay( text , delay, color )</td>
		<td>    
			  Prints text to the top of the screen. (Can only display one at a time)
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.PrintOverhead(text, delay, color, dest)</td>
		<td>    
			  Prints text above dest (defaults to the player). (Can only display one at a time)
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.OpenMenu( group, closeFunc, openFunc )</td>
		<td>    
			  Begins setup for opening a Menu of a unique group name, closeFunc is called after the menu is closed and after a room transition (which closes all menus forcibly)
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.PostOpenMenu( group )</td>
		<td>    
			  Ends setup for opening a ModUtil Menu, run after you have attached all the components you want to the menu.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.CloseMenu( screen, button )</td>
		<td>    
			  Safely closes a Menu without breaking input or other menus and calls the closeFunc.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.DimMenu( screen )</td>
		<td>    
			  Adds a dim layer behind the screen, must be run before other elements so it is drawn behind them.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.UndimMenu( screen )</td>
		<td>    
			  Makes the dim added by DimMenu completely transparent (to keep the layer order the same)
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.NewMenuYesNo( group, closeFunc, openFunc, yesFunc, noFunc, title, body, yesText, noText, icon, iconScale)</td>
		<td>    
			  Creates a stackable Yes/No dialog, use may require a tutorial unto itself.
		</td>
	</tr>
	<tr>
		<td>ModUtil.Hades.CloseMenuYesNo( screen, button )</td>
		<td>    
			  Closes a Yes/No dialog, called after any of its three buttons are pressed.
		</td>
	</tr>
</table>