# Soul core
source: https://www.poe2wiki.net/wiki/Soul_core
last_edit: 2026-09-15T17:06:10Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Soul cores, Trial of Chaos

{{Keyword infobox|SoulCore}}
Soul Cores are a type of augment. Soul Cores are mainly acquired from the Trial of Chaos as a trial reward; endgame Soul Cores are exclusive to the endgame Trial of Chaos requiring an Inscribed Ultimatum of area level 65+. 

Some soul cores have a limit of 1 per character. If your character has multiple items with the same soul core equipped, the items with those soul cores will be disabled.

Ancient soul cores can obtained by modifying soul cores with a Core Destabiliser (or its crafting bench equivalent from Atziri's Temple). Ancient soul cores are classified as Ancient Augments, which have a shared limit of one per character.

## List of soul cores
### List of regular soul cores
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "SoulCore"
  AND (items.tags HOLDS "soul_core_tier1" OR items.tags HOLDS "soul_core_tier2")
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
}}

### List of endgame soul cores
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "SoulCore"
  AND (items.tags HOLDS "soul_core_tier3" OR
items.tags HOLDS "soul_core_tier4")
|large=1
|drop_level=1
|augment_limit=1
|augment_stats=1
}}

### List of ancient soul cores
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "SoulCore"
  AND items.tags HOLDS "soul_core_vaal"
|large=1
|drop_level=1
|augment_limit=1
|augment_stats=1
}}

## Related Unique items
{{Drop enabled unique item table
|where=items.stat_text LIKE "%Soul Core%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.1|
* Added 15 new Endgame Soulcores.
}}
{{Version history table row|0.2.0f|
* Soul Cores now display the level requirement of the added enchantment on the soul core itself. {{Undocumented}}
}}
{{Version history table row|0.1.1e|
* Soul Cores are no longer able to drop outside of the Temple of Chaos.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Trial of Chaos}}
{{Navbox Items}}
