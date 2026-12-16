# Strongbox
source: https://www.poe2wiki.net/wiki/Strongbox
last_edit: 2026-09-21T01:35:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with unconfirmed statements, Encounters, Loot containers

{{Keyword infobox|Strongbox}}

Strongboxes are an encounter found in both the campaign and endgame. Strongboxes are a type of chest that can have modifiers. These chests may be crafted upon with currency items. When a strongbox is opened, a dark mist will flow out of them and summon packs of monsters. Once all the monsters are slain, the chest will open and drop its rewards. 

__TOC__

## Mechanics
Strongboxes can have most currency items applied to them to alter its modifiers. The modifiers on a strongbox will add or improve the items it drops or empower monsters within.

Rare Strongboxes can have up to 3 prefixes and suffixes by default. They can have up to 4 prefixes and suffixes after certain Atlas passives have been allocated. In addition, some strongbox modifiers can only be rolled after certain Atlas passives have been allocated.

Corrupting a strongbox with a Vaal Orb results in all items dropped by the strongbox being Corrupted, if possible. It has no effect on strongbox affixes.

Certain mechanics may allow a strongbox to be openable again. To do so, the player must hold the left click button down on the strongbox.

Azmerian wisps are able to possess strongboxes once Living Metal is allocated. All monsters summoned by the strongbox will receive the Spirit-influenced the buffs from the wisps.

The loot from strongboxes is not affected by rarity modifiers from your gear, though they are affected by strongbox-specific modifiers. Strongboxes innately gain 50% more item quantity and rarity starting from Act 4{{confirm}}, and 100% more in endgame.

## Types of strongboxes
{| class="wikitable"
|-
! Type !! Items contained
|-
| Strongbox || a mix of items
|-
| Arcane Strongbox || Foci, Sceptres, Staves, Wands
|-
| Armourer's Strongbox || Armour (equipment)
|-
| Blacksmith's Strongbox || Martial weapons
|-
| Cartographer's Strongbox || Precursor tablet, Maps
|-
| Large Strongbox || a mix of items with a higher quantity than a normal strongbox
|-
| Ornate Strongbox || 
|-
| Researcher's Strongbox || Currency items
|-
| Jeweller's Strongbox || Rings, Amulets, Jewels
|}

### Abyss strongboxes
These strongboxes have a chance to replace an Abyssal Trove while Ghastly Relics is allocated.

{| class="wikitable"
|-
! Type !! Items contained
|-
| Abyssal Arsenal Strongbox	|| weapon items and jawbone preserved bones
|-
| Abyssal Armoury Strongbox || armour items and rib preserved bones
|-
| Abyssal Coffer Strongbox || currency
|-
| Abyssal Cache Strongbox || a mix of items
|-
| Abyssal Trove Strongbox || a mix of items
|}

## Unique strongboxes
{{for|the lineage support gem named Ixchel's Torment|Ixchel's Torment}}

