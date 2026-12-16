# Heroic Tragedy
source: https://www.poe2wiki.net/wiki/Heroic_Tragedy
last_edit: 2026-12-12T08:08:00Z
categories: Derived items, Expedition, Items with improper modifiers, Unique items with legacy variants, Unique jewels

{{Item
|rarity_id                               = unique
|name                                    = Heroic Tragedy
|class_id                                = Jewel
|base_item                               = Timeless Jewel
|explicit1                               = Remembrancing (100-8000) songworthy deeds by the line of Olroth / Passives in radius are Conquered by the Kalguur / Historic
|explicit1_text                               = Remembering (100-8000) songworthy deeds by the line of (Vorana-Medved-Olroth)
|explicit2_text                               = Passives in radius are Conquered by the Kalguur
|explicit3_text                               = Historic
|flavour_text                            = They believed themselves courageous and selfless,
but that bravery became the doom at their door.
|jewel_limit                             = 1 Historic
|drop_text                               = Drops from Olroth, Origin of the Fall.
|is_drop_restricted                      = true
|release_version                         = 0.1.0
}}

Heroic Tragedy is a unique Timeless Jewel.

__TOC__

## Mechanics
Heroic Tragedy transforms all notable passives in radius to new ones.

Transformed passive skills are randomized based on the item's seed number and name. The seed determines what the notable passives in radius will transform into, and the name determines what keystone passives in radius will transform into. Using a Divine Orb will randomize both the seed and name.

* Characters are limited to 1 Historic jewel. All unique Timeless Jewel have the Historic mod.
* Conquered: Transformed passive skills cannot be further modified by other radius jewels.

### List of passive skills
#### Keystones
The following variants of Heroic Tragedy will transform any Keystones within the radius into the following new Keystones:

{| class="wikitable"
! Variant
! Mod
! Keystone
! Modifier
|-
| Medved
| Remembering # songworthy deeds by the line of Medved
| {{psl|Circular Teachings|format=tablerow}}
|-
| Olroth
| Remembering # songworthy deeds by the line of Olroth
| {{psl|Knightly Tenets|format=tablerow}}
|-
| Vorana
| Remembering # songworthy deeds by the line of Vorana
| {{psl|Black Scythe Training|format=tablerow}}
|}

### Notables
{{Passive skill table
|q_where= passive_skills.id LIKE "%kalguur%"
 AND passive_skills.id NOT LIKE "%keystone%"
|stat_text=1
}}

{{Item acquisition}}

## Legacy variants
Heroic Tragedy has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|0.2.0
|explicit=
* Remembering (100-8000) songworthy deeds by the line of (Vorana-Medved-Olroth)
* Passives in radius are Conquered by the Kalguur
* Historic
}}
{{Legacy variant table end}}

Copies of Heroic Tragedy obtained before Version 0.2.0 used the incorrect keystone names, although the keystones' effects and leader name matches the current version. The names on the mod on these versions give the following keystones:
* Medved - Knightly Tenets - DEX increases Armour instead of Accuracy
* Olroth - Black Scythe Training - INT increases Evasion instead of Mana
* Vorana - Circular Teachings - STR increases Evasion instead of Life

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The effect Radius of all Jewels that modify Passives in a radius has been lowered by 30%. This includes Unique items, and existing items will be affected by this change.
}}
{{Version history table row|0.2.0|
* Corrected the wording on the Black Scythe Training, Circular Teachings and Knightly Tenets Timeless Jewel Keystones so they no longer incorrectly imply the alternate bonuses they grant are inherent bonuses of those attributes.
* The name and text of the Keystones from Heroic Tragedy Timeless Jewels now correctly match up with the relevant Expedition leader. Keystones Conquered by Olroth are now called "Knightly Tenets", Keystones Conquered by Medved are now called "Circular Teachings", and Keystones Conquered by Vorana are now called "Black Scythe Training". This change does not apply to existing items.
** As a result of this change, the keystones now grant the stats they were originally intended to.{{Undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Expedition}}
{{Navbox Unique Items}}
{{sister|poewiki}}
