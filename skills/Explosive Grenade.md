# Explosive Grenade
source: https://www.poe2wiki.net/wiki/Explosive_Grenade
last_edit: 2026-12-09T13:19:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Detonator skill gems, Fire skill gems, Grenade skill gems, Item tables without results, Projectile skill gems

{{Item
|rarity_id                               = normal
|name                                    = Explosive Grenade
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemExplosiveGrenade
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|dexterity_percent                       = 50
|gem_tags                                = Attack, AoE, Projectile, Grenade, Fire, Detonator
|gem_tier                                = 1
|skill_id                                = ExplosiveGrenadePlayer
|gem_description                         = Fire a bouncing Grenade that unleashes a devastating fiery blast when its fuse expires.
|active_skill_name                       = Explosive Grenade
|item_class_id_restriction               = Crossbow
|equipment_requirement                   = Crossbow
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% increased Cooldown Recovery Rate
|quality_type1_stat1_id                  = base_cooldown_speed_+%
|quality_type1_stat1_value               = 1000
|static_stored_uses                      = 3
|static_cooldown                         = 5
|static_attack_speed_multiplier          = 75
|static_stat1_id                         = action_allowed_queue_time_override_ms
|static_stat1_value                      = 1000
|static_stat2_id                         = action_can_be_used_in_aiming_stance
|static_stat2_value                      = 1
|static_stat3_id                         = action_required_target_facing_angle_tolerance_degrees
|static_stat3_value                      = 90
|static_stat4_id                         = active_skill_projectile_speed_+%_variation_final_if_multiple_projectiles
|static_stat4_value                      = 15
|static_stat5_id                         = ballistic_projectiles_always_bounce
|static_stat5_value                      = 1
|static_stat6_id                         = base_is_projectile
|static_stat6_value                      = 1
|static_stat7_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat7_value                      = 1
|static_stat8_id                         = can_perform_skill_while_moving
|static_stat8_value                      = 1
|static_stat9_id                         = fixed_projectile_spread
|static_stat9_value                      = 30
|static_stat10_id                        = is_area_damage
|static_stat10_value                     = 1
|static_stat11_id                        = movement_speed_+%_final_while_performing_action
|static_stat11_value                     = -70
|static_stat12_id                        = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat12_value                     = 160
|static_stat13_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat13_value                     = 50
|static_stat14_id                        = projectile_ballistic_angle_from_reference_event
|static_stat14_value                     = 1
|static_stat15_id                        = projectile_uses_contact_direction
|static_stat15_value                     = 1
|static_stat16_id                        = projectile_uses_contact_position
|static_stat16_value                     = 1
|static_stat17_id                        = base_skill_detonation_time
|static_stat17_value                     = 3000
|static_stat18_id                        = active_skill_base_physical_damage_%_to_convert_to_fire
|static_stat18_value                     = 80
|static_stat19_id                        = consume_X_heat_on_skill_use
|static_stat19_value                     = 15
|static_stat20_id                        = active_skill_all_damage_%_as_fire_if_heat_is_consumed
|static_stat20_value                     = 50
|static_stat21_id                        = projectiles_cannot_fork
|static_stat21_value                     = 1
|stat_text                               = Detonation Time is 3 seconds
Converts 80% of Physical damage to Fire damage
Consumes 15 Heat if possible to
Gain 50% of damage as Fire damage
Explosion radius is (2-2.4) metres
Projectiles cannot Fork
|level1                                  = 1
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 10
|level1_damage_multiplier                = 215
|level1_stat_text                        = Explosion radius is 2 metres
|level1_stat1_id                         = active_skill_base_area_of_effect_radius
|level1_stat1_value                      = 20
|level2                                  = 2
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_dexterity_requirement            = 0
|level2_cost_amounts                     = 11
|level2_damage_multiplier                = 237
|level2_stat_text                        = Explosion radius is 2 metres
|level2_stat1_id                         = active_skill_base_area_of_effect_radius
|level2_stat1_value                      = 20
|level3                                  = 3
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_dexterity_requirement            = 9
|level3_cost_amounts                     = 13
|level3_damage_multiplier                = 262
|level3_stat_text                        = Explosion radius is 2 metres
|level3_stat1_id                         = active_skill_base_area_of_effect_radius
|level3_stat1_value                      = 20
|level4                                  = 4
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_dexterity_requirement            = 13
|level4_cost_amounts                     = 15
|level4_damage_multiplier                = 287
|level4_stat_text                        = Explosion radius is 2.1 metres
|level4_stat1_id                         = active_skill_base_area_of_effect_radius
|level4_stat1_value                      = 21
|level5                                  = 5
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_dexterity_requirement            = 17
|level5_cost_amounts                     = 17
|level5_damage_multiplier                = 312
|level5_stat_text                        = Explosion radius is 2.1 metres
|level5_stat1_id                         = active_skill_base_area_of_effect_radius
|level5_stat1_value                      = 21
|level6                                  = 6
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_dexterity_requirement            = 20
|level6_cost_amounts                     = 19
|level6_damage_multiplier                = 338
|level6_stat_text                        = Explosion radius is 2.1 metres
|level6_stat1_id                         = active_skill_base_area_of_effect_radius
|level6_stat1_value                      = 21
|level7                                  = 7
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_dexterity_requirement            = 24
|level7_cost_amounts                     = 21
|level7_damage_multiplier                = 365
|level7_stat_text                        = Explosion radius is 2.1 metres
|level7_stat1_id                         = active_skill_base_area_of_effect_radius
|level7_stat1_value                      = 21
|level8                                  = 8
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_dexterity_requirement            = 28
|level8_cost_amounts                     = 23
|level8_damage_multiplier                = 391
|level8_stat_text                        = Explosion radius is 2.1 metres
|level8_stat1_id                         = active_skill_base_area_of_effect_radius
|level8_stat1_value                      = 21
|level9                                  = 9
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_dexterity_requirement            = 32
|level9_cost_amounts                     = 26
|level9_damage_multiplier                = 415
|level9_stat_text                        = Explosion radius is 2.2 metres
|level9_stat1_id                         = active_skill_base_area_of_effect_radius
|level9_stat1_value                      = 22
|level10                                 = 10
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_dexterity_requirement           = 37
|level10_cost_amounts                    = 29
|level10_damage_multiplier               = 441
|level10_stat_text                       = Explosion radius is 2.2 metres
|level10_stat1_id                        = active_skill_base_area_of_effect_radius
|level10_stat1_value                     = 22
|level11                                 = 11
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_dexterity_requirement           = 41
|level11_cost_amounts                    = 32
|level11_damage_multiplier               = 470
|level11_stat_text                       = Explosion radius is 2.2 metres
|level11_stat1_id                        = active_skill_base_area_of_effect_radius
|level11_stat1_value                     = 22
|level12                                 = 12
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_dexterity_requirement           = 46
|level12_cost_amounts                    = 35
|level12_damage_multiplier               = 501
|level12_stat_text                       = Explosion radius is 2.2 metres
|level12_stat1_id                        = active_skill_base_area_of_effect_radius
|level12_stat1_value                     = 22
|level13                                 = 13
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_dexterity_requirement           = 51
|level13_cost_amounts                    = 38
|level13_damage_multiplier               = 535
|level13_stat_text                       = Explosion radius is 2.3 metres
|level13_stat1_id                        = active_skill_base_area_of_effect_radius
|level13_stat1_value                     = 23
|level14                                 = 14
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_dexterity_requirement           = 57
|level14_cost_amounts                    = 41
|level14_damage_multiplier               = 572
|level14_stat_text                       = Explosion radius is 2.3 metres
|level14_stat1_id                        = active_skill_base_area_of_effect_radius
|level14_stat1_value                     = 23
|level15                                 = 15
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_dexterity_requirement           = 62
|level15_cost_amounts                    = 45
|level15_damage_multiplier               = 613
|level15_stat_text                       = Explosion radius is 2.3 metres
|level15_stat1_id                        = active_skill_base_area_of_effect_radius
|level15_stat1_value                     = 23
|level16                                 = 16
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_dexterity_requirement           = 64
|level16_cost_amounts                    = 49
|level16_damage_multiplier               = 657
|level16_stat_text                       = Explosion radius is 2.3 metres
|level16_stat1_id                        = active_skill_base_area_of_effect_radius
|level16_stat1_value                     = 23
|level17                                 = 17
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_dexterity_requirement           = 70
|level17_cost_amounts                    = 53
|level17_damage_multiplier               = 705
|level17_stat_text                       = Explosion radius is 2.3 metres
|level17_stat1_id                        = active_skill_base_area_of_effect_radius
|level17_stat1_value                     = 23
|level18                                 = 18
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_dexterity_requirement           = 75
|level18_cost_amounts                    = 58
|level18_damage_multiplier               = 757
|level18_stat_text                       = Explosion radius is 2.4 metres
|level18_stat1_id                        = active_skill_base_area_of_effect_radius
|level18_stat1_value                     = 24
|level19                                 = 19
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_dexterity_requirement           = 80
|level19_cost_amounts                    = 63
|level19_damage_multiplier               = 815
|level19_stat_text                       = Explosion radius is 2.4 metres
|level19_stat1_id                        = active_skill_base_area_of_effect_radius
|level19_stat1_value                     = 24
|level20                                 = 20
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_dexterity_requirement           = 86
|level20_cost_amounts                    = 68
|level20_damage_multiplier               = 878
|level20_stat_text                       = Explosion radius is 2.4 metres
|level20_stat1_id                        = active_skill_base_area_of_effect_radius
|level20_stat1_value                     = 24
|release_version                         = 0.1.0
}}

