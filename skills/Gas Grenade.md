# Gas Grenade
source: https://www.poe2wiki.net/wiki/Gas_Grenade
last_edit: 2026-12-09T13:21:10Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Chaos skill gems, Duration skill gems, Fire skill gems, Grenade skill gems, Item tables without results, Projectile skill gems

{{Item
|rarity_id                               = normal
|name                                    = Gas Grenade
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemGasGrenade
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|dexterity_percent                       = 50
|gem_tags                                = Attack, AoE, Projectile, Grenade, Fire, Chaos, Duration
|gem_tier                                = 5
|skill_id                                = ToxicGrenadePlayer
|gem_description                         = Fire a bouncing Grenade that causes a burst of Poison gas when its fuse expires, damaging enemies and leaving behind a growing Poison cloud. Burning effects or Detonator skills will cause the cloud to explode in a fiery blast.
|active_skill_name                       = Gas Grenade
|item_class_id_restriction               = Crossbow
|equipment_requirement                   = Crossbow
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% increased Cooldown Recovery Rate
|quality_type1_stat1_id                  = base_cooldown_speed_+%
|quality_type1_stat1_value               = 1000
|static_stored_uses                      = 3
|static_cooldown                         = 3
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
|static_stat17_id                        = projectiles_cannot_fork
|static_stat17_value                     = 1
|static_stat18_id                        = visual_hit_effect_physical_is_green
|static_stat18_value                     = 1
|static_stat19_id                        = base_skill_detonation_time
|static_stat19_value                     = 2000
|static_stat20_id                        = quality_display_active_skill_ground_effect_area_of_effect_+%_final_per_second_max_is_gem
|static_stat20_value                     = 1
|stat_text                               = {{c|gem|Impact}}
Detonation Time is 2 seconds
Impact radius is (1.4-2) metres

{{c|gem|Poison Cloud}}
Limit 6 Poison Clouds
Does not Hit, but Poisons enemies as though Hitting them
Gains 20% more Radius per second, up to a maximum of 80%
Cloud Duration is 6 seconds
Cloud radius is (1.5-2) meters

{{c|gem|Explosion}}
Converts 100% of Physical Damage to Fire Damage
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 12
|level1_damage_multiplier                = 40
|level1_stat_text                        = Impact radius is 1.4 metres
|level1_stat1_id                         = active_skill_base_area_of_effect_radius
|level1_stat1_value                      = 14
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_dexterity_requirement            = 0
|level2_cost_amounts                     = 14
|level2_damage_multiplier                = 44
|level2_stat_text                        = Impact radius is 1.4 metres
|level2_stat1_id                         = active_skill_base_area_of_effect_radius
|level2_stat1_value                      = 14
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_dexterity_requirement            = 9
|level3_cost_amounts                     = 16
|level3_damage_multiplier                = 49
|level3_stat_text                        = Impact radius is 1.4 metres
|level3_stat1_id                         = active_skill_base_area_of_effect_radius
|level3_stat1_value                      = 14
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_dexterity_requirement            = 13
|level4_cost_amounts                     = 19
|level4_damage_multiplier                = 53
|level4_stat_text                        = Impact radius is 1.5 metres
|level4_stat1_id                         = active_skill_base_area_of_effect_radius
|level4_stat1_value                      = 15
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_dexterity_requirement            = 17
|level5_cost_amounts                     = 21
|level5_damage_multiplier                = 58
|level5_stat_text                        = Impact radius is 1.5 metres
|level5_stat1_id                         = active_skill_base_area_of_effect_radius
|level5_stat1_value                      = 15
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_dexterity_requirement            = 20
|level6_cost_amounts                     = 24
|level6_damage_multiplier                = 63
|level6_stat_text                        = Impact radius is 1.5 metres
|level6_stat1_id                         = active_skill_base_area_of_effect_radius
|level6_stat1_value                      = 15
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_dexterity_requirement            = 24
|level7_cost_amounts                     = 27
|level7_damage_multiplier                = 68
|level7_stat_text                        = Impact radius is 1.6 metres
|level7_stat1_id                         = active_skill_base_area_of_effect_radius
|level7_stat1_value                      = 16
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_dexterity_requirement            = 28
|level8_cost_amounts                     = 30
|level8_damage_multiplier                = 73
|level8_stat_text                        = Impact radius is 1.6 metres
|level8_stat1_id                         = active_skill_base_area_of_effect_radius
|level8_stat1_value                      = 16
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_dexterity_requirement            = 32
|level9_cost_amounts                     = 33
|level9_damage_multiplier                = 77
|level9_stat_text                        = Impact radius is 1.6 metres
|level9_stat1_id                         = active_skill_base_area_of_effect_radius
|level9_stat1_value                      = 16
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_dexterity_requirement           = 37
|level10_cost_amounts                    = 36
|level10_damage_multiplier               = 82
|level10_stat_text                       = Impact radius is 1.7 metres
|level10_stat1_id                        = active_skill_base_area_of_effect_radius
|level10_stat1_value                     = 17
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_dexterity_requirement           = 41
|level11_cost_amounts                    = 40
|level11_damage_multiplier               = 87
|level11_stat_text                       = Impact radius is 1.7 metres
|level11_stat1_id                        = active_skill_base_area_of_effect_radius
|level11_stat1_value                     = 17
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_dexterity_requirement           = 46
|level12_cost_amounts                    = 44
|level12_damage_multiplier               = 93
|level12_stat_text                       = Impact radius is 1.7 metres
|level12_stat1_id                        = active_skill_base_area_of_effect_radius
|level12_stat1_value                     = 17
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_dexterity_requirement           = 51
|level13_cost_amounts                    = 48
|level13_damage_multiplier               = 100
|level13_stat_text                       = Impact radius is 1.8 metres
|level13_stat1_id                        = active_skill_base_area_of_effect_radius
|level13_stat1_value                     = 18
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_dexterity_requirement           = 57
|level14_cost_amounts                    = 53
|level14_damage_multiplier               = 106
|level14_stat_text                       = Impact radius is 1.8 metres
|level14_stat1_id                        = active_skill_base_area_of_effect_radius
|level14_stat1_value                     = 18
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_dexterity_requirement           = 62
|level15_cost_amounts                    = 57
|level15_damage_multiplier               = 114
|level15_stat_text                       = Impact radius is 1.8 metres
|level15_stat1_id                        = active_skill_base_area_of_effect_radius
|level15_stat1_value                     = 18
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_dexterity_requirement           = 64
|level16_cost_amounts                    = 63
|level16_damage_multiplier               = 122
|level16_stat_text                       = Impact radius is 1.9 metres
|level16_stat1_id                        = active_skill_base_area_of_effect_radius
|level16_stat1_value                     = 19
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_dexterity_requirement           = 70
|level17_cost_amounts                    = 68
|level17_damage_multiplier               = 131
|level17_stat_text                       = Impact radius is 1.9 metres
|level17_stat1_id                        = active_skill_base_area_of_effect_radius
|level17_stat1_value                     = 19
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_dexterity_requirement           = 75
|level18_cost_amounts                    = 74
|level18_damage_multiplier               = 141
|level18_stat_text                       = Impact radius is 1.9 metres
|level18_stat1_id                        = active_skill_base_area_of_effect_radius
|level18_stat1_value                     = 19
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_dexterity_requirement           = 80
|level19_cost_amounts                    = 80
|level19_damage_multiplier               = 152
|level19_stat_text                       = Impact radius is 2 metres
|level19_stat1_id                        = active_skill_base_area_of_effect_radius
|level19_stat1_value                     = 20
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_dexterity_requirement           = 86
|level20_cost_amounts                    = 86
|level20_damage_multiplier               = 163
|level20_stat_text                       = Impact radius is 2 metres
|level20_stat1_id                        = active_skill_base_area_of_effect_radius
|level20_stat1_value                     = 20
|release_version                         = 0.1.0
}}

