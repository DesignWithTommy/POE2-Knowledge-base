# Glacial Lance
source: https://www.poe2wiki.net/wiki/Glacial_Lance
last_edit: 2026-12-09T17:16:18Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Cold skill gems, Dexterity skill gems, Duration skill gems, Projectile skill gems, Repeatable skill gems

{{Item
|rarity_id                               = normal
|name                                    = Glacial Lance
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemGlacialLance
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Attack, AoE, Projectile, Cold, Duration, Repeatable
|gem_tier                                = 7
|skill_id                                = GlacialLancePlayer
|gem_description                         = Throw a single Piercing lance that leaves icy fragments in its wake. The fragments Chill nearby enemies. Consumes a Frenzy Charge if possible to cause the glacial fragments created by the first Projectile to explode outwards after a short duration, peppering enemies with shrapnel.
|active_skill_name                       = Glacial Lance
|item_class_id_restriction               = Spear
|equipment_requirement                   = Spear
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.02-0.4) metres to Chilling radius
|quality_type1_breakpoints               = 5.0
|quality_type1_stat1_id                  = active_skill_base_area_of_effect_radius
|quality_type1_stat1_value               = 200
|static_attack_speed_multiplier          = 60
|static_duration                         = 6
|static_stat1_id                         = base_is_projectile
|static_stat1_value                      = 1
|static_stat2_id                         = can_perform_skill_while_moving
|static_stat2_value                      = 1
|static_stat3_id                         = check_for_targets_between_initiator_and_projectile_source
|static_stat3_value                      = 1
|static_stat4_id                         = has_modular_projectiles_enabled
|static_stat4_value                      = 1
|static_stat5_id                         = main_hand_weapon_range_+
|static_stat5_value                      = 105
|static_stat6_id                         = minimum_per_projectile_spread_angle_degrees
|static_stat6_value                      = 30
|static_stat7_id                         = movement_speed_+%_final_while_performing_action
|static_stat7_value                      = -70
|static_stat8_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat8_value                      = 160
|static_stat9_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat9_value                      = 50
|static_stat10_id                        = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat10_value                     = 1
|static_stat11_id                        = projectile_uses_contact_direction
|static_stat11_value                     = 1
|static_stat12_id                        = projectile_uses_contact_position
|static_stat12_value                     = 1
|static_stat13_id                        = projectiles_cannot_fork
|static_stat13_value                     = 1
|static_stat14_id                        = projectiles_cannot_return
|static_stat14_value                     = 1
|static_stat15_id                        = quality_display_active_skill_base_secondary_area_of_effect_radius_is_gem
|static_stat15_value                     = 1
|static_stat16_id                        = use_scaled_contact_offset
|static_stat16_value                     = 1
|static_stat17_id                        = active_skill_base_physical_damage_%_to_convert_to_cold
|static_stat17_value                     = 80
|static_stat18_id                        = modifiers_to_projectile_count_do_not_apply
|static_stat18_value                     = 1
|static_stat19_id                        = always_pierce
|static_stat19_value                     = 1
|static_stat20_id                        = active_skill_base_area_of_effect_radius
|static_stat20_value                     = 12
|static_stat21_id                        = quality_display_active_skill_base_area_of_effect_radius_is_gem
|static_stat21_value                     = 1
|static_stat22_id                        = base_secondary_skill_effect_duration
|static_stat22_value                     = 1000
|static_stat23_id                        = base_skill_effect_duration
|static_stat23_value                     = 6000
|static_stat24_id                        = projectiles_cannot_split
|static_stat24_value                     = 1
|stat_text                               = Converts 80% of Physical damage to Cold damage
(100-157)% more Magnitude of Chill inflicted
Projectile count cannot be modified
(100-157)% more Freeze Buildup
Pierces all Targets
Chilling radius is 1.2 metres
Frenzy-Charged fragment duration is 1 second
Fragment duration is 6 seconds
Projectiles cannot Split
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 8
|level1_damage_multiplier                = 130
|level1_stat_text                        = 100% more Magnitude of Chill inflicted
100% more Freeze Buildup
|level1_stat1_id                         = active_skill_chill_effect_+%_final
|level1_stat1_value                      = 100
|level1_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level1_stat2_value                      = 100
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 9
|level2_damage_multiplier                = 143
|level2_stat_text                        = 103% more Magnitude of Chill inflicted
103% more Freeze Buildup
|level2_stat1_id                         = active_skill_chill_effect_+%_final
|level2_stat1_value                      = 103
|level2_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level2_stat2_value                      = 103
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 10
|level3_damage_multiplier                = 157
|level3_stat_text                        = 106% more Magnitude of Chill inflicted
106% more Freeze Buildup
|level3_stat1_id                         = active_skill_chill_effect_+%_final
|level3_stat1_value                      = 106
|level3_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level3_stat2_value                      = 106
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 12
|level4_damage_multiplier                = 171
|level4_stat_text                        = 109% more Magnitude of Chill inflicted
109% more Freeze Buildup
|level4_stat1_id                         = active_skill_chill_effect_+%_final
|level4_stat1_value                      = 109
|level4_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level4_stat2_value                      = 109
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 13
|level5_damage_multiplier                = 185
|level5_stat_text                        = 112% more Magnitude of Chill inflicted
112% more Freeze Buildup
|level5_stat1_id                         = active_skill_chill_effect_+%_final
|level5_stat1_value                      = 112
|level5_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level5_stat2_value                      = 112
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 15
|level6_damage_multiplier                = 199
|level6_stat_text                        = 115% more Magnitude of Chill inflicted
115% more Freeze Buildup
|level6_stat1_id                         = active_skill_chill_effect_+%_final
|level6_stat1_value                      = 115
|level6_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level6_stat2_value                      = 115
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 17
|level7_damage_multiplier                = 213
|level7_stat_text                        = 118% more Magnitude of Chill inflicted
118% more Freeze Buildup
|level7_stat1_id                         = active_skill_chill_effect_+%_final
|level7_stat1_value                      = 118
|level7_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level7_stat2_value                      = 118
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 19
|level8_damage_multiplier                = 226
|level8_stat_text                        = 121% more Magnitude of Chill inflicted
121% more Freeze Buildup
|level8_stat1_id                         = active_skill_chill_effect_+%_final
|level8_stat1_value                      = 121
|level8_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level8_stat2_value                      = 121
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 21
|level9_damage_multiplier                = 237
|level9_stat_text                        = 124% more Magnitude of Chill inflicted
124% more Freeze Buildup
|level9_stat1_id                         = active_skill_chill_effect_+%_final
|level9_stat1_value                      = 124
|level9_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level9_stat2_value                      = 124
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 23
|level10_damage_multiplier               = 249
|level10_stat_text                       = 127% more Magnitude of Chill inflicted
127% more Freeze Buildup
|level10_stat1_id                        = active_skill_chill_effect_+%_final
|level10_stat1_value                     = 127
|level10_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level10_stat2_value                     = 127
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 25
|level11_damage_multiplier               = 261
|level11_stat_text                       = 130% more Magnitude of Chill inflicted
130% more Freeze Buildup
|level11_stat1_id                        = active_skill_chill_effect_+%_final
|level11_stat1_value                     = 130
|level11_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level11_stat2_value                     = 130
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 28
|level12_damage_multiplier               = 274
|level12_stat_text                       = 133% more Magnitude of Chill inflicted
133% more Freeze Buildup
|level12_stat1_id                        = active_skill_chill_effect_+%_final
|level12_stat1_value                     = 133
|level12_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level12_stat2_value                     = 133
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 31
|level13_damage_multiplier               = 288
|level13_stat_text                       = 136% more Magnitude of Chill inflicted
136% more Freeze Buildup
|level13_stat1_id                        = active_skill_chill_effect_+%_final
|level13_stat1_value                     = 136
|level13_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level13_stat2_value                     = 136
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 33
|level14_damage_multiplier               = 303
|level14_stat_text                       = 139% more Magnitude of Chill inflicted
139% more Freeze Buildup
|level14_stat1_id                        = active_skill_chill_effect_+%_final
|level14_stat1_value                     = 139
|level14_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level14_stat2_value                     = 139
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 37
|level15_damage_multiplier               = 318
|level15_stat_text                       = 142% more Magnitude of Chill inflicted
142% more Freeze Buildup
|level15_stat1_id                        = active_skill_chill_effect_+%_final
|level15_stat1_value                     = 142
|level15_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level15_stat2_value                     = 142
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 40
|level16_damage_multiplier               = 334
|level16_stat_text                       = 145% more Magnitude of Chill inflicted
145% more Freeze Buildup
|level16_stat1_id                        = active_skill_chill_effect_+%_final
|level16_stat1_value                     = 145
|level16_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level16_stat2_value                     = 145
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 43
|level17_damage_multiplier               = 350
|level17_stat_text                       = 148% more Magnitude of Chill inflicted
148% more Freeze Buildup
|level17_stat1_id                        = active_skill_chill_effect_+%_final
|level17_stat1_value                     = 148
|level17_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level17_stat2_value                     = 148
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 47
|level18_damage_multiplier               = 368
|level18_stat_text                       = 151% more Magnitude of Chill inflicted
151% more Freeze Buildup
|level18_stat1_id                        = active_skill_chill_effect_+%_final
|level18_stat1_value                     = 151
|level18_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level18_stat2_value                     = 151
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 51
|level19_damage_multiplier               = 386
|level19_stat_text                       = 154% more Magnitude of Chill inflicted
154% more Freeze Buildup
|level19_stat1_id                        = active_skill_chill_effect_+%_final
|level19_stat1_value                     = 154
|level19_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level19_stat2_value                     = 154
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 55
|level20_damage_multiplier               = 405
|level20_stat_text                       = 157% more Magnitude of Chill inflicted
157% more Freeze Buildup
|level20_stat1_id                        = active_skill_chill_effect_+%_final
|level20_stat1_value                     = 157
|level20_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level20_stat2_value                     = 157
|release_version                         = 0.2.0
}}

