[![server](https://via.placeholder.com/14/03a9f4/000000?text=+)](https://wiki.facepunch.com/gmod/States#server)
[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[number](https://wiki.facepunch.com/gmod/number) piano.ConvertPressureFromFloatToUInt( [number](https://wiki.facepunch.com/gmod/number) pressure )

## Description

Converts a pressure value from a float to an unsigned integer.

> **NOTE**  
This conversion will likely result in precision loss due to pressure being limited to 6 bits as an unsigned integer, which only supports 64 possible integer values, as opposed to the 24-bit decimal precision as a float. This is the intended behavior, since this conversion is used to send pressure values over the network, which must remain as network efficient as possible.

## Arguments

1. [number](https://wiki.facepunch.com/gmod/number) pressure  
The pressure as a float.

## Returns

1. [number](https://wiki.facepunch.com/gmod/number)  
The pressure as an unsigned integer.