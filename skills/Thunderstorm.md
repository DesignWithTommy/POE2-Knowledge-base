# Thunderstorm
source: https://www.poe2wiki.net/wiki/Thunderstorm
last_edit: 2026-12-09T13:41:32Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Duration skill gems, Item tables without results, Lightning skill gems, Spell skill gems, Storm skill gems, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Thunderstorm
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemThunderstorm
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|intelligence_percent                    = 50
|gem_tags                                = Spell, AoE, Sustained, Lightning, Duration, Storm
|gem_tier                                = 5
|skill_id                                = ThunderstormPlayer
|gem_description                         = Conjure a thunderstorm which causes lightning strikes and torrential rain in an area. Enemies in the area are Drenched, causing them to become Shocked or Frozen more easily. Plants in the area become Overgrown.
|active_skill_name                       = Thunderstorm
|cast_time                               = 0.9
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Drenched enemies have (0.5-10)% more chance to be Shocked
Drenched enemies receive (0.25-5)% more Freeze buildup
|quality_type1_breakpoints               = 2.0,4.0
|quality_type1_stat1_id                  = thunderstorm_wet_debuff_shock_chance_on_+%_final
|quality_type1_stat1_value               = 500
|quality_type1_stat2_id                  = thunderstorm_wet_debuff_hit_damage_freeze_multiplier_+%_final
|quality_type1_stat2_value               = 250
|static_critical_strike_chance           = 9
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 12
|static_stat1_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat1_value                      = 1
|static_stat2_id                         = can_perform_skill_while_moving
|static_stat2_value                      = 1
|static_stat3_id                         = disable_visual_hit_effect
|static_stat3_value                      = 1
|static_stat4_id                         = is_area_damage
|static_stat4_value                      = 1
|static_stat5_id                         = lightning_storm_hit_frequency_variance_ms
|static_stat5_value                      = 150
|static_stat6_id                         = movement_speed_+%_final_while_performing_action
|static_stat6_value                      = -70
|static_stat7_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat7_value                      = 160
|static_stat8_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat8_value                      = 50
|static_stat9_id                         = active_skill_base_area_of_effect_radius
|static_stat9_value                      = 23
|static_stat10_id                        = active_skill_base_secondary_area_of_effect_radius
|static_stat10_value                     = 8
|static_stat11_id                        = base_skill_effect_duration
|static_stat11_value                     = 12000
|static_stat12_id                        = lightning_storm_hit_frequency_ms
|static_stat12_value                     = 350
|static_stat13_id                        = lightning_storm_hit_prevention_duration_ms
|static_stat13_value                     = 500
|static_stat14_id                        = thunderstorm_wet_debuff_hit_damage_freeze_multiplier_+%_final
|static_stat14_value                     = 25
|static_stat15_id                        = thunderstorm_wet_debuff_shock_chance_on_+%_final
|static_stat15_value                     = 50
|static_stat16_id                        = base_secondary_skill_effect_duration
|static_stat16_value                     = 2000
|static_stat17_id                        = lightning_storm_max_number_of_storms
|static_stat17_value                     = 1
|stat_text                               = Deals (1-5) to (5-179) Lightning Damage
Storm radius is 2.3 metres
Impact radius is 0.8 metres
Storm duration is 12 seconds
Hits one target every 0.35 seconds
Can Hit each enemy only once every 0.5 seconds
Cannot Drench enemies above level (20-0)
Drenched enemies receive 25% more Freeze buildup
Drenched enemies have 50% more chance to be Shocked
Drenched lingers for 2 second duration
Limit 1 Thunderstorm
|level1                                  = 1
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 12
|level1_stat_text                        = Deals 1 to 5 Lightning Damage
Cannot Drench enemies above level 20
|level1_stat1_id                         = spell_minimum_base_lightning_damage
|level1_stat1_value                      = 1
|level1_stat2_id                         = spell_maximum_base_lightning_damage
|level1_stat2_value                      = 5
|level1_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level1_stat3_value                      = 20
|level2                                  = 2
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 14
|level2_stat_text                        = Deals 1 to 7 Lightning Damage
Cannot Drench enemies above level 23
|level2_stat1_id                         = spell_minimum_base_lightning_damage
|level2_stat1_value                      = 1
|level2_stat2_id                         = spell_maximum_base_lightning_damage
|level2_stat2_value                      = 7
|level2_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level2_stat3_value                      = 23
|level3                                  = 3
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 17
|level3_stat_text                        = Deals 1 to 10 Lightning Damage
Cannot Drench enemies above level 25
|level3_stat1_id                         = spell_minimum_base_lightning_damage
|level3_stat1_value                      = 1
|level3_stat2_id                         = spell_maximum_base_lightning_damage
|level3_stat2_value                      = 10
|level3_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level3_stat3_value                      = 25
|level4                                  = 4
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 20
|level4_stat_text                        = Deals 1 to 13 Lightning Damage
Cannot Drench enemies above level 29
|level4_stat1_id                         = spell_minimum_base_lightning_damage
|level4_stat1_value                      = 1
|level4_stat2_id                         = spell_maximum_base_lightning_damage
|level4_stat2_value                      = 13
|level4_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level4_stat3_value                      = 29
|level5                                  = 5
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 23
|level5_stat_text                        = Deals 1 to 16 Lightning Damage
Cannot Drench enemies above level 32
|level5_stat1_id                         = spell_minimum_base_lightning_damage
|level5_stat1_value                      = 1
|level5_stat2_id                         = spell_maximum_base_lightning_damage
|level5_stat2_value                      = 16
|level5_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level5_stat3_value                      = 32
|level6                                  = 6
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 26
|level6_stat_text                        = Deals 1 to 20 Lightning Damage
Cannot Drench enemies above level 36
|level6_stat1_id                         = spell_minimum_base_lightning_damage
|level6_stat1_value                      = 1
|level6_stat2_id                         = spell_maximum_base_lightning_damage
|level6_stat2_value                      = 20
|level6_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level6_stat3_value                      = 36
|level7                                  = 7
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 30
|level7_stat_text                        = Deals 1 to 24 Lightning Damage
Cannot Drench enemies above level 39
|level7_stat1_id                         = spell_minimum_base_lightning_damage
|level7_stat1_value                      = 1
|level7_stat2_id                         = spell_maximum_base_lightning_damage
|level7_stat2_value                      = 24
|level7_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level7_stat3_value                      = 39
|level8                                  = 8
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 34
|level8_stat_text                        = Deals 1 to 29 Lightning Damage
Cannot Drench enemies above level 43
|level8_stat1_id                         = spell_minimum_base_lightning_damage
|level8_stat1_value                      = 1
|level8_stat2_id                         = spell_maximum_base_lightning_damage
|level8_stat2_value                      = 29
|level8_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level8_stat3_value                      = 43
|level9                                  = 9
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 39
|level9_stat_text                        = Deals 1 to 35 Lightning Damage
Cannot Drench enemies above level 47
|level9_stat1_id                         = spell_minimum_base_lightning_damage
|level9_stat1_value                      = 1
|level9_stat2_id                         = spell_maximum_base_lightning_damage
|level9_stat2_value                      = 35
|level9_stat3_id                         = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level9_stat3_value                      = 47
|level10                                 = 10
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 44
|level10_stat_text                       = Deals 1 to 41 Lightning Damage
Cannot Drench enemies above level 52
|level10_stat1_id                        = spell_minimum_base_lightning_damage
|level10_stat1_value                     = 1
|level10_stat2_id                        = spell_maximum_base_lightning_damage
|level10_stat2_value                     = 41
|level10_stat3_id                        = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level10_stat3_value                     = 52
|level11                                 = 11
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 49
|level11_stat_text                       = Deals 1 to 48 Lightning Damage
Cannot Drench enemies above level 56
|level11_stat1_id                        = spell_minimum_base_lightning_damage
|level11_stat1_value                     = 1
|level11_stat2_id                        = spell_maximum_base_lightning_damage
|level11_stat2_value                     = 48
|level11_stat3_id                        = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level11_stat3_value                     = 56
|level12                                 = 12
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 55
|level12_stat_text                       = Deals 1 to 56 Lightning Damage
Cannot Drench enemies above level 61
|level12_stat1_id                        = spell_minimum_base_lightning_damage
|level12_stat1_value                     = 1
|level12_stat2_id                        = spell_maximum_base_lightning_damage
|level12_stat2_value                     = 56
|level12_stat3_id                        = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level12_stat3_value                     = 61
|level13                                 = 13
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 62
|level13_stat_text                       = Deals 2 to 65 Lightning Damage
Cannot Drench enemies above level 66
|level13_stat1_id                        = spell_minimum_base_lightning_damage
|level13_stat1_value                     = 2
|level13_stat2_id                        = spell_maximum_base_lightning_damage
|level13_stat2_value                     = 65
|level13_stat3_id                        = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level13_stat3_value                     = 66
|level14                                 = 14
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 69
|level14_stat_text                       = Deals 2 to 76 Lightning Damage
Cannot Drench enemies above level 72
|level14_stat1_id                        = spell_minimum_base_lightning_damage
|level14_stat1_value                     = 2
|level14_stat2_id                        = spell_maximum_base_lightning_damage
|level14_stat2_value                     = 76
|level14_stat3_id                        = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level14_stat3_value                     = 72
|level15                                 = 15
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 77
|level15_stat_text                       = Deals 2 to 88 Lightning Damage
Cannot Drench enemies above level 74
|level15_stat1_id                        = spell_minimum_base_lightning_damage
|level15_stat1_value                     = 2
|level15_stat2_id                        = spell_maximum_base_lightning_damage
|level15_stat2_value                     = 88
|level15_stat3_id                        = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level15_stat3_value                     = 74
|level16                                 = 16
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 86
|level16_stat_text                       = Deals 3 to 102 Lightning Damage
Cannot Drench enemies above level 76
|level16_stat1_id                        = spell_minimum_base_lightning_damage
|level16_stat1_value                     = 3
|level16_stat2_id                        = spell_maximum_base_lightning_damage
|level16_stat2_value                     = 102
|level16_stat3_id                        = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level16_stat3_value                     = 76
|level17                                 = 17
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 95
|level17_stat_text                       = Deals 3 to 117 Lightning Damage
Cannot Drench enemies above level 78
|level17_stat1_id                        = spell_minimum_base_lightning_damage
|level17_stat1_value                     = 3
|level17_stat2_id                        = spell_maximum_base_lightning_damage
|level17_stat2_value                     = 117
|level17_stat3_id                        = thunderstorm_wet_debuff_cannot_apply_to_targets_above_level
|level17_stat3_value                     = 78
|level18                                 = 18
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 105
|level18_stat_text                       = Deals 3 to 135 Lightning Damage
|level18_stat1_id                        = spell_minimum_base_lightning_damage
|level18_stat1_value                     = 3
|level18_stat2_id                        = spell_maximum_base_lightning_damage
|level18_stat2_value                     = 135
|level19                                 = 19
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 117
|level19_stat_text                       = Deals 4 to 155 Lightning Damage
|level19_stat1_id                        = spell_minimum_base_lightning_damage
|level19_stat1_value                     = 4
|level19_stat2_id                        = spell_maximum_base_lightning_damage
|level19_stat2_value                     = 155
|level20                                 = 20
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 129
|level20_stat_text                       = Deals 5 to 179 Lightning Damage
|level20_stat1_id                        = spell_minimum_base_lightning_damage
|level20_stat1_value                     = 5
|level20_stat2_id                        = spell_maximum_base_lightning_damage
|level20_stat2_value                     = 179
|release_version                         = 0.4.0
}}

Thunderstorm is a storm skill.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Lightning
Damage
  |c1_header          = Deals x to y Lightning Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Lightning Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
|c2_abbr              = Enemy Level
Restriction
  |c2_header          = Cannot Drench enemies above level x
  |c2_pattern_extract = Cannot Drench enemies above level (%d+)
  |c2_pattern_value   = %d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Coursing Current
|t1_2 = Magnified Area I
|t1_3 = Prolonged Duration I
|t2_1 = Lightning Penetration
|t2_2 = Living Lightning I
|t2_3 = Shock Conduction
|t3_1 = Elemental Discharge
|t3_2 = Magnified Area II
|t3_3 = Prolonged Duration II
|t4_1 = Advancing Storm
|t4_2 = Lightning Exposure
|t4_3 = Living Lightning II
|t5_1 = Expand
|t5_2 = Lightning Mastery
|t5_3 = Shock Conduction II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Quality now grants 0-20% more Drenched magnitudes (previously granted 0-5% more Freeze Buildup and 0-10% more chance to be Shocked).
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
