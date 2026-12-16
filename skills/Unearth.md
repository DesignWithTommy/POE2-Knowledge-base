# Unearth
source: https://www.poe2wiki.net/wiki/Unearth
last_edit: 2026-10-03T00:10:11Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Duration skill gems, Intelligence skill gems, Item tables without results, Minion skill gems, Pages with broken item links, Physical skill gems, Repeatable skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Unearth
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemUnearth
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, Minion, AoE, Physical, Duration, Repeatable
|gem_tier                                = 1
|skill_id                                = UnearthPlayer
|gem_description                         = Raise spikes of bone from the earth in front of you, damaging enemies. The bones of Corpses and dead Reviving Minions in the area are ripped out and reassembled into short-lived Bone Construct Minions that fight for you. Larger Corpses create more than one Bone Construct.
|active_skill_name                       = Unearth
|cast_time                               = 0.95
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.25-5) seconds to Bone Construct duration
Minions have (2.5-50)% increased Movement Speed
|quality_type1_stat1_id                  = base_skill_effect_duration
|quality_type1_stat1_value               = 250000
|quality_type1_stat2_id                  = minion_movement_speed_+%
|quality_type1_stat2_value               = 2500
|static_critical_strike_chance           = 15
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = bone_cone_angle
|static_stat1_value                      = 40
|static_stat2_id                         = can_perform_skill_while_moving
|static_stat2_value                      = 1
|static_stat3_id                         = is_area_damage
|static_stat3_value                      = 1
|static_stat4_id                         = movement_speed_+%_final_while_performing_action
|static_stat4_value                      = -70
|static_stat5_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat5_value                      = 160
|static_stat6_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat6_value                      = 50
|static_stat7_id                         = unearth_base_cone_speed_multiplier
|static_stat7_value                      = 50
|static_stat8_id                         = active_skill_base_area_of_effect_radius
|static_stat8_value                      = 60
|static_stat9_id                         = base_skill_effect_duration
|static_stat9_value                      = 15000
|static_stat10_id                        = quality_display_base_skill_effect_duration_is_gem
|static_stat10_value                     = 1
|static_stat11_id                        = skill_specific_stat_description_mode
|static_stat11_value                     = 1
|stat_text                               = Deals (4-117) to (6-176) Physical Damage
Limit (8-20) Bone Constructs
Cone length is 6 metres
Bone Construct duration is 15 seconds
Reviving Minions can only create
 one Bone Construct per death
