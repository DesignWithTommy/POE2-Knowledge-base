# Toxic Growth
source: https://www.poe2wiki.net/wiki/Toxic_Growth
last_edit: 2026-12-09T13:17:28Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Chaos skill gems, Dexterity skill gems, Item tables without results, Plant skill gems, Projectile skill gems, Repeatable skill gems

{{Item
|rarity_id                               = normal
|name                                    = Toxic Growth
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemToxicGrowth
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Attack, AoE, Projectile, Chaos, Repeatable, Plant
|gem_tier                                = 5
|skill_id                                = ToxicGrowthPlayer
|gem_description                         = Fire a rain of Toxic Pustules into the air. The Pustules deal damage on impact, then Detonate after a delay. They can also be Poisoned, causing them to Detonate faster and more violently.
|active_skill_name                       = Toxic Growth
|item_class_id_restriction               = Bow
|equipment_requirement                   = Bow
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Fires +(0-1) Pustules
Limit +(0-1) pustules
|quality_type1_breakpoints               = 10.0
|quality_type1_stat1_id                  = base_number_of_projectiles
|quality_type1_stat1_value               = 100
|quality_type1_stat2_id                  = number_of_poisonbloom_arrow_bloom_allowed
|quality_type1_stat2_value               = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_base_area_of_effect_radius
|static_stat1_value                      = 8
|static_stat2_id                         = active_skill_base_secondary_area_of_effect_radius
|static_stat2_value                      = 45
|static_stat3_id                         = active_skill_projectile_speed_+%_variation_final
|static_stat3_value                      = 150
|static_stat4_id                         = base_is_projectile
|static_stat4_value                      = 1
|static_stat5_id                         = can_perform_skill_while_moving
|static_stat5_value                      = 1
|static_stat6_id                         = disable_visual_hit_effect
|static_stat6_value                      = 1
|static_stat7_id                         = fixed_projectile_spread
|static_stat7_value                      = 100
|static_stat8_id                         = has_modular_projectiles_enabled
|static_stat8_value                      = 1
|static_stat9_id                         = is_area_damage
|static_stat9_value                      = 1
|static_stat10_id                        = movement_speed_+%_final_while_performing_action
|static_stat10_value                     = -70
|static_stat11_id                        = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat11_value                     = 160
|static_stat12_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat12_value                     = 50
|static_stat13_id                        = number_of_projectiles_override
|static_stat13_value                     = 1
|static_stat14_id                        = projectiles_fire_at_ground
|static_stat14_value                     = 1
|static_stat15_id                        = range_backflip_conditional_distance
|static_stat15_value                     = 46
|static_stat16_id                        = base_skill_detonation_time
|static_stat16_value                     = 15000
|static_stat17_id                        = base_number_of_projectiles
|static_stat17_value                     = 4
|static_stat18_id                        = skill_can_fire_arrows
|static_stat18_value                     = 1
|static_stat19_id                        = quality_display_base_number_of_projectiles_is_gem
|static_stat19_value                     = 1
|static_stat20_id                        = number_of_poisonbloom_arrow_bloom_allowed
|static_stat20_value                     = 12
|stat_text                               = Detonation Time is 15 seconds
Fires 5 Pustules
Limit 5 pustules
Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 14
|level1_damage_multiplier                = 20
|level1_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level1_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level1_stat1_value                      = 25
|level1_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level1_stat2_value                      = 1
|level1_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level1_stat3_value                      = 17
|level1_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level1_stat4_value                      = 15
|level1_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level1_stat5_value                      = 2
|level1_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level1_stat6_value                      = 300
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 16
|level2_damage_multiplier                = 22
|level2_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level2_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level2_stat1_value                      = 25
|level2_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level2_stat2_value                      = 1
|level2_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level2_stat3_value                      = 31
|level2_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level2_stat4_value                      = 15
|level2_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level2_stat5_value                      = 3
|level2_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level2_stat6_value                      = 300
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 19
|level3_damage_multiplier                = 24
|level3_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level3_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level3_stat1_value                      = 50
|level3_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level3_stat2_value                      = 2
|level3_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level3_stat3_value                      = 53
|level3_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level3_stat4_value                      = 15
|level3_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level3_stat5_value                      = 5
|level3_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level3_stat6_value                      = 300
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 21
|level4_damage_multiplier                = 26
|level4_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level4_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level4_stat1_value                      = 100
|level4_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level4_stat2_value                      = 4
|level4_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level4_stat3_value                      = 85
|level4_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level4_stat4_value                      = 15
|level4_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level4_stat5_value                      = 9
|level4_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level4_stat6_value                      = 300
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 24
|level5_damage_multiplier                = 28
|level5_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level5_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level5_stat1_value                      = 150
|level5_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level5_stat2_value                      = 6
|level5_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level5_stat3_value                      = 127
|level5_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level5_stat4_value                      = 15
|level5_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level5_stat5_value                      = 12
|level5_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level5_stat6_value                      = 300
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 27
|level6_damage_multiplier                = 31
|level6_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level6_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level6_stat1_value                      = 200
|level6_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level6_stat2_value                      = 8
|level6_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level6_stat3_value                      = 182
|level6_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level6_stat4_value                      = 15
|level6_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level6_stat5_value                      = 19
|level6_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level6_stat6_value                      = 300
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 30
|level7_damage_multiplier                = 33
|level7_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level7_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level7_stat1_value                      = 300
|level7_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level7_stat2_value                      = 12
|level7_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level7_stat3_value                      = 258
|level7_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level7_stat4_value                      = 15
|level7_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level7_stat5_value                      = 26
|level7_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level7_stat6_value                      = 300
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 34
|level8_damage_multiplier                = 35
|level8_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level8_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level8_stat1_value                      = 425
|level8_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level8_stat2_value                      = 17
|level8_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level8_stat3_value                      = 359
|level8_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level8_stat4_value                      = 15
|level8_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level8_stat5_value                      = 36
|level8_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level8_stat6_value                      = 300
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 38
|level9_damage_multiplier                = 36
|level9_stat_text                        = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level9_stat1_id                         = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level9_stat1_value                      = 600
|level9_stat2_id                         = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level9_stat2_value                      = 24
|level9_stat3_id                         = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level9_stat3_value                      = 491
|level9_stat4_id                         = toxic_pustule_max_additional_burst_base_radius_+
|level9_stat4_value                      = 15
|level9_stat5_id                         = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level9_stat5_value                      = 49
|level9_stat6_id                         = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level9_stat6_value                      = 300
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 41
|level10_damage_multiplier               = 38
|level10_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level10_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level10_stat1_value                     = 825
|level10_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level10_stat2_value                     = 33
|level10_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level10_stat3_value                     = 667
|level10_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level10_stat4_value                     = 15
|level10_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level10_stat5_value                     = 66
|level10_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level10_stat6_value                     = 300
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 46
|level11_damage_multiplier               = 40
|level11_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level11_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level11_stat1_value                     = 1075
|level11_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level11_stat2_value                     = 43
|level11_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level11_stat3_value                     = 895
|level11_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level11_stat4_value                     = 15
|level11_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level11_stat5_value                     = 89
|level11_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level11_stat6_value                     = 300
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 50
|level12_damage_multiplier               = 42
|level12_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level12_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level12_stat1_value                     = 1425
|level12_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level12_stat2_value                     = 57
|level12_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level12_stat3_value                     = 1190
|level12_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level12_stat4_value                     = 15
|level12_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level12_stat5_value                     = 119
|level12_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level12_stat6_value                     = 300
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 55
|level13_damage_multiplier               = 44
|level13_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level13_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level13_stat1_value                     = 1900
|level13_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level13_stat2_value                     = 76
|level13_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level13_stat3_value                     = 1574
|level13_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level13_stat4_value                     = 15
|level13_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level13_stat5_value                     = 157
|level13_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level13_stat6_value                     = 300
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 60
|level14_damage_multiplier               = 47
|level14_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level14_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level14_stat1_value                     = 2475
|level14_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level14_stat2_value                     = 99
|level14_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level14_stat3_value                     = 2064
|level14_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level14_stat4_value                     = 15
|level14_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level14_stat5_value                     = 206
|level14_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level14_stat6_value                     = 300
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 65
|level15_damage_multiplier               = 49
|level15_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level15_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level15_stat1_value                     = 3225
|level15_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level15_stat2_value                     = 129
|level15_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level15_stat3_value                     = 2697
|level15_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level15_stat4_value                     = 15
|level15_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level15_stat5_value                     = 270
|level15_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level15_stat6_value                     = 300
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 71
|level16_damage_multiplier               = 51
|level16_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level16_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level16_stat1_value                     = 4200
|level16_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level16_stat2_value                     = 168
|level16_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level16_stat3_value                     = 3512
|level16_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level16_stat4_value                     = 15
|level16_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level16_stat5_value                     = 351
|level16_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level16_stat6_value                     = 300
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 77
|level17_damage_multiplier               = 54
|level17_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level17_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level17_stat1_value                     = 5450
|level17_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level17_stat2_value                     = 218
|level17_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level17_stat3_value                     = 4552
|level17_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level17_stat4_value                     = 15
|level17_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level17_stat5_value                     = 455
|level17_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level17_stat6_value                     = 300
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 84
|level18_damage_multiplier               = 57
|level18_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level18_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level18_stat1_value                     = 7050
|level18_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level18_stat2_value                     = 282
|level18_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level18_stat3_value                     = 5872
|level18_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level18_stat4_value                     = 15
|level18_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level18_stat5_value                     = 588
|level18_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level18_stat6_value                     = 300
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 90
|level19_damage_multiplier               = 59
|level19_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level19_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level19_stat1_value                     = 9075
|level19_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level19_stat2_value                     = 363
|level19_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level19_stat3_value                     = 7555
|level19_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level19_stat4_value                     = 15
|level19_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level19_stat5_value                     = 755
|level19_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level19_stat6_value                     = 300
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 98
|level20_damage_multiplier               = 62
|level20_stat_text                       = Stored Poison adds up to 1.5 metres to base explosion radius
Stored Poison grants up to 300% more explosion Damage
|level20_stat1_id                        = pustules_grow_as_though_dealing_X_poison_damage_per_minute_when_wet
|level20_stat1_value                     = 11650
|level20_stat2_id                        = toxic_pustule_duration_expires_1%_faster_per_x_stored_poison_damage_multiplied_by_sixty
|level20_stat2_value                     = 466
|level20_stat3_id                        = toxic_pustule_burst_base_radius_+1_per_x_stored_poison
|level20_stat3_value                     = 9691
|level20_stat4_id                        = toxic_pustule_max_additional_burst_base_radius_+
|level20_stat4_value                     = 15
|level20_stat5_id                        = toxic_pustule_burst_1%_more_damage_per_x_stored_poison
|level20_stat5_value                     = 969
|level20_stat6_id                        = toxic_pustule_max_burst_damage_+%_final_from_stored_poison
|level20_stat6_value                     = 300
|release_version                         = 0.1.0
}}
Toxic Growth is a bow chaos projectile attack skill. The user fires several arrows skyward that land on the ground and leave toxic pustules. These pustules explode after a duration to deal damage and can be poisoned to have them explode earlier with more damage and area.

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Corrosion
|t1_2 = Escalating Poison
|t1_3 = Magnified Area I
|t2_1 = Deadly Poison I
|t2_2 = Overreach
|t3_1 = Alignment I
|t3_2 = Close Combat I
|t3_3 = Longshot II
|t4_1 = Alignment II
|t4_2 = Deadly Poison II
|t4_3 = Short Fuse II
|t5_1 = Chaos Mastery
|t5_2 = Close Combat II
|t5_3 = Long Fuse II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now fires 4 Pustules (previously 5) with a limit of 12 (previously 5).
* Also now has a mana cost of 16-64 (previously 24-98).
* The Pustule Explosion now Deals 45-93% Attack Damage at gem levels 5-20 (previously 46-100%).
* Quality now grants 0-20% more magnitude of Poisons inflicted (Fires +0-1 Pustule and Limit +0-1 Pustule).
* The Pustule Explosion has been changed to allow for smoother progression when gaining gem levels.
* Previously the per level poison damage required for the pustules to detonate faster could result in players forgoing levelling up their Toxic Growth as pustules would take too long to Detonate. While this can still occur this has been significantly improved.
}}
{{Version history table row|0.5.0|
* Now fires 5 Pustules (previously 4), with a Limit of 5 Pustules (previously 12). Quality now grants Fires +0-1 Pustule and Limit +0-1 Pustule (previously +0-2 and +0-2).
}}
{{Version history table row|0.4.0|
* Toxic Growth: Now has Limit 12 Pustules (previously 8). Now fires 4 Pustules (previously 8). Now has 100% of base Attack Speed (previously 80%).
}}
{{Version history table row|0.3.0|
* Toxic Growth: Pustules now deal 46-100% Attack Damage at Gem levels 5-20 (previously 42% at all Gem levels). Now a rain Skill, and no longer causes you to leap into the air on use. Now has the Barrageable tag. No longer has +0.7 seconds to Total Attack Time, and now has an Attack Speed of 80% of base.
}}
{{Version history table row|0.2.0d|
* Fix a bug where Toxic Growth could not be supported by Overabundance I.
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Toxic Growth now requires more Stored Poison to reach maximum Radius and Damage, and more Stored Poison to expire faster. Pustule Duration time is now 15 seconds (previously 6). Stored Poison now adds up to +1.5 metres to base Explosion Radius (previously +1). Now Fires 6 Arrows (previously 8), and Quality now provides Fires +0-2 Arrows and +0-2 Pustules (previously +0-3 Projectiels). Now has a limit of 6 Pustules.
* The jumps performed when using Escape Shot and Toxic Growth now allow you to jump over enemies and small amounts of terrain. Vaulting Impact will also receive this change at a later date.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