Glacial Lance is a spear skill.

__TOC__

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Chill
Magnitude
  |c1_header          = x% more Magnitude of Chill inflicted
  |c1_pattern_extract = (%d+)%% more Magnitude of Chill inflicted
  |c1_pattern_value   = %d%%
|c2_abbr              = Freeze
Buildup
  |c2_header          = x% more Freeze Buildup
  |c2_pattern_extract = (%d+)%% more Freeze Buildup
  |c2_pattern_value   = %d%%
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Cold Attunement
|t1_2 = Elemental Armament I
|t1_3 = Ice Bite I
|t2_1 = Elemental Armament II
|t2_2 = Freeze
|t2_3 = Frozen Spite
|t3_1 = Deliberation
|t3_2 = Salvo
|t4_1 = Rapid Attacks II
|t4_2 = Ricochet II
|t4_3 = Spectral Volley
|t5_1 = Cold Mastery
|t5_2 = Projectile Acceleration III
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Explosion now deals 314-755% of Attack damage at Gem levels 7-20 (previously 307-670%).
* Many Spear Skills now have a smaller movement speed penalty during skill use, with the goal of making the weapon feel like a more agile ranged option. Specifically, the following skills now have a 50% movement speed penalty during skill use (previously 70%): Lightning Spear, Twister, Glacial Lance, Explosive Spear, Whirlwind Lance, and Storm Lance.
}}
{{Version history table row|0.4.0|
* Glacial Lance: Frenzy-Charge-Empowered explosion now deals 213-670% of Attack Damage (previously 274-598%) at Gem levels 7-20. Attack speed is now 60% of base (previously 50%). Now has 118-157% more Freeze Buildup (previously 68-107%) at Gem levels 7-20. Explosion now has 168-364% more Freeze Buildup (previously 116-214%) at Gem levels 7-20. Now has equal Magnitude of Chill inflicted as Freeze Buildup. Now Converts 80% of Physical damage to Cold damage (previously 60%).
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0f|
* Glacial Lance is now able to chain off terrain.
}}
{{Version history table row|0.2.0c|
* Glacial Lance Attack Speed is now 50% of base (from 45%).
* All the above skills (except Spear Throw) have had their Mana Costs lowered proportionately to the Attack Speed increases.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
