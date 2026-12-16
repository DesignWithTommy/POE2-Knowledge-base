# Detonating Arrow
source: https://www.poe2wiki.net/wiki/Detonating_Arrow
last_edit: 2026-12-09T13:02:07Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Channelling skill gems, Detonator skill gems, Dexterity skill gems, Fire skill gems, Item tables without results, Projectile skill gems, Repeatable skill gems, Staged skill gems

{{Item
|rarity_id                               = normal
|name                                    = Detonating Arrow
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemDetonatingArrow
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Attack, AoE, Projectile, Fire, Channelling, Detonator, Staged, Repeatable
|gem_tier                                = 9
|skill_id                                = DetonatingArrowPlayer
|gem_description                         = Channel to charge up before firing off a burning arrow. At maximum stages, the arrow will create a Detonating explosion at the end of its flight.
|active_skill_name                       = Detonating Arrow
|item_class_id_restriction               = Bow
|equipment_requirement                   = Bow
|cast_time                               = 1.0
|static_cost_types                       = ManaPerMinute
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.05-1) to number of Maximum Stages
|quality_type1_breakpoints               = 20.0
|quality_type1_stat1_id                  = detonating_arrow_max_number_of_stages
|quality_type1_stat1_value               = 50
|static_attack_speed_multiplier          = 45
|static_stat1_id                         = active_skill_override_turn_duration_ms
|static_stat1_value                      = 120
|static_stat2_id                         = base_is_projectile
|static_stat2_value                      = 1
|static_stat3_id                         = channel_skill_end_animation_duration_multiplier_permyriad
|static_stat3_value                      = 2344
|static_stat4_id                         = channel_start_lock_cancelling_of_attack_time_%
|static_stat4_value                      = 20
|static_stat5_id                         = check_for_targets_between_initiator_and_projectile_source
|static_stat5_value                      = 1
|static_stat6_id                         = has_modular_projectiles_enabled
|static_stat6_value                      = 1
|static_stat7_id                         = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat7_value                      = 1
|static_stat8_id                         = projectile_uses_contact_direction
|static_stat8_value                      = 1
|static_stat9_id                         = projectile_uses_contact_position
|static_stat9_value                      = 1
|static_stat10_id                        = attack_speed_modifiers_apply_to_over_time_cost
|static_stat10_value                     = 1
|static_stat11_id                        = skill_can_fire_arrows
|static_stat11_value                     = 1
|static_stat12_id                        = detonating_arrow_all_damage_%_to_gain_as_fire_per_stage
|static_stat12_value                     = 120
|static_stat13_id                        = detonating_arrow_max_number_of_stages
|static_stat13_value                     = 4
|stat_text                               = Modifers to Attack speed also affect this skill's cost
Gain 120% of Damage as extra Fire Damage per Stage
Maximum 4 Stages
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 409
|level1_damage_multiplier                = 53
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 473
|level2_damage_multiplier                = 58
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 542
|level3_damage_multiplier                = 64
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 616
|level4_damage_multiplier                = 70
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 695
|level5_damage_multiplier                = 76
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 779
|level6_damage_multiplier                = 82
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 869
|level7_damage_multiplier                = 88
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 966
|level8_damage_multiplier                = 94
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 1069
|level9_damage_multiplier                = 99
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 1179
|level10_damage_multiplier               = 105
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 1297
|level11_damage_multiplier               = 111
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 1422
|level12_damage_multiplier               = 117
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 1556
|level13_damage_multiplier               = 124
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 1698
|level14_damage_multiplier               = 132
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 1849
|level15_damage_multiplier               = 140
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 2011
|level16_damage_multiplier               = 149
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 2182
|level17_damage_multiplier               = 159
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 2364
|level18_damage_multiplier               = 169
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 2558
|level19_damage_multiplier               = 180
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 2764
|level20_damage_multiplier               = 192
|release_version                         = 0.1.0
}}
Detonating Arrow is a bow projectile attack skill. The user draws their bow to channel an attack that fires a burning arrow that creates a fire explosion at the end of its flight.

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Burgeon I
|t1_2 = Fire Attunement
|t1_3 = Ignite I
|t2_1 = Embitter
|t2_2 = Fiery Death
|t2_3 = Fire Penetration I
|t3_1 = Eternal Flame II
|t3_2 = Longshot II
|t3_3 = Steadfast II
|t4_1 = Execute II
|t4_2 = Fire Exposure
|t4_3 = Searing Flame II
|t5_1 = Fire Penetration II
|t5_2 = Ignite III
|t5_3 = Stoicism II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Base Mana cost has been reduced by 20%.
}}
{{Version history table row|0.4.0|
* Detonating Arrow: Now deals 99-192% of Attack Damage (previously 82-159%) at Gem levels 9-20.
}}
{{Version history table row|0.3.0|
* Detonating Arrow: Quality now provides +0-1 to Maximum Stages (previously +0-2).
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Detonating Arrow's Explosion Radius is now 2.4 metres (previously 1.8).
* Added Staged tag. {{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
