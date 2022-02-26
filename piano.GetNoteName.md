[![server](https://via.placeholder.com/12/03a9f4/03a9f4)](https://wiki.facepunch.com/gmod/States#server)
[![client](https://via.placeholder.com/12/dea909/dea909)](https://wiki.facepunch.com/gmod/States#client)
[vararg](https://wiki.facepunch.com/gmod/vararg) [piano](piano).GetNoteName( [number](https://wiki.facepunch.com/gmod/number) note )

## Descriptions

Returns the name of a note.

## Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
The note number.

## Returns

1. [vararg](https://wiki.facepunch.com/gmod/vararg)  
The corresponding [PIANO_NOTE](PIANO_NOTE) enumeration as a string. Some notes (i.e. accidental notes) have multiple names, in which case each name is returned as variable arguments. Invalid notes will always return "PIANO_NOTE_INVALID", the enumeration of which corresponds to `-1`, representing any invalid note.