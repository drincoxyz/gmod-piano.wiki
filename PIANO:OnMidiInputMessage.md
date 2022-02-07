[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[PIANO](PIANO):OnMidiInputMessage( [number](https://wiki.facepunch.com/gmod/number) message, [vararg](https://wiki.facepunch.com/gmod/vararg) data )

## Description

Called when a MIDI input message is received while the [LocalPlayer](https://wiki.facepunch.com/gmod/Global.LocalPlayer) is using the piano.

## Arguments

1. [number](https://wiki.facepunch.com/gmod/number) message  
The MIDI message that was received. See [MIDI_MESSAGE](https://github.com/drincoxyz/gmod-midi/wiki/MIDI_MESSAGE) from the [gmod-midi](https://github.com/drincoxyz/gmod-midi) project.

2. [vararg](https://wiki.facepunch.com/gmod/vararg) data  
Additional data that was sent with the MIDI message.