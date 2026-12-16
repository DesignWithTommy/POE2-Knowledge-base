# Earthquake
source: https://www.poe2wiki.net/wiki/Earthquake
last_edit: 2026-12-09T13:29:54Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Duration skill gems, Item tables without results, Melee skill gems, Pages with broken item links, Slam skill gems, Strength skill gems

{{Item
|rarity_id                               = normal
|name                                    = Earthquake
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemEarthquake
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 100
|gem_tags                                = Attack, AoE, Melee, Slam, Duration
|gem_tier                                = 1
|skill_id                                = EarthquakePlayer
|gem_description                         = Smash the ground, dealing damage in an area and leaving behind Jagged Ground that slows enemies. The Jagged Ground erupts in a powerful Aftershock after a duration. Cannot create Jagged Ground on top of an existing patch, or if you already have the maximum number of active patches.
|active_skill_name                       = Earthquake
|item_class_id_restriction               = One Hand Mace, Two Hand Mace
|equipment_requirement                   = One Hand Mace, Two Hand Mace
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.1-2) to Jagged Ground patch Limit
|quality_type1_breakpoints               = 10.0
|quality_type1_stat1_id                  = base_number_of_earthquakes_allowed
|quality_type1_stat1_value               = 100
|static_attack_speed_multiplier          = 75
|static_stat1_id                         = can_create_jagged_ground
|static_stat1_value                      = 1
|static_stat2_id                         = is_area_damage
|static_stat2_value                      = 1
|static_stat3_id                         = is_player_earthquake
|static_stat3_value                      = 1
|static_stat4_id                         = melee_conditional_step_distance
|static_stat4_value                      = 10
|static_stat5_id                         = jagged_ground_effect_+%
|static_stat5_value                      = 100
|static_stat6_id                         = active_skill_damage_+%_final_while_dual_wielding
|static_stat6_value                      = -30
|static_stat7_id                         = active_skill_base_area_of_effect_radius
|static_stat7_value                      = 18
|static_stat8_id                         = active_skill_base_tertiary_area_of_effect_radius
|static_stat8_value                      = 18
|static_stat9_id                         = skill_jagged_ground_base_duration_ms
|static_stat9_value                      = 4000
|stat_text                               = {{c|gem|Impact}}
100% increased Magnitude of Jagged Ground you create
While Dual Wielding, both weapons hit with 30% less damage
Impact radius is 1.8 metres
Jagged Ground radius is 1.8 metres
Limit (2-4) Jagged Ground patches
Jagged Ground duration is 4 seconds

{{c|gem|Aftershock}}
{{c|gemproperty|Attack Damage:}} {{c|value|(184–666)%}}
100% increased Magnitude of Jagged Ground you create
While Dual Wielding, both weapons hit with 30% less damage
Aftershock radius is (0.6–1.2) metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_cost_amounts                     = 8
|level1_damage_multiplier                = 40
|level1_stat_text                        = Limit 2 Jagged Ground patches
|level1_stat1_id                         = base_number_of_earthquakes_allowed
|level1_stat1_value                      = 2
|level1_stat2_id                         = quality_display_earthquake_is_gem
|level1_stat2_value                      = 1
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 9
|level2_cost_amounts                     = 9
|level2_damage_multiplier                = 44
|level2_stat_text                        = Limit 2 Jagged Ground patches
|level2_stat1_id                         = base_number_of_earthquakes_allowed
|level2_stat1_value                      = 2
|level2_stat2_id                         = quality_display_earthquake_is_gem
|level2_stat2_value                      = 1
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 14
|level3_cost_amounts                     = 11
|level3_damage_multiplier                = 48
|level3_stat_text                        = Limit 2 Jagged Ground patches
|level3_stat1_id                         = base_number_of_earthquakes_allowed
|level3_stat1_value                      = 2
|level3_stat2_id                         = quality_display_earthquake_is_gem
|level3_stat2_value                      = 1
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 21
|level4_cost_amounts                     = 12
|level4_damage_multiplier                = 53
|level4_stat_text                        = Limit 2 Jagged Ground patches
|level4_stat1_id                         = base_number_of_earthquakes_allowed
|level4_stat1_value                      = 2
|level4_stat2_id                         = quality_display_earthquake_is_gem
|level4_stat2_value                      = 1
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 28
|level5_cost_amounts                     = 14
|level5_damage_multiplier                = 57
|level5_stat_text                        = Limit 2 Jagged Ground patches
|level5_stat1_id                         = base_number_of_earthquakes_allowed
|level5_stat1_value                      = 2
|level5_stat2_id                         = quality_display_earthquake_is_gem
|level5_stat2_value                      = 1
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 35
|level6_cost_amounts                     = 16
|level6_damage_multiplier                = 61
|level6_stat_text                        = Limit 2 Jagged Ground patches
|level6_stat1_id                         = base_number_of_earthquakes_allowed
|level6_stat1_value                      = 2
|level6_stat2_id                         = quality_display_earthquake_is_gem
|level6_stat2_value                      = 1
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 41
|level7_cost_amounts                     = 17
|level7_damage_multiplier                = 66
|level7_stat_text                        = Limit 2 Jagged Ground patches
|level7_stat1_id                         = base_number_of_earthquakes_allowed
|level7_stat1_value                      = 2
|level7_stat2_id                         = quality_display_earthquake_is_gem
|level7_stat2_value                      = 1
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 48
|level8_cost_amounts                     = 19
|level8_damage_multiplier                = 69
|level8_stat_text                        = Limit 2 Jagged Ground patches
|level8_stat1_id                         = base_number_of_earthquakes_allowed
|level8_stat1_value                      = 2
|level8_stat2_id                         = quality_display_earthquake_is_gem
|level8_stat2_value                      = 1
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 57
|level9_cost_amounts                     = 22
|level9_damage_multiplier                = 73
|level9_stat_text                        = Limit 3 Jagged Ground patches
|level9_stat1_id                         = base_number_of_earthquakes_allowed
|level9_stat1_value                      = 3
|level9_stat2_id                         = quality_display_earthquake_is_gem
|level9_stat2_value                      = 1
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 65
|level10_cost_amounts                    = 24
|level10_damage_multiplier               = 77
|level10_stat_text                       = Limit 3 Jagged Ground patches
|level10_stat1_id                        = base_number_of_earthquakes_allowed
|level10_stat1_value                     = 3
|level10_stat2_id                        = quality_display_earthquake_is_gem
|level10_stat2_value                     = 1
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 74
|level11_cost_amounts                    = 26
|level11_damage_multiplier               = 80
|level11_stat_text                       = Limit 3 Jagged Ground patches
|level11_stat1_id                        = base_number_of_earthquakes_allowed
|level11_stat1_value                     = 3
|level11_stat2_id                        = quality_display_earthquake_is_gem
|level11_stat2_value                     = 1
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 82
|level12_cost_amounts                    = 29
|level12_damage_multiplier               = 84
|level12_stat_text                       = Limit 3 Jagged Ground patches
|level12_stat1_id                        = base_number_of_earthquakes_allowed
|level12_stat1_value                     = 3
|level12_stat2_id                        = quality_display_earthquake_is_gem
|level12_stat2_value                     = 1
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 92
|level13_cost_amounts                    = 32
|level13_damage_multiplier               = 89
|level13_stat_text                       = Limit 3 Jagged Ground patches
|level13_stat1_id                        = base_number_of_earthquakes_allowed
|level13_stat1_value                     = 3
|level13_stat2_id                        = quality_display_earthquake_is_gem
|level13_stat2_value                     = 1
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 103
|level14_cost_amounts                    = 34
|level14_damage_multiplier               = 93
|level14_stat_text                       = Limit 3 Jagged Ground patches
|level14_stat1_id                        = base_number_of_earthquakes_allowed
|level14_stat1_value                     = 3
|level14_stat2_id                        = quality_display_earthquake_is_gem
|level14_stat2_value                     = 1
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 113
|level15_cost_amounts                    = 38
|level15_damage_multiplier               = 98
|level15_stat_text                       = Limit 3 Jagged Ground patches
|level15_stat1_id                        = base_number_of_earthquakes_allowed
|level15_stat1_value                     = 3
|level15_stat2_id                        = quality_display_earthquake_is_gem
|level15_stat2_value                     = 1
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 116
|level16_cost_amounts                    = 41
|level16_damage_multiplier               = 103
|level16_stat_text                       = Limit 4 Jagged Ground patches
|level16_stat1_id                        = base_number_of_earthquakes_allowed
|level16_stat1_value                     = 4
|level16_stat2_id                        = quality_display_earthquake_is_gem
|level16_stat2_value                     = 1
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 126
|level17_cost_amounts                    = 44
|level17_damage_multiplier               = 108
|level17_stat_text                       = Limit 4 Jagged Ground patches
|level17_stat1_id                        = base_number_of_earthquakes_allowed
|level17_stat1_value                     = 4
|level17_stat2_id                        = quality_display_earthquake_is_gem
|level17_stat2_value                     = 1
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 137
|level18_cost_amounts                    = 48
|level18_damage_multiplier               = 113
|level18_stat_text                       = Limit 4 Jagged Ground patches
|level18_stat1_id                        = base_number_of_earthquakes_allowed
|level18_stat1_value                     = 4
|level18_stat2_id                        = quality_display_earthquake_is_gem
|level18_stat2_value                     = 1
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 147
|level19_cost_amounts                    = 52
|level19_damage_multiplier               = 119
|level19_stat_text                       = Limit 4 Jagged Ground patches
|level19_stat1_id                        = base_number_of_earthquakes_allowed
|level19_stat1_value                     = 4
|level19_stat2_id                        = quality_display_earthquake_is_gem
|level19_stat2_value                     = 1
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 157
|level20_cost_amounts                    = 56
|level20_damage_multiplier               = 125
|level20_stat_text                       = Limit 4 Jagged Ground patches
|level20_stat1_id                        = base_number_of_earthquakes_allowed
|level20_stat1_value                     = 4
|level20_stat2_id                        = quality_display_earthquake_is_gem
|level20_stat2_value                     = 1
|release_version                         = 0.1.0
}}

