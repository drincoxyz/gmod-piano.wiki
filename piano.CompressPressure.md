[![server](https://via.placeholder.com/14/03a9f4/000000?text=+)](https://wiki.facepunch.com/gmod/States#server)
[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[number](https://wiki.facepunch.com/gmod/number) piano.CompressPressure( [number](https://wiki.facepunch.com/gmod/number) pressure )

## Description

Compressess a pressure value into a 6-bit unsigned integer from a 32-bit floating-point number.

> **NOTE**  
Only non-zero pressure values can be compressed into a 6-bit unsigned integer. For example, a pressure value of `0` as a 6-bit unsigned integer actually equates to `0.015625` as a floating-point number, since it is the first possible value out of *64* possible values for a 6-bit unsigned integer. In other words, `1 / 64 = 0.015625`.

> **NOTE**  
Compressing a pressure value will most likely result in decimal precision loss since a 6-bit unsigned integer only supports *64* possible values. This is intended behavior, since this function is used to send pressure values over the network, and sending as little bits as possible over the network is important to remain as network-efficient as possible.

## Arguments

1. [number](https://wiki.facepunch.com/gmod/number) pressure  
The pressure as a floating-point number.

## Returns

1. [number](https://wiki.facepunch.com/gmod/number)  
The pressure as a 6-bit unsigned integer.