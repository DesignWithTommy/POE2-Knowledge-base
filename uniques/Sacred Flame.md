# Sacred Flame
source: https://www.poe2wiki.net/wiki/Sacred_Flame
last_edit: 2026-12-11T22:36:42Z
categories: Derived items, Items with improper modifiers, Unique items with legacy variants, Unique sceptres

{{Item
|rarity_id                               = unique
|name                                    = Sacred Flame
|class_id                                = Sceptre
|base_item_page                          = Shrine Sceptre (Fire)
|inherent_skill1_id                      = PurityOfFirePlayer
|inherent_skill1_min_level               = 18
|required_level                          = 55
|required_strength                       = 17
|required_intelligence                   = 38
|explicit1                               = Gain (40-60)% of Damage as Extra Fire Damage
|explicit2                               = Allies in your Presence Gain (20-30)% of Damage as Extra Fire Damage
|explicit3                               = Allies in your Presence Regenerate (2-3)% of their Maximum Life per second
|explicit4                               = Enemies in your Presence Resist Elemental Damage based on their Lowest Resistance
|explicit5_text                               = 50% reduced Spirit
|flavour_text                            = Fire destroys, but fire also purifies.
Life always springs anew.
|drop_text                               = Drops from The Arbiter of Ash.
|is_drop_restricted                      = true
|release_version                         = 0.1.0
}}

Sacred Flame is a unique page=Shrine Sceptre (Fire). The required level and attributes depend on the level of granted skill.

## Mechanics
Enemies in your Presence Resist Elemental Damage based on their Lowest Resistance: All fire, cold, and lightning damage received by enemies is resisted by the enemy's lowest value between fire, cold, or lightning resistance, regardless of the specific elemental damage type received. This includes damage over time. Chaos resistance is not factored, and this does not apply to physical or chaos damage.

Lowest resistance is factored after all reductions or increases to resistances including exposure. It does not factor in penetration; this applies after the lowest resistance is chosen. Penetration only applies if it matches the damage type of the resistance being used.

This does not mean a skill deals the damage type of the resistance being used; for example, page=Spark being resisted against Fire Resistance will not cause Spark to scale with fire damage modifiers or increased fire damage taken.

Foil versions from The Arbiter's Reliquary Key drop with ilvl 65 and Level 14 Purity of Fire, requiring Level 58, 32 strength and 80 Intelligence.

{{Item acquisition}}

## Gallery
Sacred Flame.png

## Legacy variants
Sacred Flame has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|1.0.0|
|implicit=
* Grants Skill: Level (18-20) Purity of Fire
|explicit=
* Gain (40-60)% of Damage as Extra Fire Damage
* Allies in your Presence Gain (20-30)% of Damage as Extra Fire Damage
* Allies in your Presence Regenerate (2-3)% of their Maximum Life per second
* Enemies in your Presence Resist Elemental Damage based on their Lowest Resistance
}}
{{Legacy variant table end}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has 50% reduced Spirit. Existing items are not affected by this change.
}}
{{Version history table row|0.5.4|
* Unique Items that grant Skills now use the lowest level of the Skill that you meet the requirements of when equipped, scaling up to the maximum described level on the item as you meet the Skill requirements. As an example, the Lifesprig Unique Wand that grants Level 20 Mana Drain is now able to be equipped at level 1, which will grant level 1 Mana Drain.
* As a result of the above change, some Uniques have had a level requirement added:
* The Sacred Flame Unique Sceptre now has a level requirement of 55.
}}
{{Version history table row|0.3.0|
* Unique Items that grant Skills now use the lowest level of the Skill that you meet the requirements of when equipped, scaling up to the maximum described level on the item as you meet the Skill requirements. As an example, the Lifesprig Unique Wand that grants Level 20 Mana Drain is now able to be equipped at level 1, which will grant level 1 Mana Drain.
* As a result of the above change, some Uniques have had a level requirement added:
* The Sacred Flame Unique Sceptre now has a level requirement of 55.
}}
{{Version history table row|0.3.0|
* Items with inherent Skills can now rarely drop with Skill levels up to level 20 in high-tier Maps.
}}
{{Version history table row|0.2.0|
* All Bosses that are affected by Difficulty and Simulacrum can now drop all of their specific unique items at any Difficulty, however rare uniques are even rarer at lower difficulties. This also applies to the drop chances for Reliquary keys from this content.
* Fixed a bug where the Sacred Flame Unique Sceptre applied its "Enemies in your Presence Resist Elemental Damage based on their Lowest Resistance" aura to the player instead of enemies.
}}
{{Version history table row|0.1.0e|
* Fixed a bug where the Arbiter of Ash area level wasn't being increased with difficulty.{{efn|name=Legacy}}
** 
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## Notes
{{Notelist|notes=
{{efn|name=Legacy|The Level 18 Purity of Fire version of this item became legacy in Version 0.1.0e because it was fixed to only be available at item level 84 (Level 19 Purity of Fire) instead of 82 (Level 18 Purity of Fire) related to the bug fix. Legacy versions required level 78, 54 strength and 138 intelligence. This is no longer the case as a result of Sacred Flame now being able to drop at any Difficulty as of version 0.2.0.}}
}}

{{Navbox Unique Items}}
