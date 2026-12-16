# Catalyst
source: https://www.poe2wiki.net/wiki/Catalyst
last_edit: 2026-11-11T00:20:20Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Breach, Catalysts

{{Keyword infobox|Catalyst}}
{{See also|Vaal Catalysing Infuser}}
Catalysts are a type of currency item obtained from the Genesis Tree. Catalysts add a special quality types to rings, amulets, or jewels that enhance the magnitude of modifiers of a specified type. These quality types replace other quality types.

An estimate of relative catalyst weights can be found [https://youtu.be/0i_GNQM-YmM?si=0UnkBnD-LHhUYt5i&t=221 here].

## List of catalysts
### Regular catalysts
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "%Catalyst%" AND items.description LIKE "%ring%"
|large=1
|drop_level=1
|stack_size=1
|description=1
}}

### Jewel catalysts
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "%Refined%Catalyst%" AND items.description LIKE "%jewel%"  
|large=1
|drop_level=1
|stack_size=1
|description=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.2|
* Added a new Necrotic Catalyst which adds quality that enhances Minion Modifiers on a Ring or Amulet. There is also a Refined Necrotic Catalyst, both of which are available through the Genesis Tree.
}}
{{Version history table row|0.5.0|
* Catalysts can no longer drop from Monsters, these are now solely obtained from the Genesis Tree.
* Added a new set of 12 Catalysts that can add new quality modifiers to Jewels.
}}
{{Version history table row|0.3.1b|
* Fixed a bug which allowed you to 'upgrade' Runes, Liquid Emotions and Catalysts in the Essence Stash Tab, which could cause items to be deleted in certain cases.
}}
{{Version history table row|0.2.1|
* The Twisted Domain now drops significantly more Catalysts on average.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Breach}}

{{sister|poewiki}}
