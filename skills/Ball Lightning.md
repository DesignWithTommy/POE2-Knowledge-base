# Ball Lightning
source: https://www.poe2wiki.net/wiki/Ball_Lightning
last_edit: 2026-12-09T13:25:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Chaining skill gems, Duration skill gems, Intelligence skill gems, Item tables without results, Lightning skill gems, Pages with broken item links, Projectile skill gems, Spell skill gems, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Ball Lightning
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemBallLightning
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Projectile, Sustained, Lightning, Duration, Chaining
|gem_tier                                = 11
|skill_id                                = BallLightningPlayer
|gem_description                         = Fire a slow-moving Projectile that moves through enemies. The Projectile itself does not Hit enemies, but repeatedly discharges bolts of Lightning at nearby enemies. Consumes a Fire Infusion if possible to slow down over time, create Ignited Ground as it travels, and explode dealing Fire damage in an Area after it dissipates.
|active_skill_name                       = Ball Lightning
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Bolts target enemies within +(0.02-0.4) metres
|quality_type1_breakpoints               = 5.0
|quality_type1_stat1_id                  = active_skill_base_area_of_effect_radius
|quality_type1_stat1_value               = 200
|static_critical_strike_chance           = 9
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_consumes_a_fire_infusion
|static_stat1_value                      = 1
|static_stat2_id                         = ball_lightning_infused_acceleration
|static_stat2_value                      = -25
|static_stat3_id                         = ball_lightning_infused_burning_ground_interval_ms
|static_stat3_value                      = 350
|static_stat4_id                         = base_is_projectile
|static_stat4_value                      = 1
|static_stat5_id                         = can_perform_skill_while_moving
|static_stat5_value                      = 1
|static_stat6_id                         = is_area_damage
|static_stat6_value                      = 1
|static_stat7_id                         = movement_speed_+%_final_while_performing_action
|static_stat7_value                      = -70
|static_stat8_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat8_value                      = 160
|static_stat9_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat9_value                      = 50
|static_stat10_id                        = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat10_value                     = 1
|static_stat11_id                        = ball_lightning_base_hit_frequency_ms
|static_stat11_value                     = 200
|static_stat12_id                        = active_skill_shock_chance_+%_final
|static_stat12_value                     = 375
|static_stat13_id                        = active_skill_base_area_of_effect_radius
|static_stat13_value                     = 18
|static_stat14_id                        = quality_display_active_skill_base_area_of_effect_radius_is_gem
|static_stat14_value                     = 1
|stat_text                               = Deals (1-6) to (4-105) Lightning Damage
Hits enemies in range every 0.2 seconds
375% more chance to Shock
Bolts target enemies within 1.8 metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 9
|level1_stat_text                        = Deals 1 to 4 Lightning Damage
|level1_stat1_id                         = spell_minimum_base_lightning_damage
|level1_stat1_value                      = 1
|level1_stat2_id                         = spell_maximum_base_lightning_damage
|level1_stat2_value                      = 4
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 11
|level2_stat_text                        = Deals 1 to 5 Lightning Damage
|level2_stat1_id                         = spell_minimum_base_lightning_damage
|level2_stat1_value                      = 1
|level2_stat2_id                         = spell_maximum_base_lightning_damage
|level2_stat2_value                      = 5
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 13
|level3_stat_text                        = Deals 1 to 7 Lightning Damage
|level3_stat1_id                         = spell_minimum_base_lightning_damage
|level3_stat1_value                      = 1
|level3_stat2_id                         = spell_maximum_base_lightning_damage
|level3_stat2_value                      = 7
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 15
|level4_stat_text                        = Deals 1 to 9 Lightning Damage
|level4_stat1_id                         = spell_minimum_base_lightning_damage
|level4_stat1_value                      = 1
|level4_stat2_id                         = spell_maximum_base_lightning_damage
|level4_stat2_value                      = 9
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 17
|level5_stat_text                        = Deals 1 to 12 Lightning Damage
|level5_stat1_id                         = spell_minimum_base_lightning_damage
|level5_stat1_value                      = 1
|level5_stat2_id                         = spell_maximum_base_lightning_damage
|level5_stat2_value                      = 12
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 19
|level6_stat_text                        = Deals 1 to 14 Lightning Damage
|level6_stat1_id                         = spell_minimum_base_lightning_damage
|level6_stat1_value                      = 1
|level6_stat2_id                         = spell_maximum_base_lightning_damage
|level6_stat2_value                      = 14
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 22
|level7_stat_text                        = Deals 1 to 17 Lightning Damage
|level7_stat1_id                         = spell_minimum_base_lightning_damage
|level7_stat1_value                      = 1
|level7_stat2_id                         = spell_maximum_base_lightning_damage
|level7_stat2_value                      = 17
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 25
|level8_stat_text                        = Deals 1 to 21 Lightning Damage
|level8_stat1_id                         = spell_minimum_base_lightning_damage
|level8_stat1_value                      = 1
|level8_stat2_id                         = spell_maximum_base_lightning_damage
|level8_stat2_value                      = 21
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 29
|level9_stat_text                        = Deals 1 to 24 Lightning Damage
|level9_stat1_id                         = spell_minimum_base_lightning_damage
|level9_stat1_value                      = 1
|level9_stat2_id                         = spell_maximum_base_lightning_damage
|level9_stat2_value                      = 24
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 33
|level10_stat_text                       = Deals 1 to 28 Lightning Damage
|level10_stat1_id                        = spell_minimum_base_lightning_damage
|level10_stat1_value                     = 1
|level10_stat2_id                        = spell_maximum_base_lightning_damage
|level10_stat2_value                     = 28
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 37
|level11_stat_text                       = Deals 2 to 33 Lightning Damage
|level11_stat1_id                        = spell_minimum_base_lightning_damage
|level11_stat1_value                     = 2
|level11_stat2_id                        = spell_maximum_base_lightning_damage
|level11_stat2_value                     = 33
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 41
|level12_stat_text                       = Deals 2 to 38 Lightning Damage
|level12_stat1_id                        = spell_minimum_base_lightning_damage
|level12_stat1_value                     = 2
|level12_stat2_id                        = spell_maximum_base_lightning_damage
|level12_stat2_value                     = 38
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 46
|level13_stat_text                       = Deals 2 to 44 Lightning Damage
|level13_stat1_id                        = spell_minimum_base_lightning_damage
|level13_stat1_value                     = 2
|level13_stat2_id                        = spell_maximum_base_lightning_damage
|level13_stat2_value                     = 44
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 51
|level14_stat_text                       = Deals 3 to 50 Lightning Damage
|level14_stat1_id                        = spell_minimum_base_lightning_damage
|level14_stat1_value                     = 3
|level14_stat2_id                        = spell_maximum_base_lightning_damage
|level14_stat2_value                     = 50
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 57
|level15_stat_text                       = Deals 3 to 57 Lightning Damage
|level15_stat1_id                        = spell_minimum_base_lightning_damage
|level15_stat1_value                     = 3
|level15_stat2_id                        = spell_maximum_base_lightning_damage
|level15_stat2_value                     = 57
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 64
|level16_stat_text                       = Deals 3 to 64 Lightning Damage
|level16_stat1_id                        = spell_minimum_base_lightning_damage
|level16_stat1_value                     = 3
|level16_stat2_id                        = spell_maximum_base_lightning_damage
|level16_stat2_value                     = 64
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 71
|level17_stat_text                       = Deals 4 to 73 Lightning Damage
|level17_stat1_id                        = spell_minimum_base_lightning_damage
|level17_stat1_value                     = 4
|level17_stat2_id                        = spell_maximum_base_lightning_damage
|level17_stat2_value                     = 73
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 78
|level18_stat_text                       = Deals 4 to 83 Lightning Damage
|level18_stat1_id                        = spell_minimum_base_lightning_damage
|level18_stat1_value                     = 4
|level18_stat2_id                        = spell_maximum_base_lightning_damage
|level18_stat2_value                     = 83
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 87
|level19_stat_text                       = Deals 5 to 93 Lightning Damage
|level19_stat1_id                        = spell_minimum_base_lightning_damage
|level19_stat1_value                     = 5
|level19_stat2_id                        = spell_maximum_base_lightning_damage
|level19_stat2_value                     = 93
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 96
|level20_stat_text                       = Deals 6 to 105 Lightning Damage
|level20_stat1_id                        = spell_minimum_base_lightning_damage
|level20_stat1_value                     = 6
|level20_stat2_id                        = spell_maximum_base_lightning_damage
|level20_stat2_value                     = 105
|release_version                         = 0.1.0
}}

