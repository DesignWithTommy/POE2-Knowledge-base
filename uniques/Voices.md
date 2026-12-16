# Voices
source: https://www.poe2wiki.net/wiki/Voices
last_edit: 2026-06-25T21:49:34Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Unique jewels

{{Item
|rarity_id                               = unique
|name                                    = Voices
|class_id                                = Jewel
|base_item                               = Sapphire
|explicit1_text                               = Allocates (2-4) Sinister Jewel sockets
|explicit1_random_list                   = {{Item random list mods|where=mods.domain=11 AND mods.generation_type=3 AND mods.id LIKE "%UniqueJewelGrantsVoicesJewelSockets%"}}
|flavour_text                            = Only a madman would ignore a god's instructions.
|is_corrupted                               = true
|jewel_limit                             = 1
|drop_text                               = Drops in the Simulacrum.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
}}

Voices is a unique Sapphire.

## Mechanics
Sinister Jewel Sockets are jewel sockets that can be temporarily unlocked exclusively by socketing this jewel. They are located directly to the left of the character's portrait at the centre of the passive skill tree. Unique jewels cannot be placed in Sinister Jewel Sockets.

{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=11 AND mods.generation_type=3 AND mods.id LIKE "%UniqueJewelGrantsVoicesJewelSockets%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
{{sister|poewiki}}
