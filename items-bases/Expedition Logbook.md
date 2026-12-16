# Expedition Logbook
source: https://www.poe2wiki.net/wiki/Expedition_Logbook
last_edit: 2026-09-21T01:27:20Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Expedition, Expedition logbooks, Item classes, Items with improper modifiers

{{Item
|rarity_id                               = normal
|name                                    = Expedition Logbook
|class_id                                = ExpeditionLogbook
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 78
|tags                                    = expedition_logbook, expedition_logbook
|metadata_id                             = Art/2DItems/Currency/Expedition2/ExpeditionLogbook5
|implicit1_text                          = Reveals an Ocean Biome on the Atlas
|help_text                               = Consumed via the Atlas at a Logbook Expedition node. Shift click to unstack. 
|drop_text                               = Can drop from Kalguuran Expedition monsters. Guaranteed drop from Styrn, Fallen Knight of Aldur.
|is_drop_restricted                      = true
|release_version                         = 0.1.0
}}
{{for|the lore|Environmental lore}}
An Expedition Logbook is an item that can be used on the Atlas to reveal an area of maps in the ocean.

## Mechanics
At the ocean to the southeast of the Ziggurat Encampment, starting from Ruins of Kingsmarch, an Expedition Logbook in your inventory can be consumed by clicking a button at the edges of the ocean, revealing an area containing multiple islands. You must have completed a map near the edge to be able to reveal the area. At least one revealed zone will be a Grand Expedition, hinted at by an Island Rumour, and regular maps in the revealed area may have the Ocean biome, with a guaranteed Expedition encounter and special interactions with the Expedition Atlas Passive Tree.

In addition, Grand Expeditions found when using a Logbook specifically in non-Runes of Aldur leagues can also sometimes randomly roll the following modifiers:

* Verisium Remnants have at least 5 Rune slots
* Verisium Remnants have at least 6 Rune slots
* Verisium Remnants have at least 7 Rune slots
* Verisium Remnants have at least 8 Rune slots
* A Verisium Remnant in Area will have at least 7 Rune slots
* A Verisium Remnant in Area will have at least 8 Rune slots
* A Verisium Remnant in Area will have at least 9 Rune slots
* Verisium Remnants in Area are rolled 1 times, keeping the rarest outcome (The number of Runes is rolled twice and the higher outcome is kept)

In Runes of Aldur league, these modifiers can only be rolled when using an Aldur's Saga.

### Island Rumours
Before revealing the area, it will display up to three Rumors that indicate what zones will be found. Each rumour corresponds to a unique map, a Grand Expedition map, or a map containing a special boss.
Up to three island rumours can be displayed. For areas with fewer than three displayed rumours, only expeditions of the rumoured types can appear. For areas with 3 or more rumours, only three will be displayed at a time, however the order of displayed rumours can be changed by activating Saga items in inventory. This does not change the list of rumours, but allows players to see more of the list. It is possible for a rumoured zone to appear multiple times in the revealed area.

### Sagas
Sagas are a type of Omen used exclusively with logbooks. Activating a saga will highlight it in your inventory. Active sagas will be consumed when an area is revealed, either through using a logbook or activating the Precursor Tower in Exhumed Ruins.

## Rumours
{| class="wikitable"
|-
! Rumour
! Map
! Mechanic
|-
| End of the circle...
| Sprawling Jungle
| Medved, the Fallen Seer
|-
| The last to fall...
| Mournful Cliffside
| Vorana, Last to Fall
|-
| Stardrinker...
| Secluded Temple
| Uhtred, the Stardrinker
|-
| Origin of the fall...
| Obscure Island
| Olroth, Origin of the Fall
|-
| Almost paradise.
| Untainted Paradise
| Unique map
|-
| Reflective waters...
| The Fractured Lake
| Unique map
|-
| A good fellow...
| Moment of Zen
| Unique map
|-
| All that glitters...
| Castaway
| Unique map
|-
| Crazed Chieftain...
| The Jade Isles
| Anomaly Map Boss
|-
| Fallen stars...
| Moor of Fallen Skies
| 10-rune remnant
|-
| Somethin' fishy...
| Barren Atoll
| Strongboxes
|-
| Nothin' to drink...
| Stagnant Basin
| Oil derricks (large explosions)
|-
| Unknown ruins...
| Exhumed Ruins
| Precursor tower (reveals neaby maps as if using a logbook)
|-
| It's dry at least...
| Sloughed Gully
| Areas containing multiple "Woodman's Locker" chests
|-
| Endless cliffs
| Craggy Peninsula
| Rogue exiles
|-
| Warm but risky...
| Grazed Prairie
| Azmerian wisps
|-
| Bleak and awful...
| Bleached Shoals
| Gold
|-
| Wild roaming free...
| Lush Isle
| Coalesced Corruption, increased experience
|-
| Cold as ice...
| Frigid Bluffs
| Vaal remnants apply legacy expedition buffs and rewards to monsters in the detonation chain
|-
| Sulphite!
| Scorched Cay
| Hidden boss can be released to eat unearthed sulphite deposits
|}

