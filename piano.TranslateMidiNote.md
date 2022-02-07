[![server](https://via.placeholder.com/14/03a9f4/000000?text=+)](https://wiki.facepunch.com/gmod/States#server)
[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[number](https://wiki.facepunch.com/gmod/number) piano.TranslateMidiNote( [number](https://wiki.facepunch.com/gmod/number) note, [boolean](https://wiki.facepunch.com/gmod/boolean) reverse = false )

## Description

Translates a note from / to a MIDI note to / from a piano note.

## Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
Either the piano note or MIDI note, depending on the `reverse` argument.

2. [boolean](https://wiki.facepunch.com/gmod/boolean) reverse = false  
`true` translates the `note` argument from a piano note to a MIDI note, `false` does the opposite.

## Returns

1. [number](https://wiki.facepunch.com/gmod/number)  
Either the translated piano note or MIDI note, depending on the `reverse` argument.