{| class="wikitable"
|-
! Name !! Modifiers !! Flavour text !! Image !! Notes
|-
| {{c|unique|Ixchel's Torment}}
Blacksmith's Strongbox || Guarded by (30-40) packs of Monsters

Guarded by abberations of Chaos
Contains an additional Unique Item, Corrupted with 

{{c|corrupted|Corrupted}} || {{c|unique|His Trials will end when Time does...
and then, they will begin again.}} ||  || Contains monsters from Trial of Chaos.
The random mod can be one of the following corruption outcomes:
* ...with an Enchantment
* ...with unpredictable mod ranges
* ...with an additional Socket
|-
| {{c|unique|Ogham's Legacy}}
Large Strongbox || Revives the fallen monster (3-6) times
Fallen monster gains an additional modifier each time it revives
Contains no other Items || {{c|unique|The cycle of vengeance never ends... even in death.}} ||  || The monster corpse found on the strongbox will revive multiple times.
Proccing chance for strongbox to be reopenable allows the monster to gain even more modifiers.

|-
| {{c|unique|The Rain Festival Beetle}}
Jeweller's Strongbox || Drops (5-7) additional Jewels
(50-100)% more Rarity of Contained Items || {{c|unique|During the first rain of each year, rich and poor alike
chased the Beetle through the flooding streets of Keth,
and its bounty was shared equally by all.}} ||  || Clicking the strongbox will turn it into a monster called The Rain Festival Beetle that runs away from the player. Defeating it will drop items that would be contained in the strongbox, including 5-7 basic jewels.
|-
| {{c|unique|Ventor's Contraption}}
Researcher's Strongbox || Can be reopened 4 times
Gold cost increased by 950% to 1050% each time opened
Costs 200 Gold to open
Drops items from Ventor's Trove || {{c|unique|Prospero smiles upon you, fair traveller.
Step close, take a chance, and try fortune's fare!}} ||  || Clicking the strongbox spends your current Gold to roll a random currency reward which can range from Scroll of Wisdom to stacks of currency to high level uncut gems, global lineage support gems, and Perfect Jeweller's Orb, or certain unique items with #% increased Rarity of Items found. The rewards appear to be fully random and do not improve with each roll.
|-
| {{c|unique|Legacy of the Order}}
Strongbox ||  Contains an additional Twilight Reliquary Key || {{c|unique|His Trials will end when Time does...
and then, they will begin again.}}{{sic}} ||  || Has a chance to replace unique strongboxes while Stolen Relics from Jado's Spycraft is active
|}

## Strongbox modifiers
### Prefix
{{Query spawnable modifiers
|where= mods.domain = 5
  AND mods.generation_type = 1
  AND mod_spawn_weights.value > 0
  AND mods.stat_text != ""
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Suffix
{{Query spawnable modifiers
|where= mods.domain = 5
  AND mods.generation_type = 2
  AND mod_spawn_weights.value > 0
  AND mods.stat_text != ""
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

## Related atlas passive skills
The following atlas passive skills are related to strongboxes:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.stat_text_raw LIKE "%Strongbox%"
}}

## Related items
{{Drop enabled base item table
|where = items.description LIKE "%strongbox%"
|large=1
|description=1
|drop_text=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.5|rel=before|
* The Rain Festival Beetle now once again has Drops 5-7 additional Jewels (from 3-5) and 50-100% more Rarity of Contained Items (from 100-150%).{{undocumented}}
}}
{{Version history table row|0.5.1|
* Keywords on Strongbox world labels are no longer interactable until you hold the Advanced Description bind (default Alt).
}}
{{Version history table row|0.5.0|
* Lowered the base chances for Essences, Azmeri Spirits, Shrines, Strongboxes, Summoning Circles and Rogue Exiles appearing in Maps somewhat due to the much larger increase now available on the Atlas Tree.
* The "Contains Identified Items" modifier on Strongboxes can no longer roll.
* The additional Chest level modifier on Strongboxes is now +1 (from +1-2)
* Prefix modifiers on Strongboxes that use skills, such as "Casts Chaos Barrages" now additionally have 10-20% more Rarity of Contained Items.
* Added two new Prefix modifiers to Strongboxes: 40-60% increased Rarity of Items Dropped from Strongbox Monsters and 40-60% more Rarity of Contained Items. 15-30% increased Effectiveness of Strongbox Monsters and 20-30% more Quantity of Contained Items.
}}
{{Version history table row|0.3.0|
* Unique Strongboxes now have their own unique minimap icons.
* Added a Minimap icon to The Rain Festival Beetle monster (from the Unique Strongbox).
}}
{{Version history table row|0.2.1|
* The Lightning Storms Strongbox modifier now causes fewer lightning bolts, and its lightning bolts have improved visuals effects.
}}
{{Version history table row|0.2.0h|
* Added quick-use Currency buttons to Strongboxes and monsters imprisoned in Essences. These buttons will only be visible if you have the currency items in your inventory.
}}
{{Version history table row|0.2.0g|
* Strongboxes have increased Item Quantity and Item Rarity, guarantee a Rare item as well as getting a further +50% more Item Quantity and Item Rarity in Cruel, and +100% more in Endgame.
* Researcher's Strongboxes will now have a much higher chance to drop Rare currency instead of Magic currency.
* Reduced the variance in the number of items Strongboxes dropped. They should more consistently drop a good number of items.
* Fixed a bug where Strongboxes with the "of Singularity" modifier would sometimes fail to drop an Unique item.
}}
{{Version history table row|0.2.0e|
* Strongboxes now pause Delirium fog when they are opened, in addition to the pause they already had on completion.
}}
{{Version history table row|0.2.0d|
* The Rain Festival Beetle now has Drops 3-5 additional Jewels (from 5-7) and 100-150% more Rarity of Contained Items (from 50-100%).{{Undocumented}}
}}
{{Version history table row|0.2.0|
* Introduced 4 Unique Strongboxes - special chests with unique encounters.
* Strongboxes now spawn slightly more packs of Monsters in Maps.
* Strongboxes can now appear in certain Act 1 areas.
* (Hotfix 4) Monsters spawned from Strongboxes can no longer be Spectred.
}}
{{Version history table row|0.1.1c|
* Added Minimap Icons for Strongboxes.
}}
{{Version history table row|0.1.1|
* A number of Maps now have 50% more chance to contain Strongboxes.
* Maps that are only exclusively found in Biomes containing Citadels now have 50% more chance to contain Essences, Strongboxes and Shrines.
* Strongboxes have been adjusted to spawn waves of enemies over a much shorter period of time.
* The Strongbox fog effect now fades away once all the waves of enemies have been spawned.
* Significantly increased the chance to encounter Research Strongboxes.
* Added a visual effect to distinguish which Monsters have been spawned by a Strongbox.
* The Volcanic Crag, Lightning Storms, Ice Spikes and Chaos Barrage Strongbox modifiers have all been adjusted to activate after a delay.
* Fixed a bug where strongboxes could fail to generate any monsters.
}}
{{Version history table row|0.1.0f|
* Fixed a bug where Rare monsters could pause Delirium mist for an extended period of time, even before touching the Mirror of Delirium. This could result in opening a mirror and having no monsters spawn, or the mist not expanding fully. In addition, Delirium mist is now paused for 10 seconds when opening a Strongbox (previously 5). Note that unrelated to Delirium Mist, further changes to Strongboxes will be made in an upcoming patch to make them less terrible.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{Reflist}}

{{Navbox Endgame}}
{{sister|poewiki}}
