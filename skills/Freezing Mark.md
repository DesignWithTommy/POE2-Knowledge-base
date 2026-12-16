# Freezing Mark
source: https://www.poe2wiki.net/wiki/Freezing_Mark
last_edit: 2026-07-05T18:28:01Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff skill gems, Cold skill gems, Duration skill gems, Item tables without results, Mark skill gems

{{Item
|rarity_id                               = normal
|name                                    = Freezing Mark
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemFreezingMark
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 50
|intelligence_percent                    = 50
|gem_tags                                = Mark, Buff, Cold, Duration
|gem_tier                                = 7
|skill_id                                = FreezingMarkPlayer
|gem_description                         = Mark a target, making them more susceptible to being Frozen. When the Marked target is Frozen, the Mark Activates, granting you a Buff which gives extra Cold damage and Consuming the Mark. Marking another target while you have the Buff will remove the Buff.
|active_skill_name                       = Freezing Mark
|cast_time                               = 0.5
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Hits against Marked enemy cause +(1-20)% more Freeze buildup
|quality_type1_stat1_id                  = freezing_mark_hit_damage_freeze_multiplier_+%_final
|quality_type1_stat1_value               = 1000
|static_stored_uses                      = 1
|static_cooldown                         = 0.5
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 8
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = can_perform_skill_while_moving
|static_stat2_value                      = 1
|static_stat3_id                         = movement_speed_+%_final_while_performing_action
|static_stat3_value                      = -70
|static_stat4_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat4_value                      = 160
|static_stat5_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat5_value                      = 50
|static_stat6_id                         = active_skill_show_freeze_range_from_freezing_mark
|static_stat6_value                      = 1
|static_stat7_id                         = base_skill_effect_duration
|static_stat7_value                      = 8000
|static_stat8_id                         = freezing_mark_damage_buff_damage_%_to_gain_as_cold
|static_stat8_value                      = 30
|static_stat9_id                         = base_secondary_skill_effect_duration
|static_stat9_value                      = 10000
|static_stat10_id                        = number_of_marks_allowed_per_type
|static_stat10_value                     = 1
|stat_text                               = Hits against Marked enemy cause (25-35)% more Freeze buildup
Marked enemy becomes Frozen when
Hit while Primed for Freeze
Mark duration is 8 seconds
Buff grants 30% of damage Gained as Cold damage
Buff duration is 10 seconds
Limit 1 Marked target
|level1                                  = 1
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 18
|level1_stat_text                        = Hits against Marked enemy cause 25% more Freeze buildup
|level1_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level1_stat1_value                      = 25
|level1_stat2_id                         = quality_display_freezing_mark_is_gem
|level1_stat2_value                      = 1
|level2                                  = 2
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 20
|level2_stat_text                        = Hits against Marked enemy cause 26% more Freeze buildup
|level2_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level2_stat1_value                      = 26
|level2_stat2_id                         = quality_display_freezing_mark_is_gem
|level2_stat2_value                      = 1
|level3                                  = 3
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 23
|level3_stat_text                        = Hits against Marked enemy cause 26% more Freeze buildup
|level3_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level3_stat1_value                      = 26
|level3_stat2_id                         = quality_display_freezing_mark_is_gem
|level3_stat2_value                      = 1
|level4                                  = 4
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 25
|level4_stat_text                        = Hits against Marked enemy cause 27% more Freeze buildup
|level4_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level4_stat1_value                      = 27
|level4_stat2_id                         = quality_display_freezing_mark_is_gem
|level4_stat2_value                      = 1
|level5                                  = 5
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 28
|level5_stat_text                        = Hits against Marked enemy cause 27% more Freeze buildup
|level5_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level5_stat1_value                      = 27
|level5_stat2_id                         = quality_display_freezing_mark_is_gem
|level5_stat2_value                      = 1
|level6                                  = 6
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 31
|level6_stat_text                        = Hits against Marked enemy cause 28% more Freeze buildup
|level6_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level6_stat1_value                      = 28
|level6_stat2_id                         = quality_display_freezing_mark_is_gem
|level6_stat2_value                      = 1
|level7                                  = 7
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 33
|level7_stat_text                        = Hits against Marked enemy cause 28% more Freeze buildup
|level7_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level7_stat1_value                      = 28
|level7_stat2_id                         = quality_display_freezing_mark_is_gem
|level7_stat2_value                      = 1
|level8                                  = 8
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 36
|level8_stat_text                        = Hits against Marked enemy cause 29% more Freeze buildup
|level8_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level8_stat1_value                      = 29
|level8_stat2_id                         = quality_display_freezing_mark_is_gem
|level8_stat2_value                      = 1
|level9                                  = 9
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 39
|level9_stat_text                        = Hits against Marked enemy cause 29% more Freeze buildup
|level9_stat1_id                         = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level9_stat1_value                      = 29
|level9_stat2_id                         = quality_display_freezing_mark_is_gem
|level9_stat2_value                      = 1
|level10                                 = 10
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 42
|level10_stat_text                       = Hits against Marked enemy cause 30% more Freeze buildup
|level10_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level10_stat1_value                     = 30
|level10_stat2_id                        = quality_display_freezing_mark_is_gem
|level10_stat2_value                     = 1
|level11                                 = 11
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 46
|level11_stat_text                       = Hits against Marked enemy cause 30% more Freeze buildup
|level11_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level11_stat1_value                     = 30
|level11_stat2_id                        = quality_display_freezing_mark_is_gem
|level11_stat2_value                     = 1
|level12                                 = 12
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 49
|level12_stat_text                       = Hits against Marked enemy cause 31% more Freeze buildup
|level12_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level12_stat1_value                     = 31
|level12_stat2_id                        = quality_display_freezing_mark_is_gem
|level12_stat2_value                     = 1
|level13                                 = 13
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 52
|level13_stat_text                       = Hits against Marked enemy cause 31% more Freeze buildup
|level13_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level13_stat1_value                     = 31
|level13_stat2_id                        = quality_display_freezing_mark_is_gem
|level13_stat2_value                     = 1
|level14                                 = 14
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 56
|level14_stat_text                       = Hits against Marked enemy cause 32% more Freeze buildup
|level14_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level14_stat1_value                     = 32
|level14_stat2_id                        = quality_display_freezing_mark_is_gem
|level14_stat2_value                     = 1
|level15                                 = 15
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 59
|level15_stat_text                       = Hits against Marked enemy cause 32% more Freeze buildup
|level15_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level15_stat1_value                     = 32
|level15_stat2_id                        = quality_display_freezing_mark_is_gem
|level15_stat2_value                     = 1
|level16                                 = 16
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 63
|level16_stat_text                       = Hits against Marked enemy cause 33% more Freeze buildup
|level16_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level16_stat1_value                     = 33
|level16_stat2_id                        = quality_display_freezing_mark_is_gem
|level16_stat2_value                     = 1
|level17                                 = 17
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 67
|level17_stat_text                       = Hits against Marked enemy cause 33% more Freeze buildup
|level17_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level17_stat1_value                     = 33
|level17_stat2_id                        = quality_display_freezing_mark_is_gem
|level17_stat2_value                     = 1
|level18                                 = 18
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 71
|level18_stat_text                       = Hits against Marked enemy cause 34% more Freeze buildup
|level18_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level18_stat1_value                     = 34
|level18_stat2_id                        = quality_display_freezing_mark_is_gem
|level18_stat2_value                     = 1
|level19                                 = 19
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 75
|level19_stat_text                       = Hits against Marked enemy cause 34% more Freeze buildup
|level19_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level19_stat1_value                     = 34
|level19_stat2_id                        = quality_display_freezing_mark_is_gem
|level19_stat2_value                     = 1
|level20                                 = 20
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 79
|level20_stat_text                       = Hits against Marked enemy cause 35% more Freeze buildup
|level20_stat1_id                        = freezing_mark_hit_damage_freeze_multiplier_+%_final
|level20_stat1_value                     = 35
|level20_stat2_id                        = quality_display_freezing_mark_is_gem
|level20_stat2_value                     = 1
|skill_icon                              = Freezing Mark
|release_version                         = 0.1.0
}}

