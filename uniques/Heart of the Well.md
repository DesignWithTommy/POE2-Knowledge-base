# Heart of the Well
source: https://www.poe2wiki.net/wiki/Heart_of_the_Well
last_edit: 2026-06-01T17:40:02Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Abyss, Derived items, Items with improper modifiers, Pages with broken skill links, Unique jewels

{{Item
|rarity_id                               = unique
|name                                    = Heart of the Well
|class_id                                = Jewel
|base_item                               = Diamond
|explicit1_text                               = 
|explicit2_text                               = 
|explicit3_text                               = 
|explicit4_text                               = 
|explicit5_text                               = 
|explicit5_random_list                   = {{Item random list mods|where=mods.domain=28 AND mods.generation_type=3 AND mods.id LIKE "%UniqueHeart%"}}
|flavour_text                            = Countless souls scream in agonising harmony,
forever sinking under the weight of the newly dead.
|jewel_limit                             = 1
|drop_text                               = Drops from Lichborn exiles in Abyss encounters.
|is_drop_restricted                      = true
|release_version                         = 0.3.0
}}

Heart of the Well is a unique Diamond.

## Mechanics
This jewel always drops with two unrevealed Desecrated prefixes and two unrevealed Desecrated suffixes that roll from a pool exclusive to this jewel.

The Atlas passive Blessing of the Source adds a chance for Heart of the Well to drop with an additional Desecrated affix.

{{Item acquisition}}

## List of desecrated prefixes
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=28 AND mods.generation_type=3 AND mods.id LIKE "%UniqueHeartPrefix%"
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## List of desecrated suffixes
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=28 AND mods.generation_type=3 AND mods.id LIKE "%UniqueHeartSuffix%"
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Abyss}}
{{Navbox Unique Items}}