|level1                                  = 1
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 7
|level1_stat_text                        = Deals 4 to 6 Physical Damage
Limit 8 Bone Constructs
|level1_stat1_id                         = minion_aggro_radius_+%
|level1_stat1_value                      = 305
|level1_stat2_id                         = spell_minimum_base_physical_damage
|level1_stat2_value                      = 4
|level1_stat3_id                         = spell_maximum_base_physical_damage
|level1_stat3_value                      = 6
|level1_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level1_stat4_value                      = 8
|level2                                  = 2
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 8
|level2_stat_text                        = Deals 5 to 8 Physical Damage
Limit 8 Bone Constructs
|level2_stat1_id                         = minion_aggro_radius_+%
|level2_stat1_value                      = 310
|level2_stat2_id                         = spell_minimum_base_physical_damage
|level2_stat2_value                      = 5
|level2_stat3_id                         = spell_maximum_base_physical_damage
|level2_stat3_value                      = 8
|level2_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level2_stat4_value                      = 8
|level3                                  = 3
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 10
|level3_stat_text                        = Deals 7 to 11 Physical Damage
Limit 8 Bone Constructs
|level3_stat1_id                         = minion_aggro_radius_+%
|level3_stat1_value                      = 315
|level3_stat2_id                         = spell_minimum_base_physical_damage
|level3_stat2_value                      = 7
|level3_stat3_id                         = spell_maximum_base_physical_damage
|level3_stat3_value                      = 11
|level3_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level3_stat4_value                      = 8
|level4                                  = 4
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 12
|level4_stat_text                        = Deals 9 to 14 Physical Damage
Limit 10 Bone Constructs
|level4_stat1_id                         = minion_aggro_radius_+%
|level4_stat1_value                      = 320
|level4_stat2_id                         = spell_minimum_base_physical_damage
|level4_stat2_value                      = 9
|level4_stat3_id                         = spell_maximum_base_physical_damage
|level4_stat3_value                      = 14
|level4_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level4_stat4_value                      = 10
|level5                                  = 5
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 13
|level5_stat_text                        = Deals 12 to 18 Physical Damage
Limit 10 Bone Constructs
|level5_stat1_id                         = minion_aggro_radius_+%
|level5_stat1_value                      = 325
|level5_stat2_id                         = spell_minimum_base_physical_damage
|level5_stat2_value                      = 12
|level5_stat3_id                         = spell_maximum_base_physical_damage
|level5_stat3_value                      = 18
|level5_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level5_stat4_value                      = 10
|level6                                  = 6
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 15
|level6_stat_text                        = Deals 14 to 22 Physical Damage
Limit 10 Bone Constructs
|level6_stat1_id                         = minion_aggro_radius_+%
|level6_stat1_value                      = 330
|level6_stat2_id                         = spell_minimum_base_physical_damage
|level6_stat2_value                      = 14
|level6_stat3_id                         = spell_maximum_base_physical_damage
|level6_stat3_value                      = 22
|level6_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level6_stat4_value                      = 10
|level7                                  = 7
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 18
|level7_stat_text                        = Deals 18 to 26 Physical Damage
Limit 12 Bone Constructs
|level7_stat1_id                         = minion_aggro_radius_+%
|level7_stat1_value                      = 335
|level7_stat2_id                         = spell_minimum_base_physical_damage
|level7_stat2_value                      = 18
|level7_stat3_id                         = spell_maximum_base_physical_damage
|level7_stat3_value                      = 26
|level7_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level7_stat4_value                      = 12
|level8                                  = 8
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 20
|level8_stat_text                        = Deals 21 to 31 Physical Damage
Limit 12 Bone Constructs
|level8_stat1_id                         = minion_aggro_radius_+%
|level8_stat1_value                      = 340
|level8_stat2_id                         = spell_minimum_base_physical_damage
|level8_stat2_value                      = 21
|level8_stat3_id                         = spell_maximum_base_physical_damage
|level8_stat3_value                      = 31
|level8_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level8_stat4_value                      = 12
|level9                                  = 9
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 23
|level9_stat_text                        = Deals 25 to 37 Physical Damage
Limit 12 Bone Constructs
|level9_stat1_id                         = minion_aggro_radius_+%
|level9_stat1_value                      = 345
|level9_stat2_id                         = spell_minimum_base_physical_damage
|level9_stat2_value                      = 25
|level9_stat3_id                         = spell_maximum_base_physical_damage
|level9_stat3_value                      = 37
|level9_stat4_id                         = base_number_of_skeletal_constructs_allowed
|level9_stat4_value                      = 12
|level10                                 = 10
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 26
|level10_stat_text                       = Deals 29 to 44 Physical Damage
Limit 14 Bone Constructs
|level10_stat1_id                        = minion_aggro_radius_+%
|level10_stat1_value                     = 350
|level10_stat2_id                        = spell_minimum_base_physical_damage
|level10_stat2_value                     = 29
|level10_stat3_id                        = spell_maximum_base_physical_damage
|level10_stat3_value                     = 44
|level10_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level10_stat4_value                     = 14
|level11                                 = 11
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 29
|level11_stat_text                       = Deals 34 to 51 Physical Damage
Limit 14 Bone Constructs
|level11_stat1_id                        = minion_aggro_radius_+%
|level11_stat1_value                     = 355
|level11_stat2_id                        = spell_minimum_base_physical_damage
|level11_stat2_value                     = 34
|level11_stat3_id                        = spell_maximum_base_physical_damage
|level11_stat3_value                     = 51
|level11_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level11_stat4_value                     = 14
|level12                                 = 12
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 33
|level12_stat_text                       = Deals 40 to 59 Physical Damage
Limit 14 Bone Constructs
|level12_stat1_id                        = minion_aggro_radius_+%
|level12_stat1_value                     = 360
|level12_stat2_id                        = spell_minimum_base_physical_damage
|level12_stat2_value                     = 40
|level12_stat3_id                        = spell_maximum_base_physical_damage
|level12_stat3_value                     = 59
|level12_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level12_stat4_value                     = 14
|level13                                 = 13
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 37
|level13_stat_text                       = Deals 46 to 69 Physical Damage
Limit 16 Bone Constructs
|level13_stat1_id                        = minion_aggro_radius_+%
|level13_stat1_value                     = 365
|level13_stat2_id                        = spell_minimum_base_physical_damage
|level13_stat2_value                     = 46
|level13_stat3_id                        = spell_maximum_base_physical_damage
|level13_stat3_value                     = 69
|level13_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level13_stat4_value                     = 16
|level14                                 = 14
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 41
|level14_stat_text                       = Deals 53 to 79 Physical Damage
Limit 16 Bone Constructs
|level14_stat1_id                        = minion_aggro_radius_+%
|level14_stat1_value                     = 370
|level14_stat2_id                        = spell_minimum_base_physical_damage
|level14_stat2_value                     = 53
|level14_stat3_id                        = spell_maximum_base_physical_damage
|level14_stat3_value                     = 79
|level14_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level14_stat4_value                     = 16
|level15                                 = 15
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 46
|level15_stat_text                       = Deals 60 to 91 Physical Damage
Limit 16 Bone Constructs
|level15_stat1_id                        = minion_aggro_radius_+%
|level15_stat1_value                     = 375
|level15_stat2_id                        = spell_minimum_base_physical_damage
|level15_stat2_value                     = 60
|level15_stat3_id                        = spell_maximum_base_physical_damage
|level15_stat3_value                     = 91
|level15_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level15_stat4_value                     = 16
|level16                                 = 16
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 51
|level16_stat_text                       = Deals 69 to 104 Physical Damage
Limit 18 Bone Constructs
|level16_stat1_id                        = minion_aggro_radius_+%
|level16_stat1_value                     = 380
|level16_stat2_id                        = spell_minimum_base_physical_damage
|level16_stat2_value                     = 69
|level16_stat3_id                        = spell_maximum_base_physical_damage
|level16_stat3_value                     = 104
|level16_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level16_stat4_value                     = 18
|level17                                 = 17
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 56
|level17_stat_text                       = Deals 79 to 119 Physical Damage
Limit 18 Bone Constructs
|level17_stat1_id                        = minion_aggro_radius_+%
|level17_stat1_value                     = 385
|level17_stat2_id                        = spell_minimum_base_physical_damage
|level17_stat2_value                     = 79
|level17_stat3_id                        = spell_maximum_base_physical_damage
|level17_stat3_value                     = 119
|level17_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level17_stat4_value                     = 18
|level18                                 = 18
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 62
|level18_stat_text                       = Deals 90 to 135 Physical Damage
Limit 18 Bone Constructs
|level18_stat1_id                        = minion_aggro_radius_+%
|level18_stat1_value                     = 390
|level18_stat2_id                        = spell_minimum_base_physical_damage
|level18_stat2_value                     = 90
|level18_stat3_id                        = spell_maximum_base_physical_damage
|level18_stat3_value                     = 135
|level18_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level18_stat4_value                     = 18
|level19                                 = 19
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 69
|level19_stat_text                       = Deals 103 to 154 Physical Damage
Limit 20 Bone Constructs
|level19_stat1_id                        = minion_aggro_radius_+%
|level19_stat1_value                     = 395
|level19_stat2_id                        = spell_minimum_base_physical_damage
|level19_stat2_value                     = 103
|level19_stat3_id                        = spell_maximum_base_physical_damage
|level19_stat3_value                     = 154
|level19_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level19_stat4_value                     = 20
|level20                                 = 20
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 76
|level20_stat_text                       = Deals 117 to 176 Physical Damage
Limit 20 Bone Constructs
|level20_stat1_id                        = minion_aggro_radius_+%
|level20_stat1_value                     = 400
|level20_stat2_id                        = spell_minimum_base_physical_damage
|level20_stat2_value                     = 117
|level20_stat3_id                        = spell_maximum_base_physical_damage
|level20_stat3_value                     = 176
|level20_stat4_id                        = base_number_of_skeletal_constructs_allowed
|level20_stat4_value                     = 20
|skill_icon                              = Unearth
|release_version                         = 0.1.0
}}

