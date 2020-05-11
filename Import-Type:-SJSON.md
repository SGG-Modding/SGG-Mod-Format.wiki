<table>
	<tr>
		<td><a href = "#mirroring-structure">Mirroring Structure</a></td>
	</tr>    
	<tr>
		<td><a href = "#keywords">Keywords</a></td>
	</tr>   
</table>

---

## Mirroring Structure

## Keywords

### Sequences

Sequences are marked by brackets (`[` and `]`)   
Sequence keywords are the values of the first entry:
- "_append"   
  Adds all its entries to the end of the sequence mirrored in the original file (if it is a sequence)
- "_delete"
  Removes the object mirrored in the original file
- "_replace"
  Replaces the object mirrored at the original file with itself (not including the keyword)

### Dictionaries

Dictionaries are marked by bracers (`{` and `}`)   
Dictionary keywords are keys with truthy values:
- "_sequence"   
  Ignores all keys that are not stringified positive integers.  
  Keys that are positive integers are mapped to the entry at the integer value of the key in the sequence mirrored in the original file
- "_delete"
  Removes the object mirrored in the original file
- "_replace"
  Replaces the object mirrored at the original file with itself (not including the keyword)
