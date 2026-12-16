# Corrupting Cry II
source: https://www.poe2wiki.net/wiki/Corrupting_Cry_II
last_edit: 2026-12-09T16:08:29Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Duration support gems, Physical support gems, Strength support gems, Warcry support gems

{{Item
|rarity_id                               = normal
|name                                    = Corrupting Cry II
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemCorruptingCryTwo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Warcry, Physical, Duration
|gem_tier                                = 5
|skill_id                                = SupportCorruptingCryPlayerTwo
|support_gem_category                    = Corrupting Cry
|gem_description                         = Supports Warcries, Triggering Corrupted Cry to inflict Corrupted Blood on enemies in their area of effect.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_corrupting_cry_corrupted_blood_base_physical_damage_per_minute_as_%_of_strength
|static_stat1_value                      = 1500
|static_stat2_id                         = support_corrupting_cry_corrupted_blood_duration_ms
|static_stat2_value                      = 5000
|static_stat3_id                         = support_corrupting_cry_warcry_applies_x_stacks_of_corrupted_blood
|static_stat3_value                      = 1
|stat_text                               = 
{{c|gem|Support}}
Supported Skills Trigger Corrupted Cry for each enemy in range
{{c|gem|Corrupted Cry}}
{{c|gemproperty|Level:}} {{c|value|This skill will copy the Level of the Gem it is Socketed in}}
{{c|gemproperty|Cost:}} {{c|value|0 Mana}}
{{c|gemdesc|Covers the target in Corrupted Blood which damages them.}}
Corrupted Blood duration is 5 seconds.
Corrupted Blood deals {{c|value|(5.9-287)}} Physical damage per second
|level1                                  = True
|inventory_icon                          = Corrupting Cry I
|release_version                         = 0.3.0
}}

Corrupting Cry II is a support gem. It supports warcries causing them to inflict Corrupted Blood on enemies in their area of effect.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Has been reworked to function with the new Corrupted Blood mechanics.
* It now Inflicts 21-1033 Corrupted Blood (scaling with parent gem level).
* It now also has Inflicts 50% more Corrupted Blood on Unique enemies.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.5.0|
* Corrupting Cry I, Corrupting Cry II: No longer causes the supported skill to inflict Corrupted Blood, but instead it triggers a skill which inflicts Corrupted Blood, scaled by the level of the gem it is socketed into.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
