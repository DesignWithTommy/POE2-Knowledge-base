# Tornado Shot
source: https://www.poe2wiki.net/wiki/Tornado_Shot
last_edit: 2026-06-01T11:14:38Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Dexterity skill gems, Duration skill gems, Item tables without results, Pages with broken item links, Physical skill gems, Projectile skill gems, Repeatable skill gems, Wind skill gems

{{Item
|rarity_id                               = normal
|name                                    = Tornado Shot
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemTornadoShot
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Attack, AoE, Projectile, Physical, Duration, Repeatable, Wind
|gem_tier                                = 11
|skill_id                                = TornadoShotPlayer
|gem_description                         = Fire a skyward shot that whips up a Tornado where it lands, dealing Physical damage over time and Hindering enemies standing in it. Arrows, thrown Spears and Crossbow bolts fired at the Tornado are sucked into it, causing the Tornado to spit out a ring of copied Projectiles. Copied Projectiles cannot be copied again, even by further Tornados.
|active_skill_name                       = Tornado Shot
|item_class_id_restriction               = Bow
|equipment_requirement                   = Bow
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Copied Projectiles deal +(0.75-15)% more damage
|quality_type1_breakpoints               = 1.3333333333333333
|quality_type1_stat1_id                  = tornado_shot_projectile_damage_+%_final
|quality_type1_stat1_value               = 750
|static_attack_speed_multiplier          = 120
|static_stat1_id                         = active_skill_base_secondary_area_of_effect_radius
|static_stat1_value                      = 30
|static_stat2_id                         = base_is_projectile
|static_stat2_value                      = 1
|static_stat3_id                         = base_number_of_tornado_shots_allowed
|static_stat3_value                      = 1
|static_stat4_id                         = can_perform_skill_while_moving
|static_stat4_value                      = 1
|static_stat5_id                         = console_cast_on_self_custom_range
|static_stat5_value                      = 10
|static_stat6_id                         = has_modular_projectiles_enabled
|static_stat6_value                      = 1
|static_stat7_id                         = is_area_damage
|static_stat7_value                      = 1
|static_stat8_id                         = movement_speed_+%_final_while_performing_action
|static_stat8_value                      = -70
|static_stat9_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat9_value                      = 160
|static_stat10_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat10_value                     = 50
|static_stat11_id                        = quality_display_tornado_shot_is_gem
|static_stat11_value                     = 1
|static_stat12_id                        = skill_can_fire_arrows
|static_stat12_value                     = 1
|static_stat13_id                        = active_skill_base_area_of_effect_radius
|static_stat13_value                     = 10
|stat_text                               = Impact radius is 1 metre
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 13
|level1_damage_multiplier                = 50
|level1_stat1_id                         = tornado_shot_number_of_hits_allowed
|level1_stat1_value                      = 5
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 15
|level2_damage_multiplier                = 55
|level2_stat1_id                         = tornado_shot_number_of_hits_allowed
|level2_stat1_value                      = 5
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 17
|level3_damage_multiplier                = 60
|level3_stat1_id                         = tornado_shot_number_of_hits_allowed
|level3_stat1_value                      = 5
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 19
|level4_damage_multiplier                = 66
|level4_stat1_id                         = tornado_shot_number_of_hits_allowed
|level4_stat1_value                      = 5
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 22
|level5_damage_multiplier                = 71
|level5_stat1_id                         = tornado_shot_number_of_hits_allowed
|level5_stat1_value                      = 5
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 25
|level6_damage_multiplier                = 77
|level6_stat1_id                         = tornado_shot_number_of_hits_allowed
|level6_stat1_value                      = 6
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 28
|level7_damage_multiplier                = 82
|level7_stat1_id                         = tornado_shot_number_of_hits_allowed
|level7_stat1_value                      = 6
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 31
|level8_damage_multiplier                = 87
|level8_stat1_id                         = tornado_shot_number_of_hits_allowed
|level8_stat1_value                      = 6
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 34
|level9_damage_multiplier                = 91
|level9_stat1_id                         = tornado_shot_number_of_hits_allowed
|level9_stat1_value                      = 6
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 37
|level10_damage_multiplier               = 96
|level10_stat1_id                        = tornado_shot_number_of_hits_allowed
|level10_stat1_value                     = 6
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 41
|level11_damage_multiplier               = 101
|level11_stat1_id                        = tornado_shot_number_of_hits_allowed
|level11_stat1_value                     = 7
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 45
|level12_damage_multiplier               = 106
|level12_stat1_id                        = tornado_shot_number_of_hits_allowed
|level12_stat1_value                     = 7
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 50
|level13_damage_multiplier               = 111
|level13_stat1_id                        = tornado_shot_number_of_hits_allowed
|level13_stat1_value                     = 7
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 54
|level14_damage_multiplier               = 116
|level14_stat1_id                        = tornado_shot_number_of_hits_allowed
|level14_stat1_value                     = 7
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 59
|level15_damage_multiplier               = 122
|level15_stat1_id                        = tornado_shot_number_of_hits_allowed
|level15_stat1_value                     = 7
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 64
|level16_damage_multiplier               = 128
|level16_stat1_id                        = tornado_shot_number_of_hits_allowed
|level16_stat1_value                     = 8
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 70
|level17_damage_multiplier               = 135
|level17_stat1_id                        = tornado_shot_number_of_hits_allowed
|level17_stat1_value                     = 8
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 76
|level18_damage_multiplier               = 141
|level18_stat1_id                        = tornado_shot_number_of_hits_allowed
|level18_stat1_value                     = 8
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 82
|level19_damage_multiplier               = 149
|level19_stat1_id                        = tornado_shot_number_of_hits_allowed
|level19_stat1_value                     = 8
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 88
|level20_damage_multiplier               = 156
|level20_stat1_id                        = tornado_shot_number_of_hits_allowed
|level20_stat1_value                     = 8
|release_version                         = 0.1.0
}}

Tornado Shot is a projectile attack skill which requires a bow.

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Overabundance I
|t1_2 = Prolonged Duration I
|t1_3 = Slow Potency
|t2_1 = Durability
|t2_2 = Maim
|t3_1 = Magnified Area II
|t3_2 = Prolonged Duration II
|t4_1 = Efficiency II
|t4_2 = Overabundance II
|t5_1 = Blind II
|t5_2 = Elemental Armament III
|t5_3 = Physical Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Added Wind type to the following Skills: Twister, Whirling Slash, Wind Blast, Wing Blast, Whirlwind Lance, Wind Serpent's Fury, Tornado, Tornado Shot, the Projectiles created by Staggering Palm
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0e|
* Tornado Shot now has a maximum Tornado duration of 15 seconds at all Gem levels (previously 7-7.9 at Gem levels 11-20).
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Tornado Shot's splitting effect now also applies to thrown Spears.
}}
{{Version history table row|0.1.0e|
* Tornado Shot's Damage over Time has been adjusted, it is now slightly higher at Lower Levels, and substantially lower at Higher Levels. The intention of this ability was to propagate your other Bow skills, as opposed to doing an immense amount of damage itself.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
