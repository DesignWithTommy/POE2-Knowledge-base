# Frost Wall
source: https://www.poe2wiki.net/wiki/Frost_Wall
last_edit: 2026-12-09T13:26:19Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Cold skill gems, Duration skill gems, Intelligence skill gems, Item tables without results, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Frost Wall
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = up_to_level_8_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemFrostWall
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Cold, Duration
|gem_tier                                = 9
|skill_id                                = FrostWallPlayer
|gem_description                         = Create a wall of Ice Crystals which holds back enemies. The Crystals explode if sufficiently damaged, or if pushed hard enough, damaging nearby enemies. Consumes a Lightning Infusion if possible to add another Lightning explosion if destroyed.
|active_skill_name                       = Frost Wall
|cast_time                               = 0.8
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% increased Cooldown Recovery Rate
|quality_type1_stat1_id                  = base_cooldown_speed_+%
|quality_type1_stat1_value               = 1000
|static_stored_uses                      = 3
|static_cooldown                         = 5
|static_critical_strike_chance           = 11
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 8
|static_stat1_id                         = active_skill_consumes_a_lightning_infusion
|static_stat1_value                      = 1
|static_stat2_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat2_value                      = 1
|static_stat3_id                         = can_perform_skill_while_moving
|static_stat3_value                      = 1
|static_stat4_id                         = console_cast_on_self_custom_range
|static_stat4_value                      = 15
|static_stat5_id                         = is_area_damage
|static_stat5_value                      = 1
|static_stat6_id                         = is_ice_crystal_explosion
|static_stat6_value                      = 1
|static_stat7_id                         = movement_speed_+%_final_while_performing_action
|static_stat7_value                      = -70
|static_stat8_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat8_value                      = 160
|static_stat9_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat9_value                      = 50
|static_stat10_id                        = wall_expand_delay_ms
|static_stat10_value                     = 150
|static_stat11_id                        = active_skill_chill_effect_+%_final
|static_stat11_value                     = 50
|static_stat12_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|static_stat12_value                     = 50
|static_stat13_id                        = ice_crystals_hazard_damage_+%_final_for_first_500_ms_when_not_killed_by_self
|static_stat13_value                     = -80
|static_stat14_id                        = active_skill_base_area_of_effect_radius
|static_stat14_value                     = 20
|static_stat15_id                        = base_skill_effect_duration
|static_stat15_value                     = 8000
|stat_text                               = Deals (7-187) to (11-280) Cold Damage
50% more Magnitude of Chill inflicted
50% more Freeze Buildup
80% less damage if destroyed within 0.5 seconds by something other than you
Explosion radius is 2 metres
Ice Crystal duration is 8 seconds
Ice Crystals have (36-12714) maximum Life
Wall is (2.8-5.6) metres long
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 7
|level1_stat_text                        = Deals 7 to 11 Cold Damage
Ice Crystals have 36 maximum Life
Wall is 2.8 metres long
|level1_stat1_id                         = spell_minimum_base_cold_damage
|level1_stat1_value                      = 7
|level1_stat2_id                         = spell_maximum_base_cold_damage
|level1_stat2_value                      = 11
|level1_stat3_id                         = frost_wall_maximum_life
|level1_stat3_value                      = 36
|level1_stat4_id                         = wall_maximum_length
|level1_stat4_value                      = 28
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 9
|level2_stat_text                        = Deals 10 to 14 Cold Damage
Ice Crystals have 64 maximum Life
Wall is 2.8 metres long
|level2_stat1_id                         = spell_minimum_base_cold_damage
|level2_stat1_value                      = 10
|level2_stat2_id                         = spell_maximum_base_cold_damage
|level2_stat2_value                      = 14
|level2_stat3_id                         = frost_wall_maximum_life
|level2_stat3_value                      = 64
|level2_stat4_id                         = wall_maximum_length
|level2_stat4_value                      = 28
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 10
|level3_stat_text                        = Deals 13 to 19 Cold Damage
Ice Crystals have 108 maximum Life
Wall is 2.8 metres long
|level3_stat1_id                         = spell_minimum_base_cold_damage
|level3_stat1_value                      = 13
|level3_stat2_id                         = spell_maximum_base_cold_damage
|level3_stat2_value                      = 19
|level3_stat3_id                         = frost_wall_maximum_life
|level3_stat3_value                      = 108
|level3_stat4_id                         = wall_maximum_length
|level3_stat4_value                      = 28
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 12
|level4_stat_text                        = Deals 17 to 25 Cold Damage
Ice Crystals have 164 maximum Life
Wall is 2.8 metres long
|level4_stat1_id                         = spell_minimum_base_cold_damage
|level4_stat1_value                      = 17
|level4_stat2_id                         = spell_maximum_base_cold_damage
|level4_stat2_value                      = 25
|level4_stat3_id                         = frost_wall_maximum_life
|level4_stat3_value                      = 164
|level4_stat4_id                         = wall_maximum_length
|level4_stat4_value                      = 28
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 14
|level5_stat_text                        = Deals 21 to 31 Cold Damage
Ice Crystals have 240 maximum Life
Wall is 3.5 metres long
|level5_stat1_id                         = spell_minimum_base_cold_damage
|level5_stat1_value                      = 21
|level5_stat2_id                         = spell_maximum_base_cold_damage
|level5_stat2_value                      = 31
|level5_stat3_id                         = frost_wall_maximum_life
|level5_stat3_value                      = 240
|level5_stat4_id                         = wall_maximum_length
|level5_stat4_value                      = 35
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 16
|level6_stat_text                        = Deals 26 to 38 Cold Damage
Ice Crystals have 334 maximum Life
Wall is 3.5 metres long
|level6_stat1_id                         = spell_minimum_base_cold_damage
|level6_stat1_value                      = 26
|level6_stat2_id                         = spell_maximum_base_cold_damage
|level6_stat2_value                      = 38
|level6_stat3_id                         = frost_wall_maximum_life
|level6_stat3_value                      = 334
|level6_stat4_id                         = wall_maximum_length
|level6_stat4_value                      = 35
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 18
|level7_stat_text                        = Deals 31 to 46 Cold Damage
Ice Crystals have 460 maximum Life
Wall is 3.5 metres long
|level7_stat1_id                         = spell_minimum_base_cold_damage
|level7_stat1_value                      = 31
|level7_stat2_id                         = spell_maximum_base_cold_damage
|level7_stat2_value                      = 46
|level7_stat3_id                         = frost_wall_maximum_life
|level7_stat3_value                      = 460
|level7_stat4_id                         = wall_maximum_length
|level7_stat4_value                      = 35
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 21
|level8_stat_text                        = Deals 37 to 55 Cold Damage
Ice Crystals have 624 maximum Life
Wall is 3.5 metres long
|level8_stat1_id                         = spell_minimum_base_cold_damage
|level8_stat1_value                      = 37
|level8_stat2_id                         = spell_maximum_base_cold_damage
|level8_stat2_value                      = 55
|level8_stat3_id                         = frost_wall_maximum_life
|level8_stat3_value                      = 624
|level8_stat4_id                         = wall_maximum_length
|level8_stat4_value                      = 35
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 24
|level9_stat_text                        = Deals 43 to 65 Cold Damage
Ice Crystals have 832 maximum Life
Wall is 4.2 metres long
|level9_stat1_id                         = spell_minimum_base_cold_damage
|level9_stat1_value                      = 43
|level9_stat2_id                         = spell_maximum_base_cold_damage
|level9_stat2_value                      = 65
|level9_stat3_id                         = frost_wall_maximum_life
|level9_stat3_value                      = 832
|level9_stat4_id                         = wall_maximum_length
|level9_stat4_value                      = 42
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 27
|level10_stat_text                       = Deals 50 to 76 Cold Damage
Ice Crystals have 1100 maximum Life
Wall is 4.2 metres long
|level10_stat1_id                        = spell_minimum_base_cold_damage
|level10_stat1_value                     = 50
|level10_stat2_id                        = spell_maximum_base_cold_damage
|level10_stat2_value                     = 76
|level10_stat3_id                        = frost_wall_maximum_life
|level10_stat3_value                     = 1100
|level10_stat4_id                        = wall_maximum_length
|level10_stat4_value                     = 42
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 30
|level11_stat_text                       = Deals 59 to 88 Cold Damage
Ice Crystals have 1438 maximum Life
Wall is 4.2 metres long
|level11_stat1_id                        = spell_minimum_base_cold_damage
|level11_stat1_value                     = 59
|level11_stat2_id                        = spell_maximum_base_cold_damage
|level11_stat2_value                     = 88
|level11_stat3_id                        = frost_wall_maximum_life
|level11_stat3_value                     = 1438
|level11_stat4_id                        = wall_maximum_length
|level11_stat4_value                     = 42
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 34
|level12_stat_text                       = Deals 67 to 101 Cold Damage
Ice Crystals have 1866 maximum Life
Wall is 4.2 metres long
|level12_stat1_id                        = spell_minimum_base_cold_damage
|level12_stat1_value                     = 67
|level12_stat2_id                        = spell_maximum_base_cold_damage
|level12_stat2_value                     = 101
|level12_stat3_id                        = frost_wall_maximum_life
|level12_stat3_value                     = 1866
|level12_stat4_id                        = wall_maximum_length
|level12_stat4_value                     = 42
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 38
|level13_stat_text                       = Deals 77 to 116 Cold Damage
Ice Crystals have 2408 maximum Life
Wall is 4.9 metres long
|level13_stat1_id                        = spell_minimum_base_cold_damage
|level13_stat1_value                     = 77
|level13_stat2_id                        = spell_maximum_base_cold_damage
|level13_stat2_value                     = 116
|level13_stat3_id                        = frost_wall_maximum_life
|level13_stat3_value                     = 2408
|level13_stat4_id                        = wall_maximum_length
|level13_stat4_value                     = 49
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 42
|level14_stat_text                       = Deals 88 to 133 Cold Damage
Ice Crystals have 3086 maximum Life
Wall is 4.9 metres long
|level14_stat1_id                        = spell_minimum_base_cold_damage
|level14_stat1_value                     = 88
|level14_stat2_id                        = spell_maximum_base_cold_damage
|level14_stat2_value                     = 133
|level14_stat3_id                        = frost_wall_maximum_life
|level14_stat3_value                     = 3086
|level14_stat4_id                        = wall_maximum_length
|level14_stat4_value                     = 49
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 47
|level15_stat_text                       = Deals 101 to 151 Cold Damage
Ice Crystals have 3940 maximum Life
Wall is 4.9 metres long
|level15_stat1_id                        = spell_minimum_base_cold_damage
|level15_stat1_value                     = 101
|level15_stat2_id                        = spell_maximum_base_cold_damage
|level15_stat2_value                     = 151
|level15_stat3_id                        = frost_wall_maximum_life
|level15_stat3_value                     = 3940
|level15_stat4_id                        = wall_maximum_length
|level15_stat4_value                     = 49
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 53
|level16_stat_text                       = Deals 115 to 172 Cold Damage
Ice Crystals have 5016 maximum Life
Wall is 4.9 metres long
|level16_stat1_id                        = spell_minimum_base_cold_damage
|level16_stat1_value                     = 115
|level16_stat2_id                        = spell_maximum_base_cold_damage
|level16_stat2_value                     = 172
|level16_stat3_id                        = frost_wall_maximum_life
|level16_stat3_value                     = 5016
|level16_stat4_id                        = wall_maximum_length
|level16_stat4_value                     = 49
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 58
|level17_stat_text                       = Deals 130 to 195 Cold Damage
Ice Crystals have 6362 maximum Life
Wall is 5.6 metres long
|level17_stat1_id                        = spell_minimum_base_cold_damage
|level17_stat1_value                     = 130
|level17_stat2_id                        = spell_maximum_base_cold_damage
|level17_stat2_value                     = 195
|level17_stat3_id                        = frost_wall_maximum_life
|level17_stat3_value                     = 6362
|level17_stat4_id                        = wall_maximum_length
|level17_stat4_value                     = 56
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 65
|level18_stat_text                       = Deals 147 to 220 Cold Damage
Ice Crystals have 8032 maximum Life
Wall is 5.6 metres long
|level18_stat1_id                        = spell_minimum_base_cold_damage
|level18_stat1_value                     = 147
|level18_stat2_id                        = spell_maximum_base_cold_damage
|level18_stat2_value                     = 220
|level18_stat3_id                        = frost_wall_maximum_life
|level18_stat3_value                     = 8032
|level18_stat4_id                        = wall_maximum_length
|level18_stat4_value                     = 56
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 72
|level19_stat_text                       = Deals 166 to 249 Cold Damage
Ice Crystals have 10118 maximum Life
Wall is 5.6 metres long
|level19_stat1_id                        = spell_minimum_base_cold_damage
|level19_stat1_value                     = 166
|level19_stat2_id                        = spell_maximum_base_cold_damage
|level19_stat2_value                     = 249
|level19_stat3_id                        = frost_wall_maximum_life
|level19_stat3_value                     = 10118
|level19_stat4_id                        = wall_maximum_length
|level19_stat4_value                     = 56
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 79
|level20_stat_text                       = Deals 187 to 280 Cold Damage
Ice Crystals have 12714 maximum Life
Wall is 5.6 metres long
|level20_stat1_id                        = spell_minimum_base_cold_damage
|level20_stat1_value                     = 187
|level20_stat2_id                        = spell_maximum_base_cold_damage
|level20_stat2_value                     = 280
|level20_stat3_id                        = frost_wall_maximum_life
|level20_stat3_value                     = 12714
|level20_stat4_id                        = wall_maximum_length
|level20_stat4_value                     = 56
|release_version                         = 0.1.0
}}
Frost Wall is a cold spell skill.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Cold
Damage
  |c1_header          = Deals x to y Cold Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Cold Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
