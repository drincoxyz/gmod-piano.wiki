[![server](https://via.placeholder.com/14/03a9f4/000000?text=+)](https://wiki.facepunch.com/gmod/States#server)
[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[number](https://wiki.facepunch.com/gmod/number) [piano](piano).TranslateMidiNote( [number](https://wiki.facepunch.com/gmod/number) note )

## Description

Translates a MIDI note into a piano note.

> **NOTE**  
This function references an external `MIDI_NOTE_A0` enumeration to determine the transposition from a MIDI note to a piano note, which is *not* defined in this project. Instead, this enumeration is defined in the [gmod-midi](https://github.com/drincoxyz/gmod-midi) project. The `piano` module will automatically load the `midi` module if it is available, thus defining the `MIDI_NOTE_A0` enumeration. Because of this, it is advised to only use this function in situations where it is known that the `midi` module has been loaded.

## Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
The MIDI note.

## Returns

1. [number](https://wiki.facepunch.com/gmod/number)  
The piano note.