## Description

Enumerations used to describe the pedals on a piano.

## Values

Name                  | Value | Description
:-------------------- | :---- | :----------
PIANO_PEDAL_FIRST     | 0     | First / leftmost possible pedal on a piano.
PIANO_PEDAL_LAST      | 2     | Last / rightmost possible pedal on a piano.
PIANO_PEDAL_COUNT     | 3     | Total number of possible pedals on a piano.
PIANO_PEDAL_BITS      | 2     | Total number of bits required to send any given pedal as an unsigned integer over the network.
PIANO_PEDAL_SOFT      | 0     | Soft pedal.
PIANO_PEDAL_SOSTENUTO | 1     | Sostenuto pedal.
PIANO_PEDAL_SUSTAIN   | 2     | Sustain pedal.