## Related omens
These omens can be used alongside an Expedition Logbook:
{{Drop enabled base item table
|where = items.class_id = "omen" AND items.name LIKE "%Saga%"
|large=1
|description=1
}}

## Quest logbooks
These logbooks are acquired from the Expedition questline and are guaranteed to contain an Expedition boss.
{{Item table
|where = items.class_id = "QuestItem" AND items.name LIKE "%Logbook%"
|stat=1
|level=1
}}

{{item acquisition}}

Note: Logbooks cannot drop from Grand Expeditions; they only from regular Kalguuran Expedition encounters.

## Version history
{{Version history table header}}
{{Version history table row|0.5.2|
* Every section of the Ocean revealed by an Expedition Logbook is now guaranteed to contain at least one Grand Expedition.
}}
{{Version history table row|0.5.0|
* The Logbook mechanic has been changed into an Ocean Exploring mechanic. Using logbooks now unveils a section of the ocean with a variety of islands to explore.
* Many new underground areas have been added that can be uncovered during expeditions.
* Many new islands have been added with new Grand Expeditions (previously known as logbooks).
* Medved, Vorana and Uhtred join Olroth as the 4 Faction Leaders available to fight on new Islands that you can discover in the Ocean.
}}
{{Version history table row|0.4.0d|
* Added an info popup when hovering the button to run Logbooks to make it clear you must first select a destination area.
}}
{{Version history table row|0.3.0|
* Olroth, Origin of the Fall no longer spawns in Logbooks.
* The Detailed Records Expedition Notable Passive Skill now provides +1 to Level of Expedition Logbooks found in your Maps, and Expedition Logbooks found in your Maps always have 4 Implicit Modifiers (previously 3). It no longer provides 30% increased Quantity of Logbooks dropped by Runic Monsters in your Maps.
}}
{{Version history table row|0.2.1|
* The base radius of explosives in Logbooks has been increased by 25%. Regular map encounters are unchanged.
* The frequency of Special Remnants in each Expedition Logbook area have been more than doubled.
* The amount of Remnants in Expedition Logbooks has been slightly increased.
* Special destructibles in Expedition Logbook areas (such as the Crates of Gold in Barren Atoll) now spawn more frequently.
* Expedition Logbook areas spawn more monsters and a slightly higher proportion of rare monsters
* Many chests found in Expedition Logbook areas are now guaranteed to drop a rare item.
* Ezomyte Remnants in the Barren Atoll Expedition Logbook area drop larger amounts of Runes.
* Crates of Gold in the Barren Atoll Expedition Logbook area drop significantly more gold.
* Barren Atoll Expedition Logbook areas now have a much larger quantity and variety of buried Strongboxes, and these Strongboxes now have minimap icons.
* Replaced the functionality of Expedition Remnants unique to the Frigid Bluffs Expedition Logbook area.
* Added a new type of Expedition Remnant that can appear in Lush Isle Expedition Logbook areas.
* The minimap icon for Expedition Remnants that are specific to each type of Logbook now have their own unique icon.
* Various points of interest in Expedition Logbooks now have their own minimap icon.
}}
{{Version history table row|0.2.0h|
* Added an outline to the labels on Expedition Chests, Precursor Tablets, and Expedition Logbooks.
}}
{{Version history table row|0.2.0|
* All Bosses that are affected by Difficulty and Simulacrum can now drop all of their specific unique items at any Difficulty, however rare uniques are even rarer at lower difficulties. This also applies to the drop chances for Reliquary keys from this content.
* Pinnacle boss content now takes roughly half the amount of time to unlock compared to before. In addition, Pinnacle bosses have been made much easier at Difficulty 0 as well. It's our intention to allow you to face Difficulty 0 of this content much earlier in your endgame progression while still preserving the difficulty of Difficulty 4.
* Players no longer lose experience from dying in Simulacrum, The Twisted Domain, Olroth's arena inside Logbooks, the Crux of Nothingness, or The Burning Monolith. Players also no longer gain experience from killing monsters in these areas.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## Trivia
Going deep enough into the ocean territories in the Atlas, there is a chance to find the island of Oriath on the Atlas. The island is inaccessible and contains a single area called "The Chained Beast" in the Oriath biome.

## References
{{reflist}}

{{Navbox Expedition}}
{{Navbox Items}}

{{Sister|poewiki}}
