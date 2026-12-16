# Precursor tablet
source: https://www.poe2wiki.net/wiki/Precursor_tablet
last_edit: 2026-12-08T19:18:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Atlas, Item classes, Tablets

{{keyword infobox|Tablet}}
Precursor tablets (or just Tablets) are items that add additional map mechanic encounters to maps. They can be placed in the Map Device along with the waystone to add its effect to the opened map. Tablets have a limited number of uses before they are consumed, indicated on its implicit modifier.

## Mechanics
The number of tablets you can use for a map depends on the number of affixes on the waystone: 1 with 1-2 waystone modifiers, 2 with 3-5 waystone modifiers, and 3 with 6+ waystone modifiers. Tablets cannot be used in map areas that have already been opened or in unique maps. A fourth tablet can be used in City maps if Industrial Improvements has been allocated.

Multiple copies of the same type of tablet can be used, which will increase the number of times the encounter will appear on the map or increase the size or density of the encounter for ones that can only spawn once. The exact effects depend on the mechanic.

Each unused tablet slot (empty or locked slots) adds a chance for other encounters that can be added with tablets to appear on the map. This means that with all tablet slots filled and active, other encounter mechanics that can be added with tablets will not spawn. Irradiated and Overseer Tablets count as a wild card (unfilled) for encounter spawns.

By default, tablets can normally drop as normal, magic, or unique rarity, and cannot be upgraded into a rare item. The Atlas passive skills Reverse Transcription and Partial Translation will unlock the ability to upgrade a tablet into rare rarity (e.g. via a Regal Orb) and increase its maximum explicit modifier limit by one; rare tablets can have up to a maximum of 4 modifiers with both passives. 

Tablets cannot be corrupted using a Vaal Orb, but can be using an Ancient Infuser.

Encounter-specific tablets can only drop in map zones.

## List of tablets
{{main|List of tablets}}
There are {{Drop enabled base item count|where=items.class_id="TowerAugmentation"}} tablet base types that can drop.
{{:List of tablets}}

## List of unique tablets
{{main|List of unique tablets}}
There are {{Drop enabled unique item count|where=items.class_id="TowerAugmentation"}} unique tablets that can drop.
{{:List of unique tablets}}

