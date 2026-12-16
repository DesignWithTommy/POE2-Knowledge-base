# Flux
source: https://www.poe2wiki.net/wiki/Flux
last_edit: 2026-12-16T04:06:17Z
categories: Currency items, Expedition, Item classes

{{distinguish|Thaumaturgic Flux}}

Fluxes are a type of currency that can be used on an item to transform an item's resistance modifier to a different type. Hybrid resistances and maximum resistance modifiers will also be transformed.

Modifiers to all elemental resistances will not be transformed.

## List of fluxes
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "%Flux%" 
  AND items.name NOT LIKE "%Thaumaturgic%" AND items.name NOT LIKE "%Perfect%"
|orderBy = items.drop_level, items.metadata_id
|large=1
|stack_size=1
|description=1
|drop_level=1
}}

## Version history
Previously, fluxes used to be able to transform multiple resistance modifiers simultaneously, which could result in an item with multiple resistance modifiers of the same type.
{{Version history table header}}
{{Version history table row|1.0.0|
* Chilling, Blazing, Crackling and Void Fluxes now transform a single random modifier to their corresponding type, and can no longer create multiple modifiers of the same type.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Thaumaturgic Flux
* Perfect Flux

{{Navbox Runes of Aldur}}
{{Navbox Items}}