Unearth is an AoE spell skill that sends out a wave of bone spikes that deal physical damage in a cone in front of the caster. Killing enemies or hitting corpses with Unearth summons temporary Bone Construct minions under the caster's command.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Physical
Damage
  |c1_header          = Deals x to y Physical Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Physical Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
|c2_abbr              = Bone
Constructs
  |c2_header          = Limit x Bone Constructs
  |c2_pattern_extract = Limit (%d+) Bone Constructs
  |c2_pattern_value   = %d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Brutality I
|t1_2 = Minion Pact I
|t1_3 = Prolonged Duration I
|t2_1 = Armour Break I
|t2_2 = Brutality II
|t2_3 = Minion Instability
|t3_1 = Corpse Conservation
|t3_2 = Feeding Frenzy I
|t3_3 = Prolonged Duration II
|t4_1 = Culling Strike I
|t4_2 = Feeding Frenzy II
|t4_3 = Minion Pact II
|t5_1 = Brutality III
|t5_2 = Heft
|t5_3 = Physical Mastery
}}

{{Item acquisition}}

In addition, the Witch can acquire an Unearth gem at the start of the game in The Riverbank. 

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. Generally speaking, spells that do not have damage number changes called out below will have near-identical base damage at low levels, roughly 5% more damage at gem level 20, and roughly 20% more damage at gem level 30.
* Unearth: Can now be used on dead Skeletal Reviving Minions, once per death, to create a Bone Construct. Bone Constructs created by Unearth now have a dash attack they can use to close the distance to an enemy. Quality now also increases Bone Construct movement speed. The description has been updated to indicate that larger Corpses can create more than one Bone Construct.
* Removed "Barrageable" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Unearth's Bone Construct duration is now 15 seconds (previously 12 seconds). Quality now provides +0-5 seconds to Bone Construct duration (previously +0-4).
}}
{{Version history table row|0.1.0e|
* Increased the damage growth per level on Unearth (non-Minion component), Bonestorm, Bone Cage, Bone Blast (Wand Skill) and Power Siphon (Wand Skill). Results in approximately 50% more damage at Gem Level 25.
* Fixed a bug where Unearth didn't work with the Sacrifice Spirit Gem.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
