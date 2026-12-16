# List of desecrated modifiers
source: https://www.poe2wiki.net/wiki/List_of_desecrated_modifiers
last_edit: 2026-01-19T09:56:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Item modifiers, Mod lists

The following are lists of desecrated modifiers.

### Prefix
{{Modifier table
|q_tables=mod_stats, mod_spawn_weights
|q_join=mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where= mod_spawn_weights.value > 0 AND mods.domain = 28 AND mods.generation_type = 1 AND mods.id NOT LIKE "%UniqueKulemak%" AND mods.id NOT LIKE "%MapAbyss%"
|stat_text=1
|level=1
|spawn_weights=1
|q_orderBy = mods.name ASC, mods.id ASC
}}

### Suffix
The modifier {{ml|AbyssModTalismanUlamanSuffixGainXRageOnMeleeHit|display=verbose}} is actually a Kurgal modifier despite having conflicting ID and tags.

{{Modifier table
|q_tables=mod_stats, mod_spawn_weights
|q_join=mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where= mod_spawn_weights.value > 0 AND mods.domain = 28 AND mods.generation_type = 2 AND mods.id NOT LIKE "%UniqueWatcher%" AND mods.id NOT LIKE "%MapAbyss%"
|stat_text=1
|level=1
|spawn_weights=1
|q_orderBy = mods.name ASC, mods.id ASC
}}

### Legacy modifiers
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=  mods.domain = 28 AND (mods.generation_type = 1 OR mods.generation_type = 2) 
|q_having = SUM(mod_spawn_weights.value) = 0 OR SUM(mod_spawn_weights.value) IS NULL
|q_groupBy = mod_spawn_weights._pageID
|stat_text=1
|level=1
|spawn_weights=1
|q_orderBy = mods.name ASC, mods.id ASC
}}

#### Legacy waystone modifiers
{{Modifier table
|q_tables=mod_stats, mod_spawn_weights
|q_join=mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where= mod_spawn_weights.value > 0 AND mods.domain = 28 AND (mods.generation_type = 1 OR mods.generation_type = 2) AND mods.id LIKE "%MapAbyss%"
|stat_text=1
|level=1
|spawn_weights=1
|q_orderBy = mods.name ASC, mods.id ASC
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* The Desecrated modifier on Amulets that granted Skills a chance to not consume Glory, now instead grants 20-30% chance for Skills to retain 40% of Glory on use. This affects existing items with these modifiers, and can be updated to the new values with a Divine Orb.
* The Desecrated modifier granting reduced Movement Speed Penalty from using Skills has been removed.
* Magnitude of Damaging Ailments desecrated mod on staves now rolls from 40 to 64 (previous 31 to 49). Existing items can be updated using a Divine Orb.
* Added new desecrated modifiers for time-lost jewels.{{Undocumented}}
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}
