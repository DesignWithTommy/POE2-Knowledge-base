# Undying Hate
source: https://www.poe2wiki.net/wiki/Undying_Hate
last_edit: 2026-12-12T08:07:55Z
categories: Abyss, Derived items, Items with improper modifiers, Pages with broken skill links, Unique jewels

{{Item
|rarity_id                               = unique
|name                                    = Undying Hate
|class_id                                = Jewel
|base_item                               = Timeless Jewel
|help_text                               = Place into an allocated Jewel Socket on the Passive Skill Tree. Right click to remove from the Socket.
Can be Desecrated 4 Times.
Desecration makes the item unstable.
|explicit1                               = Glorifying the defilement of (79-30977) souls in tribute to Ulaman / Passives in radius are Conquered by the Abyssals / Desecration makes this item unstable / Historic
|explicit1_text                               = Glorifying the defilement of (79-30977) souls in tribute to (Amanamu-Ulaman-Kurgal-Tecrod-Kulemak)
|explicit2_text                               = Passives in radius are Conquered by the Abyssals
|explicit3_text                               = Desecration makes this item Unstable
|explicit4_text                               = Historic
|explicit5_text                               =  (Hidden)
|flavour_text                            = They believed themselves driven by necessity,
but that desperation made them monstrous.
|jewel_limit                             = 1 Historic
|drop_text                               = Drops from Vessel of Kulemak.
|is_drop_restricted                      = true
|release_version                         = 0.3.0
}}
{{keyword infobox|UnstableDesecration}}

Undying Hate is a unique Timeless Jewel.

__TOC__

## Mechanics
Undying Hate transforms all small and notable passives in radius to new ones.

Transformed passive skills are randomized based on the item's seed number and name. The seed determines what the notable passives in radius will transform into, and the name determines what keystone passives in radius will transform into. Using a Divine Orb will randomize both the seed and name.

* Characters are limited to 1 Historic jewel. All unique Timeless Jewel have the Historic mod.
* Conquered: Transformed passive skills cannot be further modified by other radius jewels.

Passives are affected the following way:

* Attribute passives gain +3 to Tribute on top of their original attributes.
* Small passives are transformed to "Tribute". Each small passive in radius grants +5 to Tribute instead of their original bonuses, which grants no inherent effects, but allows scaling of bonuses from notables. 
* Notable modifiers are transformed to random new notables that grant bonuses based on your total Tribute value instead of their original bonuses.
* Keystones are transformed into a keystone corresponding to the named Abyssal Lich (Glorifying the defilement of # souls in tribute to ).

Desecration makes this item Unstable: Undying Hate has no Desecrated modifiers by default, but it is also possible to add up to 4 Desecrated modifiers to this item using Preserved Cranium. However, doing so will increase the chance for the item to be destroyed when using a Preserved Cranium, based on the current number of Desecrated mods on the item. The Desecrated modifiers roll from a custom list listed below, including the transformation of one notable in the jewel's radius to a specific Desecrated notable. This is displayed in the form  One Conquered Notable Passive Skill becomes . The first Desecrated modifier always adds a stat to attribute passives, the second adds a stat to small passives, and the last two Desecrated modifiers can transform notables into Desecrated notables.

{| class="wikitable"
! Desecration Attempt !! Success Rate !! Cumulative Success Chance
|-
| 1 || 100% || 100%
|-
| 2 || 73% || 73%
|-
| 3 || 45% || 33%
|-
| 4 || 31% || 10%
|}

{{Mbox|text= Estimated from a sample size of 288 in version 0.3.1. }}

{{Item acquisition}}

## List of passive skills
### Keystones
The following variants of Undying Hate will transform any Keystones within the radius into the following new Keystones:

{| class="wikitable"
! Variant
! Mod
! Keystone
! Modifiers
|-
| Amanamu
| Glorifying the defilement of # souls in tribute to Amanamu
| {{psl|Sacrifice of Flesh|format=tablerow}}
|-
| Ulaman
| Glorifying the defilement of # souls in tribute to Ulaman
| {{psl|Sacrifice of Sight|format=tablerow}}
|-
| Kurgal
| Glorifying the defilement of # souls in tribute to Kurgal
| {{psl|Sacrifice of Mind|format=tablerow}}
|-
| Tecrod
| Glorifying the defilement of # souls in tribute to Tecrod
| {{psl|Sacrifice of Blood|format=tablerow}}
|-
| Kulemak
| Glorifying the defilement of # souls in tribute to Kulemak
| {{psl|Sacrifice of Loyalty|format=tablerow}}
|}

### Regular notables
These notables roll randomly.

{{Passive skill table
|q_where= passive_skills.id LIKE "%abyss%"
 AND passive_skills.is_atlas_passive = false AND passive_skills.is_notable = true
 AND passive_skills.id NOT LIKE "%keystone%"
 AND passive_skills.id LIKE "abyss_notable%"
|stat_text=1
}}

### Desecrated notables
These notables only appear if named on a Desecrated modifier (One Conquered Notable Passive Skill becomes ).

{{Passive skill table
|q_where= passive_skills.id LIKE "%abyss%"
 AND passive_skills.is_atlas_passive = false AND passive_skills.is_notable = true
 AND passive_skills.id NOT LIKE "%keystone%"
 AND passive_skills.id LIKE "AbyssJewelHistoricOverride%"
|stat_text=1
}}

## Desecrated modifiers
Preserved Cranium can be used to add a Desecrated modifier to Undying Hate up to four times, with a chance to destroy the jewel per desecrated modifier already present. Three types of desecrated modifiers can appear and they will always be revealed in this order: 
#Attribute Passive Skill modifier 
#Small Passive Skill modifier
#Notable Passive Skill modifier
#Notable Passive Skill modifier

### Desecrated Attribute Passive Skill modifiers
The first desecrated modifier revealed will be one of the following:
{{Query spawnable modifiers
|where=
  mods.tags HOLDS "historic_abyss_jewel_1"
  AND mod_spawn_weights.value > 0
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Desecrated Small Passive Skill modifiers
The second desecrated modifier revealed will be one of the following:
{{Query spawnable modifiers
|where=
  mods.tags HOLDS "historic_abyss_jewel_2"
  AND mod_spawn_weights.value > 0
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Desecrated Notable Passive Skill modifiers
The third and fourth desecrated modifiers revealed will read: One Conquered Notable Passive Skill becomes . These replace one notable within the jewel's radius with the stated desecrated notable.

See above for a list of possible notables.

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The effect Radius of all Jewels that modify Passives in a radius has been lowered by 30%. This includes Unique items, and existing items will be affected by this change.
}}
{{Version history table row|0.5.0|
* The Unsavored Feast Timeless Jewel Notable no longer grants 20% Instant Leech if you have at least 200 tribute. It now grants Leech Life 35% faster if you have at least 100 Tribute (previously 25%).
}}
{{Version history table row|0.4.0|
* The Sacrifice of Blood Keystone granted by the Undying Hate Unique now grants Regenerate 1 Life per second per 16 Life spent in the past 4 seconds (previously 1 Life per second per 8 Life spent in the past 8 seconds). Now has 20% more Life Cost of Skills (previously 50%).
* The Grand Tribute notable from the Heart of the Well {{sic}} Unique Jewel now has Remnants can be collected from 80% further away if you have at least 100 Tribute (previously 50%).
}}
{{Version history table row|0.3.1|
* Undying Hate now has a keyworded description for Unstable Desecration, clarifying that Preserved Cranium currency items have an increasing chance to destroy the item.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Abyss}}
{{Navbox Unique Items}}