{{status
| name                   = Freezing Mark
| type                   = Debuff
| icon                   = Freezing Mark skill icon.png
| description            = 
}}

Freezing Mark is an mark skill that causes freeze on enemies to build up faster, as well as freezing an enemy that is Primed to be frozen. When the marked enemy is frozen, the player is granted a temporary buff, gaining extra Cold damage for its duration.

## Skill functions and interactions
Upon either freezing the marked enemy, the player is given a buff in which the player gains 30% of damage as extra Cold damage. This buff is lost if you Mark another enemy with this skill before the buff’s duration has expired.

## Gem level progression
{{Skill progression}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Efficiency I
|t1_2 = Mark of Siphoning I
|t1_3 = Prolonged Duration I
|t2_1 = Mark for Death I
|t3_1 = Cooldown Recovery I
|t3_2 = Prolonged Duration II
|t4_1 = Cooldown Recovery II
|t4_2 = Efficiency II
|t4_3 = Mark of Siphoning II
|t5_1 = Charged Mark
|t5_2 = Cold Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Freezing Mark: No longer causes an explosion. Instead, Freezing the marked target grants a Buff that grants damage extra as Cold damage for a duration, or until you mark another target.
}}
{{Version history table row|0.3.0|
* Mark Skills are no longer Spells.
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag.{{undocumented}}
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
