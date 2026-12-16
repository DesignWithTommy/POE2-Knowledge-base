# Controlled Metamorphosis
source: https://www.poe2wiki.net/wiki/Controlled_Metamorphosis
last_edit: 2025-12-20T14:43:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Breach, Derived items, Unique items with legacy variants, Unique jewels

{{Item
|rarity_id                               = unique
|name                                    = Controlled Metamorphosis
|class_id                                = Jewel
|base_item                               = Diamond
|explicit1                               = Only affects Passives in Massive Ring
|explicit1_text                               = Only affects Passives in (Very Small-Massive) Ring
|explicit2                               = Passives in Radius can be Allocated without being connected to your tree
|explicit3                               = -(20-5)% to all Elemental Resistances
|flavour_text                            = Our world was dying, but we chose to survive.
We broke free from the chains within.
|drop_text                               = Drops from Xesht, We That Are One.
|is_drop_restricted                      = true
|release_version                         = 0.1.0
|extra_stat1_id                          = local_jewel_effect_base_radius
|extra_stat1_value                       = 0
|jewel_limit                             = 1
}}

Controlled Metamorphosis is a unique Diamond.

## Mechanics
Only affects Passives in (Very Small-Massive) Ring: This modifier rolls as a range of 1-8:

* 1: Very Small
* 2: Small
* 3: Medium-Small
* 4: Medium
* 5: Medium-Large
* 6: Large
* 7: Large-Very Large
* 8: Massive

If corrupted to a value outside of this range (9+), the ring size modifier will disappear, and does not create a ring in the passive tree.{{bug}}

{{Item acquisition}}

## Legacy variants
Controlled Metamorphosis has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|0.4.0
|explicit=
* Only affects Passives in (Very Small-Massive) Ring
* Passives in Radius can be Allocated without being connected to your tree
* -(20-5)% to all Elemental Resistances
* -(23-3)% to Chaos Resistance 
}}
{{Legacy variant table end}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Controlled Metamorphosis no longer has "-23--3% To Chaos Resistance" This does not affect existing items.
}}
{{Version history table row|0.2.0|
* All Bosses that are affected by Difficulty and Simulacrum can now drop all of their specific unique items at any Difficulty, however rare uniques are even rarer at lower difficulties. This also applies to the drop chances for Reliquary keys from this content.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Breach}}
{{Navbox Unique Items}}