## List of tablet modifiers
### Prefix
{{Query spawnable modifiers
|where= mods.domain = 34
  AND mods.generation_type = 1
  AND mod_spawn_weights.value > 0
  AND mods.stat_text != ""
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Suffix
{{Query spawnable modifiers
|where= mods.domain = 34
  AND mods.generation_type = 2
  AND mod_spawn_weights.value > 0
  AND mods.stat_text != ""
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

## Related atlas passive skills
The following atlas passive skills are related to tablets:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.is_starting_node = false
  AND passive_skill_stats.id LIKE "%tablet%"
  AND passive_skills.id NOT LIKE "%AtlasGeneric%"
  AND passive_skills.id NOT IN ("AtlasTabletNotable2", "AtlasBossNotable14", "AtlasRitualNotable9")
}}

## Version history
Using the Forgemaster's Bench to 3-to-1 legacy Tablets with higher number of uses than the current number will result in a tablet with the current variant's number of uses (10 or 5 for non-unique/unique tablets respectively).

{{Version history table header}}
{{Version history table row|0.5.0|
* Tablets of the same type may now be used together to increase the amount of the league content that is spawned. The specifics of this are different for each content type. In some cases adding multiple tablets will increase the size of a single encounter, while in other cases it will increase the number of encounters spawned.
* Each empty tablet slot now contributes to the amount of random non-tablet spawned league content in the area. This means that if all tablets slots are full, you will only see the league content from the tablets you are using. The intent of this change is to make sure that you do not need to complete the atlas trees for leagues you do not intend to run.
* You can now use Orb of Chance on Tablets.
* Tablets can no longer be used on maps that cannot have extra content (such as Unique Maps).
* League-specific Tablets no longer drop from non-Map areas, such as Simulacrum, Abyssal Depths or the Twisted Domain.
* Adjusted the values of general Precursor Tablet Modfiiers to be similar to the same type bonuses granted by Waystone Modifiers. Also reduced the roll variance of these Modifiers.
* Temple Tablet has been added to the game.
* The ability to upgrade tablets to Rare is now unlocked via certain Atlas passive points.
}}
{{Version history table row|0.4.0b|
* Increased the chance for Tablets to drop.
}}
{{Version history table row|0.4.0|
* Abyss has been added to the core game. You can find Abyss encounters in specific campaign areas, starting in Act 2. Abyss encounters have been added to the Endgame, as well as Abyss Tablets and related modifiers.
* To unlock the ability to craft a tablet beyond 2 modifiers you need to have defeated the Arbiter of Ash.
* Arbiter of Ash no longer drops a rare corrupted Tablet.
* All Tablet modifiers that would roll on the generic "Irradiated Tablet" can now roll on all tablet basetypes.
* The following Tablet modifiers have been disabled:
** "Plundering" granting "4 to 10% increased Quantity of Items found in Map".
** "of the Pursuit" granting "Delirious Monsters Killed in Map provide 10 to 30% increased Reward Progress".
** "of Envy" granting "Delirium Encounters in affected Map have 8 to 24% chance to generate an additional Reward".
* Added new Tablet modifiers:
** "Challenger's" which grants "7 to 11% increased Effectiveness of Monsters in your Maps".
** "of Contest" which grants "Unique Monsters in your Maps have 1 additional Rare Modifier".
* Re-enabled the following modifier:
** "of Undertaking" which grants "Map has 1 to 2 additional random Modifiers".
* The following Tablet modifiers have been buffed:
** "Collector's" now grants "18 to 30% increased Rarity of Items found in Map" (previously 10 to 30%).
** "Breeding" now grants "6 to 10% increased Pack Size in Map" (previously 4 to 10%).
** "Teeming" now grants "Map has 50 to 70% increased Magic Monsters" (previously 25 to 70%).
** "Brimming" now grants "Map has 25 to 40% increased number of Rare Monsters" (previously 15 to 40%).
** "Bountiful" now grants "25 to 40% increased Gold found in Map" (previously 15 to 40%).
** "Elevated" now grants "10 to 20% increased Experience gain in Map" (previously 5 to 20%).
** "Treasurer's" now grants "Map contains 2 to 3 additional Rare Chests" (previously 1 to 3).
** "of the Cartographer" now grants "30 to 50% increased Quantity of Waystones found in Map" (previously 20 to 50%).
** "of the Nemesis" now grants "Rare Monsters in Map have a 50 to 80% chance to have an additional Modifier" (previously 30 to 80%).
** "of Shrines" now grants "Map has 70 to 100% increased chance to contain Shrines" (previously 50 to 100%).
** "of Strongboxes" now grants "Map has 70 to 100% increased chance to contain Strongboxes" (previously 50 to 100%).
** "of the Essence" now grants "Map has 70 to 100% increased chance to contain Essences" (previously 50 to 100%).
** "of Spirits" now grants "Map has 70 to 100% increased chance to contain Azmeri Spirits" (previously 50 to 100%).
** "of the Exile" now grants "Map has 35 to 50% increased chance to contain Rogue Exiles" (previously 25 to 50%).
** "of the Summoning" now grants "Map has 35 to 50% increased chance to contain a Summoning Circle" (previously 25 to 50%).
** "of the Horde" now grants Breaches in Map spawn 40 to 70% increased Magic Monsters" (previously 25 to 70%).
** "of the Invasion" now grants Breaches in Map have 5 to 10% increased Monster density" (previously 4 to 10%).
** "of the Domain" now grants "15 to 30% increased Quantity of Breach Splinters dropped by Breach Monsters in Map" (previously 10 to 30%).
** "of Rupturing" now grants "Map has 6 to 10% chance to contain three additional Breaches" (previously 4 to 10%).
** "of Fissuring" now grants "Map has 15 to 30% chance to contain an additional Breach" (previously 10 to 30%).
** "of Verisium" now grants "15 to 30% increased quantity of Expedition Artifacts dropped by Monsters in Map" (previously 10 to 30%).
** "of the Detonator" now grants "15 to 30% increased Expedition Explosive Placement Range in Map" (previously 10 to 30%).
** "of the Demolition" now grants "15 to 30% increased Expedition Explosive Radius in Map" (previously 10 to 30%).
** "of Knowledge" now grants "15 to 30% increased Quantity of Expedition Logbooks dropped by Runic Monsters" (previously 10 to 30%).
** "of Ancient Fiends" now grants "25 to 40% increased number of Rare Expedition Monsters in Map" (previously 15 to 40%).
** "of Relics" now grants "12 to 18% increased Effect of Expedition Remnants in Map" (previously 6 to 18%).
** "of Runes" now grants "Map contains 15 to 30% increased number of Runic Monster Markers" (previously 10 to 30%).
** "of the Simulacrum" now grants "15 to 30% increased Stack size of Simulacrum Splinters found in Map" (previously 10 to 30%).
** "of Madness" now grants "Delirium in Map increases 15 to 30% faster with distance from the mirror" (previously 10 to 30%).
** "of Persecution" now grants "Delirium Monsters in Map have 15 to 30% increased Pack Size" (previously 10 to 30%).
** "of Mirrors" now grants "Delirium Fog in Map spawns 15 to 30% increased Fracturing Mirrors" (previously 10 to 30%).
** "of Freeze Time" now grants "Slaying Rare Monsters in Map pauses the Delirium Mirror Timer for 3 to 5 seconds" (previously 2 to 5).
** "of Phobia" now grants "Delirium Encounters in Map are 15 to 30% more likely to spawn Unique Bosses" (previously 10 to 30%).
** "of Sacrifice" now grants "Monsters Sacrificed at Ritual Altars in Map grant 18 to 30% increased Tribute" (previously 10 to 30%).
** "of the Appeal" now grants "Favours Deferred at Ritual Altars in Map reappear 25 to 40% sooner" (previously 15 to 40%).
** "of the Foundling" now grants "Revived Monsters from Ritual Altars in Map have 35 to 70% increased chance to be Magic" (previously 25 to 70%).
** "of the Cult" now grants "Revived Monsters from Ritual Altars in Map have 25 to 40% increased chance to be Rare" (previously 15 to 40%).
}}
{{Version history table row|0.3.1|
* You no longer need Towers to use Precursor Tablets, instead, Tablets can now be placed into the Map Device to add their bonuses directly to your Map.
* Tablets now have a fixed number of uses, as described by its Implicit Modifier.
* Each time you use a Tablet while running a Map, the number of remaining uses on the Tablet decreases. Once it reaches zero, the Tablet is destroyed.
* You can use up to 3 Tablets with each Map, but the number of slots available is based on how many modifiers the Map has. Running a Map with 6 Modifiers will enable all 3 of the Tablets slots on the Map Device.
* Tablets cannot be applied to areas that have already been attempted.
* Non-Unique Tablets now have 10 uses (previously 12 to 18), or in the case of the Overseer's Tablet it now has 10 uses (previously 2 to 4).
* As your tablets are now directly applied to your Maps, this means that you can now apply the content you desire to every single Map you run (assuming you have the tablet supply). However, the ceiling for the amount of content you can apply to a single Map has been lowered. Overall this results in a more streamlined and consistent experience, but in order to not have the ceiling come down too far, we’ve buffed the modifiers on Tablets:
** Bountiful: Now has a value of 15 to 40 (previously 10 to 15).
** Breeding: Now has a value of 4 to 10 (previously 3 to 7).
** Brimming: Now has a value of 15 to 40 (previously 10 to 15).
** Collector's: Now has a value of 10 to 30 (previously 7 to 10).
** Elevated: Now has a value of 5 to 20 (previously 5 to 10).
** Plundering: Now has a value of 4 to 10 (previously 3 to 70.
** Teeming: Now has a value of 25 to 70 (previously 15 to 25).
** Treasurer's: Now has a value of 1 to 3 (previously 1).
** of Ancient Fiends: Now has a value of 15 to 40 (previously 10 to 15).
** of Compartments: Now has a value of 1 to 2 (previously 1).
** of Conquering: Now has a value of 20 to 80 (previously 20 to 40).
** of Crystals: Now has a value of 1 to 2 (previously 1).
** of Envy: Now has a value of 8 to 24 (previously 3 to 8).
** of Eternity: Now has a value of 6 to 12 (previously 3 to 6).
** of Fissuring: Now has a value of 10 to 30 (previously 5 to 10).
** of Freeze Time: Now has a value of 2 to 5 (previously 2)).
** of Devotion: Now has a value of -30 to -20 (previously -15 to -10).
** of Hoards: Now has a value of 10 to 20 (previously 10 to 15).
** of Knowledge: Now has a value of 10 to 30 (previously 5 to 10).
** of Omens: Now has a value of 25 to 70 (previously 15 to 25).
** of Madness: Now has a value of 10 to 30 (previously 5 to 10).
** of Mirrors: Now has a value of 10 to 30 (previously 5 to 10).
** of Pathways: Now has a value of 10 to 30 (previously 5 to 10).
** of Persecution: Now has a value of 10 to 30 (previously 5 to 10).
** of Phobia: Now has a value of 10 to 30 (previously 5 to 10).
** of Prayers: Now has a value of 1 to 3 (previously 1).
** of Relics: Now has a value of 6 to 18 (previously 3 to 6).
** of Runes: Now has a value of 10 to 30 (previously 5 to 10).
** of Rupturing: Now has a value of 4 to 10 (previously 2 to 4).
** of Sacrifice: Now has a value of 10 to 30 (previously 5 to 10).
** of Spirits: Now has a value of 50 to 100 (previously 30 to 50).
** of Shrines: Now has a value of 50 to 100 (previously 30 to 50).
** of Strongboxes: Now has a value of 50 to 100 (previously 30 to 50).
** of Treasure: Now has a value of 20 to 60 (previously 15 to 20).
** of Undertaking: Now has a value of 1 to 2 (previously 1).
** of Verisium: Now has a value of 10 to 30 (previously 5 to 10).
** of Wisps: Now has a value of 1 to 2 (previously 1).
** of Worship: Now has a value of 1 to 2 (previously 1).
** of the Appeal: Now has a value of 15 to 40 (previously 10 to 15).
** of the Cartographer: Now has a value of 20 to 50 (previously 10 to 20).
** of the Commander: Now has a value of 1 to 2 (previously 1).
** of the Cult: Now has a value of 15 to 40 (previously 10 to 15).
** of the Demolition: Now has a value of 10 to 30 (previously 5 to 10).
** of the Detonator: Now has a value of 10 to 30 (previously 5 to 10).
** of the Dogma: Now has a value of -30 to -20 (previously -15 to -10).
** of the Domain: Now has a value of 10 to 30 (previously 5 to 10).
** of the Essence: Now has a value of 50 to 100 (previously 30 to 50).
** of the Exile: Now has a value of 25 to 50 (previously 15 to 25).
** of the Flash: Now has a value of 10 to 30 (previously 5 to 10).
** of the Foundling: Now has a value of 25 to 70 (previously 15 to 25).
** of the Hand: Now has a value of 1 to 3 (previously 1).
** of the Horde: Now has a value of 25 to 70 (previously 15 to 25).
** of the Invasion: Now has a value of 4 to 10 (previously 4 to 6).
** of the Occult: Now has a value of 300 to 600 (previously 100 to 300).
** of the Pursuit: Now has a value of 10 to 30 (previously 5 to 10).
** of the Simulacrum: Now has a value of 10 to 30 (previously 5 to 10).
** of the Writings: Now has a value of 1 to 2 (previously 1).
** of the Unending: Now has a value of -30 to -20 (previously -15 to -10).
* We've also added 7 new Tablet modifiers:
** Azmeri's: Area contains 1 additional Azmeri Spirit
** Crystallised: Area contains an additional Essence
** Exiled: Area is inhabited by 1 additional Rogue Exile
** Summoner's: Area contains an additional Summoning Circle
** of the Antiquarian: Area contains an additional Strongbox
** of the Devoted: Area contains an additional Shrine
** of the Summoning: Area has 25 to 50% increased chance to contain a Summoning Circle
}}
{{Version history table row|0.2.0h|
* Added an outline to the labels on Expedition Chests, Precursor Tablets, and Expedition Logbook.
}}
{{Version history table row|0.2.0|
* Tablets (except Overseer Tablets) inherently add twice as many mechanics to Towers. Using higher tier Waystones in Towers also now increases the number of mechanics applied by Tablets. By Tier 15 the bonus is double, allowing a single Tablet to now add four times as many things as before.
* The number of Maps affected by Tablets has been doubled on average, and also now scales based on Map Tier.
* Overseer Tablets now cause up to 2-4 Maps in Range to contain Bosses (previously 3-7).
* Added new modifiers relating to Azmerian Spirits and Rogue Exiles for Precursor Tablets.
* The Tablet modifier that causes Ritual Favours in your Maps to have 5-10% increased chance to be Omens now has values of 15-25%.
* The Overseer Tablet modifier that causes Map Boss to have a +10-20% chance to drop a Waystone of the current tier or higher now has values of +5-8%.
* Precursor Tablets suffixes that granted additional base chance for random extra content, now instead grant increased chance (this affects existing items).
* The Tablet modifier that provides increased Rarity of Items found in your Maps now has values of 10-15% (previously 10-20%).
* The Tablet modifier that provides increased Quantity of Items found in your Maps now has values of 3-7% (previously 3-8%).
* The Tablet modifier that provides increased Pack Size in your Maps now has values of 3-7% (previously 3-8%).
* The Tablet modifier that provides increased Gold found in your Maps now has values of 10-15% (previously 5-10%).
* Tablet modifiers that give Breaches in your Maps increased Monster Density now give 4-6% (previously 5-10%), while the modifier that also gives Breaches open faster now has values of 3-5% (previously 8-12%).
* The Tablet modifier for Rare Monsters having an additional Modifier can no longer roll.
}}
{{Version history table row|0.1.1|
* Added the new Overseer Tablet, a currency item which can be placed in completed Towers to add Map Bosses to valid Maps in radius. These tablets drop from Map Bosses, and can roll exclusive modifiers that affect Map Bosses.
}}
{{Version history table row|0.1.0f|
* Fixed a bug where many Precursor Tablet modifier descriptions did not display when hovering over Maps in radius of the completed Tower.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
