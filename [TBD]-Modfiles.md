[TBD]

The mod importer (modimporter.py) will read the `modfile.txt` file in your mod's folder.

The simplest file to import all the lua scripts in the folder "Scripts" in your mod's folder:
```
Import "Scripts"
```

More generally
```
Import <files or folders>
```

Modifiers you can use before Import are:
```
Load Priority <number>

To <files or folders>
```

The mod file can also be used to merge sjson files
```
To <some sjson>
SJSON <a mod's sjson>
```
and xml files
```
To <some xml>
XML <a mod's xml>
```
More details will be given later