Explosive Grenade is a grenade skill that requires a crossbow. It fires a grenade projectile that explodes after the fuse duration, dealing damage in an area. This skill can consume Heat to gain extra fire damage.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Explosion
radius
  |c1_header          = Explosion radius is x metres
  |c1_pattern_extract = Explosion radius is (%d+%.*%d*) metres
  |c1_pattern_value   = %s
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Fire Attunement
|t1_2 = Magnified Area I
|t1_3 = Multishot I
|t2_1 = Adhesive Grenades I
|t2_2 = Multishot II
|t2_3 = Short Fuse I
|t3_1 = Adhesive Grenades II
|t3_2 = Cooldown Recovery I
|t3_3 = Deliberation
|t4_1 = Long Fuse I
|t4_2 = Payload
|t4_3 = Short Fuse II
|t5_1 = Fire Penetration II
|t5_2 = Long Fuse II
|t5_3 = Second Wind III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now consumes 5 heat (previously 15).
}}
{{Version history table row|0.3.0|
* Explosive Grenade consumes 15 Heat to gain 50% of damage as fire damage.
* Removed "Duration" gem tag. {{undocumented}}}}
{{Version history table row|0.2.0b|
* Explosive Grenade and Voltaic Grenade Cooldowns have been lowered to 5 seconds.
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Explosive Grenade cooldown is now 7 seconds (previously 3 seconds). Now has an Explosion Radius of 2-2.4 metres at Gem levels 1-20 (previously 1.8-2.4). Now has a Detonation Time of 3 seconds (previously 2.5 seconds).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
