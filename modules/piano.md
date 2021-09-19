The `piano` module provides functions for processing piano related information.

## piano.IsNoteNatural

> [boolean](https://wiki.facepunch.com/gmod/boolean) piano.IsNoteNatural( [number](https://wiki.facepunch.com/gmod/number) note )

### Description

Returns whether a note is natural or accidental.

A note is considered natural if it is part of the diatonic scale of C major. In other words, every white key is considered natural, while every black key is considered accidental.

### Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
The note.

### Returns

1. [boolean](https://wiki.facepunch.com/gmod/boolean)  
Whether the note is natural or accidental.

## piano.GetNoteLetter

> [vararg](https://wiki.facepunch.com/gmod/vararg) piano.GetNoteLetter( [number](https://wiki.facepunch.com/gmod/number) note )

### Description

Returns the letter used to describe the note.

### Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
The note.

### Returns

1. [vararg](https://wiki.facepunch.com/gmod/number)  
The letter used to describe the whole tone of the note. A note may have more than one letter associated with it, as is the case with accidental notes, in which case more than one letter will be returned.

## piano.GetNoteSymbol

> [vararg](https://wiki.facepunch.com/gmod/vararg) piano.GetNoteSymbol( [number](https://wiki.facepunch.com/gmod/number) note, [boolean](https://wiki.facepunch.com/gmod/boolean) unicode )

### Description

Returns the symbol used to describe the note.

### Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
The note.
2. [boolean](https://wiki.facepunch.com/gmod/boolean) unicode  
Whether to return the UTF-8 version of the symbol or the ASCII one.  
> **NOTE**: Natural notes do not have an ASCII symbol representation, and instead an empty string is returned.

### Returns

1. [vararg](https://wiki.facepunch.com/gmod/number)  
The symbol used to describe the whole tone of the note. A note may have more than one symbol associated with it, as is the case with accidental notes, in which case more than one symbol will be returned.

## piano.GetNoteOctave

> [number](https://wiki.facepunch.com/gmod/number) piano.GetNoteOctave( [number](https://wiki.facepunch.com/gmod/number) note )

### Description

Returns the octave of a note.

### Arguments

1. [number](https://wiki.facepunch.com/gmod/number) note  
The note.

### Returns

1. [number](https://wiki.facepunch.com/gmod/number)  
The octave of the note.