Ball Lightning is a lightning spell skill that launches a slow-moving projectile that rapidly hits nearby enemies. If you have a Fire Infusion, it is consumed to have the projectile leave ignited ground on it path and have it explode when it expires and deal fire damage in an area. Additional projectiles created at the same time do not consume additional infusions but still get the infusion effect. 

## Skill functions and interactions
Ball Lightning's description and.. principle of operation.. may suggest otherwise, but Ball Lightning that has passed through a Flame Wall does gain damage added to it's hits.

(Testing methodology

- fire Ball Lightning at an enemy, check for it not inflicting Flammability (control)

- fire Ball Lightning at an enemy through a Flame Wall, observe it inflict Flammability -> Flame Wall's added Fire damage did get added to Ball Lightning's hits.

)

## Gem level progression
{{Skill progression
|c1_abbr              = Lightning
Damage
  |c1_header          = Deals x to y Lightning Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Lightning Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Projectile Deceleration I
|t1_3 = Unleash
|t2_1 = Considered Casting
|t2_2 = Excise
|t2_3 = Multishot II
|t3_1 = Inexorable Critical I
|t3_2 = Wildshards I
|t4_1 = Lightning Exposure
|t4_2 = Living Lightning II
|t4_3 = Nova Projectiles II
|t5_1 = Ignite III
|t5_2 = Lightning Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now deals 2-35 Lightning Damage at Gem level 11 (previously 2-33), scaling up to 6-119 Lightning Damage at Gem level 20 (previously 6-105).
* Now has 500% more chance to Shock (previously 375%).
}}
{{Version history table row|0.4.0|
* Ball Lightning: Now deals 2 to 33 Lightning Damage at Gem level 11 (previously 1 to 19), scaling up to 6 to 105 Lightning Damage at Gem level 20 (previously 4 to 70). Now has 375% more chance to Shock (previously 750%). Fire-Infused Explosion now deals 166 to 249 Fire Damage at Gem level 11 (previously 90 to 135), scaling up to 570 to 856 Fire Damage at Gem level 20 (previously 287 to 431). Ignited Ground now ignites as though dealing 200 to 300 Fire Damage at Gem level 11 (previously 114 to 172), scaling to 744 to 1116 Fire Damage at Gem level 20 (previously 425 to 638).
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. Generally speaking, spells that do not have damage number changes called out below will have near-identical base damage at low levels, roughly 5% more damage at gem level 20, and roughly 20% more damage at gem level 30.
* Ball Lightning: Can now consume a Fire Infusion to leave a trail of ignited ground and explode at the end of its travel.
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0f|
* Fixed a bug where Ball Lightning could not be supported by Chain support.
* Added "Chaining" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Improved Ball Lightning's description to clarify that the ball itself does not hit enemies.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
