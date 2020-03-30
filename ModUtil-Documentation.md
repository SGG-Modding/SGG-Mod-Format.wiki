Mod Utility is used by the format for [mapping tables](https://github.com/MagicGonads/sgg-mod-format/wiki/Format-Specification#mapping-tables) among other things.

It defines the functions:
- `ModUtil.LoadOnce( triggerFunction )`    
    	Adds the supplied function to a list of functions to be loaded exactly once on the next load    

﻿﻿- `ModUtil.InvertTable( Table )`    
    	Takes a table and returns an inverse index of that table    	

﻿- `ModUtil.IsUnKeyed( Table )`    
    	Takes a table and returns whether it has no non-numeric keys   
 
- `ModUtil.AutoIsUnKeyed( Table )`    	
    	Takes a table and returns whether it has no non-numeric keys used internally by ModUtil based on config    

- `ModUtil.MarkForCollapse( Table, IndexArray )`    
    	Takes a table and optionally an array of sequential indexes and marks the table at the end of the chain for collapsing by ModUtil    

- `ModUtil.CollapseMarked()`    
    	Collapses all the tables marked by ModUtil and clears the list of tables marked for collapse    
    ﻿﻿	ModUtil automatically collapses marked tables on every load    	

- `ModUtil.SafeGet( Table, IndexArray )`    
﻿﻿    	Takes a table and optionally an array of sequential indexes and gets the value at the end of the chain or nil if an index doesn't exist    

- `ModUtil.SafeSet( Table, IndexArray, Value )`    
    	Takes a table and required array of sequential indexes and sets the value at the end of the chain or does nothing if an index doesn't exist    

- `ModUtil.MapNilTable( InTable, NilTable )`    
    ﻿﻿	Takes a table and maps all of the chained entries of NilTable that exist in InTable to nil    

- ﻿`ModUtil.MapSetTable( InTable, SetTable )`    
    	Takes a table and maps all of the chained entries of SetTable to entries in InTable    

Mod Utility is maintained [here](https://github.com/MagicGonads/sgg-mod-format/blob/master/Any/ModUtil.lua) and mirrored at the [hades nexus](https://www.nexusmods.com/hades/mods/edit/?id=27)