Earthquake is a mace slam skill that deals damage in an area and leaves jagged ground. Jagged ground created this way will release a powerful aftershock after a duration.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Limit
Jagged Ground
Patches
  |c1_header          = Limit x Jagged Ground patches
  |c1_pattern_extract = Limit (%d+) Jagged Ground patches
  |c1_pattern_value   = %d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Brutality I
|t1_2 = Compressed Duration I
|t1_3 = Fist of War I
|t2_1 = Aftershock I
|t2_2 = Brutality II
|t2_3 = Encroaching Ground
|t3_1 = Compressed Duration II
|t3_2 = Fist of War II
|t3_3 = Stoicism I
|t4_1 = Aftershock II
|t4_2 = Heavy Swing
|t4_3 = Rageforged I
|t5_1 = Brambleslam
|t5_2 = Brutality III
|t5_3 = Heft
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer has 100% increased magnitude of Jagged Ground it creates.
* The delay before Earthquake's Jagged Ground erupts is now a detonation time rather than a skill effect duration.
* Earthquake is no longer restricted from creating Jagged Ground on top of an existing patch.
* Now has an Attack Speed of 100% of Base (previously 75%), and now has 0.2 seconds Added Attack Time.
}}
{{Version history table row|0.5.0|
* Aftershock now deals 184-666% of Attack damage at Gem levels 1-20 (previously 160-580%).
}}
{{Version history table row|0.4.0|
* Fixed the following skills having modifiable Limits that were not described as Limits: Frozen Locus, Earthquake, Earthshatter, Shield Wall. These skills can also now be supported by Overabundance.
}}
{{Version history table row|0.3.0|
* Earthquake: Jagged Ground's radius is now 1.8 metres (previously 2.2). Aftershock now has 160-580% Attack Damage at Gem levels 1-20 (previously 150-468%), and has a radius of 2.4-3 metres at Gem levels 1-20 (previously 3.4 at all Gem levels).
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
