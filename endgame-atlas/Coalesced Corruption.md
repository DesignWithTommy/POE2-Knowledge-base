# Coalesced Corruption
source: https://www.poe2wiki.net/wiki/Coalesced_Corruption
last_edit: 2026-07-20T04:27:05Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Atlas, Breach monsters, Encounters

{{Keyword infobox|CoalescedCorruption}}
{{Keyword infobox|ContainsCorruption}}
Coalesced Corruption, sometimes called Beyond in reference to a similar mechanic in Path of Exile 1, is a type of map encounter that appears in areas affected by corruption. Killing monsters in the area may leave traces of corruption. When enough of this corruption is accumulated close together, it can coalesce to form an Amalgamation of Corruption, a special monster type unique to coalesced corruption.
__TOC__
## Mechanics
Corrupted areas are more likely to have modifiers. These modifiers are removed if the corruption encounter is removed from a map, such as through failing a map.

Defeating Amalgamations of Corruption has a chance to spawn stronger and higher rarity monsters. Each map can spawn monsters from one of three specific factions.

### Corrupted Nexus
{{keyword infobox|CorruptedNexus}}
Several maps with Coalesced Corruption will surround a map indicated as a Corrupted Nexus. The Corrupted Nexus will always contain a unique Amalgamation of Corruption that appears after killing the map boss. In order to access a Corrupted Nexus, a waystone with at least 4 modifiers must be used.

Completing the Corrupted Nexus map will cause all nearby maps with Coalesced Corruption to become cleansed maps instead, causing different monsters to appear.

Upon completing your first Corrupted Nexus, it will unlock the Doryani's Science Atlas specialisation. The first three skill point for Doryani's Science are acquired by completing Corrupted Nexuses. A guaranteed Corrupted Nexus will spawn to the southeast of the Ziggurat Encampment.

## Related unique items
{{Drop enabled unique item table
|where=  items.drop_text LIKE "%Corrupted Nexus%"
|large=1
|stat=1
|orderBy=items.drop_level, items.name
|drop_text = 1
}}

## Amalgamations of Corruption
* {{c|unique|The Skittermind}}
* Demon Beast
* Demon Ghast
* Demon Harpy
* Demon Herder
* Demon Imp
* {{c|unique|The Pale Angel}}
* Pale Angel
* Pale Cherubim
* Pale Seraphim
* Pale Servitor
* Pale Virtue
* {{c|unique|The Eater of Flesh}}
* Ravenous Bloodshaper
* Ravenous Brute
* Ravenous Digester
* Ravenous Homunculus
* Ravenous Macerator
* Ravenous Misshapen

## List of corruption area modifiers
{{Modifier table
|q_tables=mod_spawn_weights
|q_join=mods._pageID=mod_spawn_weights._pageID
|q_where = mods.domain=6 AND mods.id LIKE "%EndgameCorruption%"
|stat_text=1
}}

* Area contains Obelisks of Corruption: Obelisks of Corruption activate once a player gets close enough, granting a 10 second buff that grants chance for enemies to explode on kill, dealing 10% of maximum life as Physical Damage.
* Amalgamations of Corruption become more difficult and rewarding each time Corruption Coalesces: Corruption monster gain increased Item Rarity (IIR) and 100% increased Toughness per portal merge

## Related atlas passive skills
The following atlas passive skills are related to corruption areas:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND (passive_skills.stat_text LIKE "%corruption%" OR passive_skill_stats.id LIKE "%corrupted_nexus%")
  AND passive_skills.id NOT LIKE "%AtlasBossNotable%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Unidentified Corrupted Waystones can now be used to access a Corrupted Nexus.
}}
{{Version history table row|0.2.0g|
* Reduced the number of Corrupted Nexus' you need to complete your Atlas Passive Tree. Each Corrupted Nexus now grants 5 skill points allowing you to complete this task much faster.
* Increased the visibility of Corrupted Nexus' so that you can see them from further away.
}}
{{Version history table row|0.2.0|
* Areas of Corruption on the Atlas now have a central Corrupted Nexus that is the source of the affliction. In the areas leading to the Nexus, Corruption will spill out from slain enemies and amalgamate into powerful monsters.
* Upon reaching the Nexus you will begin the task of cleansing the source of Corruption. Complete this task and receive Crystalline Shards that you can use to obtain Atlas Passive Skill points.
* A Boss for each faction has been added, these appear in the Corrupted Nexus.
* Additional Corruption Monster factions have also been introduced.
* Corruption Monsters have had their visuals and animations improved, and their skills have been rebalanced.
* Corruption areas no longer implicitly have +1 to Area Level but now are much more likely to have modifiers, and the modifiers can be more powerful. Some new Corruption modifiers have also been added.
* Cleansing a Nexus will cause surrounding Maps to become Cleansed Maps which have their own set of Monsters and rewards, including the newly introduced Fracturing Orb.
* In order to open a Corrupted Nexus Map, the Waystone placed in the Map Device will need to have at least 4 modifiers.
* The modifier that spawned an Obelisk of Corruption now spawns multiple Obelisks.{{Undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## Trivia
Coalesced Corruption, as a game mechanic, functions similarly to Beyond in Path of Exile.

{{Navbox Endgame}}
{{sister|poewiki=Beyond demon}}
