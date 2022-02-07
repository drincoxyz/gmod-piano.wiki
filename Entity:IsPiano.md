[![server](https://via.placeholder.com/14/03a9f4/000000?text=+)](https://wiki.facepunch.com/gmod/States#server)
[![client](https://via.placeholder.com/14/dea909/000000?text=+)](https://wiki.facepunch.com/gmod/States#client)
[boolean](https://wiki.facepunch.com/gmod/boolean) [Entity](https://wiki.facepunch.com/gmod/Entity):IsPiano()

## Description

Returns whether the entity is a piano or not.

> **NOTE**  
An entity is considered a piano if it uses a metatable that is, or is a descendent of the [Piano](Piano) metatable, and doesn't override this function. So technically this will always return `false` when called on entities that use the `Entity` class. This is also how it works for similar functions like [Entity:IsPlayer](https://wiki.facepunch.com/gmod/Entity:IsPlayer), where the [Player](https://wiki.facepunch.com/gmod/Player) metatable secretly has its own version of the function that always returns `true`, depsite it saying it "checks" if the the entity is a player or not.

## Returns

1. [boolean](https://wiki.facepunch.com/gmod/boolean)  
`true` if the entity is a piano, `false` otherwise.