|c2_abbr              = Ice Crystals
Life
  |c2_header          = Ice Crystals have x maximum Life
  |c2_pattern_extract = Ice Crystals have (%d+) maximum Life
  |c2_pattern_value   = %d
|c3_abbr              = Wall
Length
  |c3_header          = Wall is x metres long
  |c3_pattern_extract = Wall is (%d+%.*%d*) metres long
  |c3_pattern_value   = %s
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Fortress I
|t1_2 = Magnified Area I
|t1_3 = Spell Cascade
|t2_1 = Glacier
|t2_2 = Icicle
|t2_3 = Second Wind I
|t3_1 = Cooldown Recovery I
|t3_2 = Fortress II
|t3_3 = Verglas
|t4_1 = Cooldown Recovery II
|t4_2 = Rapid Casting II
|t4_3 = Second Wind II
|t5_1 = Cold Mastery
|t5_2 = Second Wind III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now only has one Cooldown Use (previously 3).
* Cooldown is now 3 seconds (previously 5 seconds).
}}
{{Version history table row|0.4.0|
* Frost Wall: Lightning-Infused Frostwall now deals 5 to 103 Lightning Damage at Gem level 9 (previously 4 to 68), scaling up to 23 to 444 Lightning Damage at Gem level 20 (previously 15 to 292). Now has equal Magnitude of Chill inflicted as Freeze Buildup.
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. Generally speaking, spells that do not have damage number changes called out below will have near-identical base damage at low levels, roughly 5% more damage at gem level 20, and roughly 20% more damage at gem level 30.
* Frost Wall: Now deals 80% less damage in the first 0.5 seconds of its duration.
}}
{{Version history table row|0.2.0|
* Ice crystals can no longer apply on kill effects such as Herald of Ash and Trampletoe's overkill.
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Frost Wall now has a Cooldown of 5 seconds (previously 3 seconds).
* Ice Crystals created by Glacial Bolt and Frost Wall now have lowered life scaling past gem level 20. Their scaling up until this point is unchanged.
}}
{{Version history table row|0.1.1|
* Fixed a bug where Siege Cascade was targeting Vine Arrow plants and Frostwall Ice Crystals.
* Fixed a bug with dodge roll which allowed the player to roll through Bone Walls and Frost Walls.
}}
{{Version history table row|0.1.0e|
* Fixed a bug where Frost Wall segments could leave phantom walls, causing invisible blocking.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