Gas Grenade is a grenade skill that requires a crossbow. It fires a grenade projectile that explodes after the fuse duration, dealing damage in an area and releasing an expanding poison cloud. The gas cloud can be detonated with burning damage or Detonator skills to deal fire damage.

## Skill functions and interactions
* Gas clouds are considered to be a ground effect and ignores chance to hit/accuracy.
* Has a limit of 6 Poison Clouds, this however can be bypassed with the Persistent Ground support gem (Ground Surfaces created by Supported Skills cannot be destroyed except by expiring).
* The skill has two portions, the grenade explosion itself which deals AoE hit damage and the Gas Clouds, which apply Fake Hits.

## Gem level progression
{{Skill progression
|c1_abbr              = Impact
Radius
  |c1_header          = Impact radius is x metres
  |c1_pattern_extract = Impact radius is (%d+%.*%d*) metres
  |c1_pattern_value   = %s
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Corrosion
|t1_2 = Magnified Area I
|t1_3 = Prolonged Duration I
|t2_1 = Bursting Plague
|t2_2 = Commiserate
|t2_3 = Second Wind I
|t3_1 = Cooldown Recovery I
|t3_2 = Magnified Area II
|t3_3 = Persistent Ground II
|t4_1 = Cooldown Recovery II
|t4_2 = Fire Exposure
|t5_1 = Fire Mastery
|t5_2 = Long Fuse II
|t5_3 = Persistent Ground III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has a base Radius of 1.8 metres at all gem levels (previously 1.4-2 metres).
* Now gains additional Cooldown charges as it levels, scaling up to 6 Cooldown charges at gem level 20 (previously 3 at all gem levels).
* Poison Clouds now expand quicker, and to a larger Area of Effect based on gem level.
* The Explosion now deals 261-735% Attack Damage at gem levels 5-20 (previously 218-612%), and the Gas Cloud now deals 232-779% Attack Damage (previously 218-612%).
}}
{{Version history table row|0.3.0|
* No longer has special behaviour causing it to detonate as soon as it stops bouncing. Instead it strictly obeys its detonation time like other Grenades.
* Gas cloud damage per second is now affected by critical hits.{{Undocumented}}
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Gas Arrow, Gas Grenades and Decompose now have a limit of 6 Poison Clouds.
* Skills with Expanding ground effects were unintentionally scaling radius over time instead of area of effect. They still scale the radius, though we have updated the descriptions and lowered the values on many of the affected skills:
** The Poison Cloud on Gas Arrow, Gas Grenade and Decompose now gain 20% more Radius per second, up to a maximum of 80% (all previously 50%, up to a maximum of 200%).
}}
{{Version history table row|0.1.0b|
* Gas Grenade's explosion base damage has been reduced to 150%-468% at gem level 1-20 (previously 240%-749%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
