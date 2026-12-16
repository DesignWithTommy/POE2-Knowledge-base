# From Nothing
source: https://www.poe2wiki.net/wiki/From_Nothing
last_edit: 2026-12-12T08:03:54Z
categories: Derived items, Ritual, Unique jewels

{{Item
|rarity_id                               = unique
|name                                    = From Nothing
|class_id                                = Jewel
|base_item                               = Diamond
|explicit1                               = JewelUniqueAllocateDisconnectedPassivesAroundKeystone
|explicit1_text                               = Passives in Radius of  can be Allocated without being connected to your tree
|flavour_text                            = They clawed their way up from the agonising depths of nonexistence,
breathing deep with joy the exquisite light of meaning.
|jewel_limit                             = 1
|drop_text                               = Drops from The King in the Mists at the Crux of Nothingness.
|is_drop_restricted                      = true
|is_corrupted                            = True
|release_version                         = 0.1.0
}}

From Nothing is a unique Diamond.

## Mechanics
This jewel allows passive skills within the radius of a specified keystone to be allocated without being connected to other points in the tree. The keystone itself cannot be allocated this way.

{{Item acquisition}}

## List of keystones
{{Passive skill table
|q_where =  passive_skills.is_keystone = TRUE
  AND passive_skills.id NOT LIKE "%atlas%"
  AND passive_skills.int_id != 0
  AND passive_skills.name NOT LIKE "%Chimeral Blood%"
}}

## Trivia
This item has nearly identical effects as Impossible Escape from Path of Exile.

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Can now roll Primal Hunger, Scarred Faith, and Wildsurge Incantation.{{Undocumented}}
* Can no longer roll Walker of the Wilds.{{Undocumented}}
}}
{{Version history table row|0.3.0|
* Can now roll Blackflame Covenant, Hollow Palm Technique, Ritual Cadence, and Walker of the Wilds.{{Undocumented}}
* Can no longer roll Acrobatics.{{Undocumented}}
}}
{{Version history table row|0.2.0|
* All Bosses that are affected by Difficulty and Simulacrum can now drop all of their specific unique items at any Difficulty, however rare uniques are even rarer at lower difficulties. This also applies to the drop chances for Reliquary keys from this content.
* Can now roll Crimson Assault and Trusted Kinship.{{Undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Ritual}}
{{Navbox Unique Items}}
