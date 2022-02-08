[![server](https://via.placeholder.com/14/03a9f4/000000?text=+)](https://wiki.facepunch.com/gmod/States#server)
[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[boolean](https://wiki.facepunch.com/gmod/boolean) [PIANO](PIANO):ShouldPressNote( [number](https://wiki.facepunch.com/gmod/number) note, [number](https://wiki.facepunch.com/gmod/number) pressure )

## Description

Returns whether a note on the piano should be pressed from [Piano](Piano):[PressNote](./Piano:PressNote) being called.

By default, a piano can press a note if it's between `PIANO_NOTE_MIN` and `PIANO_NOTE_MAX`, isn't already being pressed, and if [GM](https://wiki.facepunch.com/gmod/GM):[ShouldPianoPressNote](./GM:ShouldPianoPressNote) and its hooks do not return `false`.

## Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
The note.

2. [number](https://wiki.facepunch.com/gmod/number) pressure  
The pressure to apply to the note.

## Returns

1. [boolean](https://wiki.facepunch.com/gmod/boolean)  
`true` to allow the piano to press the note and call [PIANO](PIANO):[OnNotePressed](./PIANO:OnNotePressed) as a result, `false` otherwise.  