## Description

Enumerations used to describe the notes on a piano.

## Values

Name              | Value | Description
:---------------- | :---- | :----------
PIANO_NOTE_FIRST  | 0     | First / lowest possible note on a piano.
PIANO_NOTE_LAST   | 87    | Last / highest possible note on a piano.
PIANO_NOTE_COUNT  | 88    | Total number of possible notes on a piano.
PIANO_NOTE_BITS   | 7     | Minimum number of bits required to send any given note as an unsigned integer over the network.
PIANO_NOTE_OFFSET | 9     | Number of notes from the first note in [PIANO_OCTAVE_FIRST](PIANO_OCTAVE) to offset `PIANO_NOTE_FIRST`.