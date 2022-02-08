[![server](https://via.placeholder.com/14/03a9f4/000000?text=+)](https://wiki.facepunch.com/gmod/States#server)
[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[boolean](https://wiki.facepunch.com/gmod/boolean) [PIANO](PIANO):ShouldPressNote( [number](https://wiki.facepunch.com/gmod/number) note, [number](https://wiki.facepunch.com/gmod/number) pressure )

## Description

Returns whether a note on the piano should be pressed from [Piano](Piano):[PressNote](./Piano:PressNote) being called.

## Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
The note.

2. [number](https://wiki.facepunch.com/gmod/number) pressure  
The pressure to apply to the note.

## Returns

1. [boolean](https://wiki.facepunch.com/gmod/boolean)  
`true` to allow the piano to press the note and call [PIANO](PIANO):[OnNotePressed](./PIANO:OnNotePressed) as a result, `false` otherwise.  