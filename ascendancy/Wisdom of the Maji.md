# Wisdom of the Maji
source: https://www.poe2wiki.net/wiki/Wisdom_of_the_Maji
last_edit: 2026-09-10T03:49:54Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy notable passive skills

Stats: Gain the benefits of Bonded modifiers on Runes and Idols
{{Keyword infobox|ShamanOnlyMods}}

Wisdom of the Maji is a notable Ascendancy passive skill for the Shaman that causes runes and idols in augment sockets on equipped items to provide an additional Bonded enchantment to the user.

## Mechanics
While this passive is allocated, equipped items with a rune or idol placed in their augment sockets grant additional enchantment bonuses. The original effect of the augment also still applies. The runes and idols do not need to have been socketed by the character; the effect updates dynamically. Other types of augments do not have Bonded modifiers.

## List of Bonded modifiers
### Lesser runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Rune"
  AND items.tags HOLDS "rune_lesser"
|large=1
|augment_stats=1
|augment_stats_bonded=1
}}

### Regular runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Rune"
  AND items.tags HOLDS "rune_normal"
|large=1
|augment_stats=1
|augment_stats_bonded=1
}}

### Greater runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Rune"
  AND items.tags HOLDS "rune_greater"
|large=1
|augment_stats=1
|augment_stats_bonded=1
}}

### Endgame runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Rune"
  AND items.metadata_id LIKE "%RuneSpecial%"
  AND items.is_drop_restricted = False
|large=1
|augment_limit=1
|augment_stats=1
|augment_stats_bonded=1
}}

### Exclusive runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Rune"
  AND items.is_drop_restricted = True
  AND (items.metadata_id LIKE "%RuneSpecial%" OR items.drop_text LIKE "%remnant%" OR items.name LIKE "%Emergent%")
|large=1
|augment_stats=1
|augment_stats_bonded=1
}}

#### Aldur's Legacy runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Rune"
  AND (items.name LIKE "%Legacy of%")
|large=1
|augment_stats=1
|augment_stats_bonded=1
}}

### Regular idols
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Idol"
  AND items.required_level = 50
|large=1
|augment_limit=1
|augment_stats=1
|augment_stats_bonded=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Standard Rune Bonded Modifiers now grant 20 Life and 20 Mana when socketed in Armour items (previously 10 Life and 10 Mana).
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}
