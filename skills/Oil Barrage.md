# Oil Barrage
source: https://www.poe2wiki.net/wiki/Oil_Barrage
last_edit: 2026-12-09T13:40:14Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Channelling skill gems, Item tables without results, Pages with broken item links, Projectile skill gems, Shapeshift skill gems, Sustained skill gems, Wyvern skill gems

{{Item
|rarity_id                               = normal
|name                                    = Oil Barrage
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemOilBarrage
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|intelligence_percent                    = 50
|gem_tags                                = Attack, Shapeshift, Wyvern, AoE, Projectile, Sustained, Channelling
|gem_tier                                = 9
|skill_id                                = OilBarragePlayer
|gem_description                         = Shapeshift into a Wyvern and spit Oil at enemies, creating Oil Ground where the Projectiles land. Consumes Power Charges if possible to instead Channel a sustained barrage of electrified Oil that does not create Oil Ground. Projectiles are fired in sequence, allowing multiple Projectiles to Hit the same target.
|active_skill_name                       = Oil Barrage
|item_class_id_restriction               = Talisman
|equipment_requirement                   = Talisman
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Exposure lowers Total Elemental
Resistances by an additional (0.25-5)%
|quality_type1_breakpoints               = 4.0
|quality_type1_stat1_id                  = skill_base_oil_exposure_-_to_total_elemental_resistance
|quality_type1_stat1_value               = 250
|static_attack_speed_multiplier          = 300
|static_duration                         = 6
|static_stat1_id                         = active_skill_override_turn_duration_ms
|static_stat1_value                      = 200
|static_stat2_id                         = barrage_base_spread_arc_override
|static_stat2_value                      = 25
|static_stat3_id                         = base_is_projectile
|static_stat3_value                      = 1
|static_stat4_id                         = channel_end_duration_as_%_of_attack_time
|static_stat4_value                      = 1000
|static_stat5_id                         = channel_start_duration_as_%_of_attack_time
|static_stat5_value                      = 350
|static_stat6_id                         = check_for_targets_between_initiator_and_projectile_source
|static_stat6_value                      = 1
|static_stat7_id                         = display_attack_time_+%
|static_stat7_value                      = 350
|static_stat8_id                         = electric_spit_maximum_secondary_explosions
|static_stat8_value                      = 10
|static_stat9_id                         = ground_oil_art_variation
|static_stat9_value                      = 2000
|static_stat10_id                        = is_area_damage
|static_stat10_value                     = 1
|static_stat11_id                        = maintain_projectile_direction_when_using_contact_position
|static_stat11_value                     = 1
|static_stat12_id                        = minimum_projectile_target_distance_+
|static_stat12_value                     = 40
|static_stat13_id                        = projectile_ballistic_angle_from_target_distance
|static_stat13_value                     = 1
|static_stat14_id                        = projectile_maximum_downwards_angle_degrees
|static_stat14_value                     = 10
|static_stat15_id                        = projectile_uses_contact_position
|static_stat15_value                     = 1
|static_stat16_id                        = projectiles_barrage
|static_stat16_value                     = 1
|static_stat17_id                        = projectiles_fire_at_ground
|static_stat17_value                     = 1
|static_stat18_id                        = skill_do_not_elapse_channel_time_while_barraging
|static_stat18_value                     = 1
|static_stat19_id                        = base_number_of_projectiles
|static_stat19_value                     = 3
|static_stat20_id                        = active_skill_base_area_of_effect_radius
|static_stat20_value                     = 21
|static_stat21_id                        = base_skill_effect_duration
|static_stat21_value                     = 6000
|static_stat22_id                        = electric_spit_empowered_channel_consume_power_charge_per_X_ms
|static_stat22_value                     = 2000
|static_stat23_id                        = never_ignite
|static_stat23_value                     = 1
|static_stat24_id                        = skill_base_oil_movement_speed_+%_final_to_apply
|static_stat24_value                     = -20
|static_stat25_id                        = skill_base_oil_exposure_-_to_total_elemental_resistance
|static_stat25_value                     = 20
|stat_text                               = Fires 3 Projectiles
Oil spray radius is 2.1 metres
Oil Duration is 6 seconds
Channelling ends after one group of Projectiles
Cannot Ignite
Oil Slows enemy movement speed by 20%
Oil applies Exposure, lowering Total
Elemental Resistances by 20%
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 6
|level1_damage_multiplier                = 90
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 7
|level2_damage_multiplier                = 99
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 8
|level3_damage_multiplier                = 109
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 9
|level4_damage_multiplier                = 119
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 10
|level5_damage_multiplier                = 128
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 11
|level6_damage_multiplier                = 138
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 13
|level7_damage_multiplier                = 147
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 14
|level8_damage_multiplier                = 156
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 16
|level9_damage_multiplier                = 164
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 17
|level10_damage_multiplier               = 172
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 19
|level11_damage_multiplier               = 181
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 21
|level12_damage_multiplier               = 190
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 23
|level13_damage_multiplier               = 199
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 25
|level14_damage_multiplier               = 209
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 28
|level15_damage_multiplier               = 220
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 30
|level16_damage_multiplier               = 231
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 33
|level17_damage_multiplier               = 242
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 35
|level18_damage_multiplier               = 255
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 38
|level19_damage_multiplier               = 267
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 41
|level20_damage_multiplier               = 281
|release_version                         = 0.4.0
}}

Oil Barrage is a wyvern skill.

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Perpetual Charge
|t1_3 = Rapid Attacks I
|t2_1 = Encroaching Ground
|t2_2 = Persistent Ground I
|t2_3 = Potent Exposure
|t3_1 = Gambleshot
|t3_2 = Persistent Ground II
|t3_3 = Retreat II
|t4_1 = Burgeon II
|t4_2 = Projectile Acceleration II
|t4_3 = Rapid Attacks II
|t5_1 = Persistent Ground III
|t5_2 = Projectile Acceleration III
|t5_3 = Retreat III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Empowered Oil Barrage now has You cannot gain Power Charges while using this Skill.
}}
{{Version history table row|0.5.0|
* Mana cost has been reduced by 18%. Empowered Oil Barrage now has a Mana cost per second equivalent to the initial Mana cost of Oil Barrage. Oil Barrage now deals 10% more damage at all levels, while Empowered Oil Barrage now deals 10% less damage at all levels. Empowered Oil Barrage now consumes a power charge every 1.5 seconds to continue channelling (previously every 2 seconds).
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
