# Cleansed map
source: https://www.poe2wiki.net/wiki/Cleansed_map
last_edit: 2026-06-18T18:00:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Atlas, Encounters

{{Keyword infobox|Cleansed}}
Cleansed map are a type of map encounter that can appear after completing a Corrupted Nexus. Doing so will convert all nearby maps affected by Coalesced Corruption to instead become cleansed maps, which contain additional cleansed monster packs.

__TOC__

## Mechanics
{{Keyword infobox|ImmuredFury}}
Cleansed monsters have a chance to drop a Fracturing Orb.

One possible cleansed map modifier causes the unique monster The Immured Fury to appear in the map. The Immured Fury always drops a Fracturing Orb when killed.

## Cleansed monsters
* {{c|unique|The Immured Fury}}
* Fettered Grasper
* Fettered Hook
* Fettered Monstrosity
* Fettered Scythe
* Fettered Snake
* Fettered Spider
* Fettered Thresher
* Fettered Writher

## List of cleansed map modifiers
{{Modifier table
|q_tables=mod_spawn_weights
|q_join=mods._pageID=mod_spawn_weights._pageID
|q_where = mods.domain=6 AND mods.id LIKE "%EndgameCleansed%"
|stat_text=1
}}

* Area contains Obelisks of Cleansing: Obelisks of Cleansing activate once a player gets close enough, granting a 10 second buff that grants 100% increased Item Rarity, 50% increased Armour, Evasion, and Energy Shield, 30% of Damage gained as extra Lightning Damage.
* Players in area have Mounting Greed: Grants a buff that grants a stackable amount of increased Rarity of Items found for each enemy killed, up to 100%. Higher rarity monsters grant more IIR. Stacks decay over time.

## Related atlas passive skills
The following atlas passive skills are related to cleansed maps:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skill_stats.id LIKE "%cleansed%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Introduced to the game.
* Cleansing a Nexus will cause surrounding Maps to become Cleansed Maps which have their own set of Monsters and rewards, including the newly introduced Fracturing Orb.
}}
{{Version history table end}}

{{Navbox Endgame}}
