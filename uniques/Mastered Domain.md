# Mastered Domain
source: https://www.poe2wiki.net/wiki/Mastered_Domain
last_edit: 2026-06-09T18:10:34Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Derived items, Items with implicit modifier overrides, Unique tablets

{{Item
|rarity_id                               = unique
|name                                    = Mastered Domain
|class_id                                = TowerAugmentation
|base_item                               = Irradiated Tablet
|implicit1                               = Adds Irradiated to a Map  / 1 use remaining
|explicit1_text                               = Area counts as  Biome
|explicit1_random_list                   = {{Item random list mods|where=mods.domain=6 AND mods.generation_type=3 AND mods.id LIKE "%AreaCountsAs%Biome%"}}
|flavour_text                            = "For a brief shining time, the Precursors
could resculpt the world as they saw fit."
|release_version                         = 0.5.0
}}

Mastered Domain is a unique Irradiated Tablet.

## Mechanics
This tablet can only be used in towers. Once the tower is completed, all maps within its vision radius can be accessed as if it was connected. It can also be used to access maps that are inaccessible otherwise (e.g. separated via a mountain on the Atlas), but not maps which have other requirements for accessing (e.g. Anomaly maps).

This tablet causes affected maps to count as additional map biome type, which cannot be rerolled:

{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=6 AND mods.generation_type=3 AND mods.id LIKE "%AreaCountsAs%Biome%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
}}

Under certain conditions, such as when this tablet is generated through an Orb of Chance or Nameless Seer, it will initially appear as if it has 10 uses remaining. However, this is purely a visual bug, and will correct to 1 use remaining when transferred to a stash tab.{{bug}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
