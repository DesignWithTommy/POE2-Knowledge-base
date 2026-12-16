# Split Personality
source: https://www.poe2wiki.net/wiki/Split_Personality
last_edit: 2026-06-13T00:38:49Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Unique jewels

{{Item
|rarity_id                               = unique
|name                                    = Split Personality
|class_id                                = Jewel
|base_item                               = Ruby
|explicit1_text                               = Can Allocate Passive Skills from the  starting point
|explicit1_random_list                   = {{Item random list mods|where=mods.domain=11 AND mods.generation_type=3 AND mods.id LIKE "%UniqueJewelSplitPersonality%"}}
|flavour_text                            = "Try on another life. See how it fits. You'll
find that your one life is utterly inadequate."
- He of Many Names and Many Faces
|is_corrupted                               = true
|jewel_limit                             = 1
|drop_text                               = Drops from The Raven Trickster.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
}}

Split Personality is a unique Ruby.

## Mechanics
This jewel grants the ability to allocate passive skills from the starting point of a specified class:

{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=11 AND mods.generation_type=3 AND mods.id LIKE "%UniqueJewelSplitPersonality%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
}}

It is possible to unallocate the starting point from your original class, once you connect the tree into one cluster. For example, being a druid, and pathing to warrior's "Melee Damage" starting passive, you're allowed to unspec the starting passives of druid class.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
{{sister|poewiki}}
