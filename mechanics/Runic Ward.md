# Runic Ward
source: https://www.poe2wiki.net/wiki/Runic_Ward
last_edit: 2026-06-06T23:23:54Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Newly released content, Resources, Stubs

{{New content|0.5.0}}
{{stub}}
{{Keyword infobox|Ward}}
Runic Ward (or Ward) is a resource granted by items related to Expedition. If the user's life is reduced below 1, damage will be taken from Runic Ward to attempt to prevent the user's death. Runic Ward is also used as a cost for Kalguuran skills.

__TOC__

## Mechanics
Mechanically, Runic Ward can be thought of as energy shield in reverse; all damage will be taken from life before runic ward. If an instance of damage were to exceed the user's life and runic ward pool, they will still die.

Runic Ward has a base regeneration rate of 5% per second.

Monsters with any amount of Runic Ward are immune to Culling Strike.

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Runic%Ward%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND (augments.stat_text LIKE "%Runic%Ward%" OR augments.stat_text_bonded LIKE "%Runic%Ward%")
|large=1
|drop_level=1
|augment_stats=1
|augment_stats_bonded=1
|augment_limit=1
}}

## Related skill gems
{{Drop enabled gem table
|where=skill.stat_text LIKE '%Runic%Ward%'
|mana=1
|cast_time=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki=Ward}}
