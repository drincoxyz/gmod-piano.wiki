[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[boolean](https://wiki.facepunch.com/gmod/boolean) piano.IsMidiInputEnabled()

## Description

Returns whether the client has MIDI input enabled through the `piano_midi_input_enable` console variable.

> **NOTE**  
This doesn't provide MIDI input capability, it's simply a preference option. To integrate MIDI input / output capabilities, visit the [gmod-midi](https://github.com/drincoxyz/gmod-midi) project.

## Returns

1. [boolean](https://wiki.facepunch.com/gmod/boolean)  
`true` if the client enabled MIDI input, `false` otherwise.