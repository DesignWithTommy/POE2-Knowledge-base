# Ember Fusillade
source: https://www.poe2wiki.net/wiki/Ember_Fusillade
last_edit: 2026-12-06T23:46:22Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Articles describing bugs, Base items, Duration skill gems, Fire skill gems, Intelligence skill gems, Item tables without results, Projectile skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Ember Fusillade
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemEmberFusillade
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Projectile, Fire, Duration
|gem_tier                                = 5
|skill_id                                = EmberFusilladePlayer
|gem_description                         = Conjure a blazing Ember that hovers above you. After a short duration, the Ember launches at an enemy, dealing Fire damage in an area on impact and prioritising the last enemy targeted. Recasting this spell resets the duration for all active Embers. Multiple Embers fired in the same Fusillade will attempt to target different enemies. Consumes a Lightning Infusion if possible to cause the entire Fusillade to create beams that Chain to enemies.
|active_skill_name                       = Ember Fusillade
|cast_time                               = 0.4
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = 
|quality_type1_breakpoints               = 10.0
|quality_type1_stat1_id                  = ember_fusillade_damage_+%_final_per_ember_fired
|quality_type1_stat1_value               = 100
|static_critical_strike_chance           = 7
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 1.3
|static_stat1_id                         = active_skill_consumes_a_lightning_infusion
|static_stat1_value                      = 1
|static_stat2_id                         = base_is_projectile
|static_stat2_value                      = 1
|static_stat3_id                         = blazing_cluster_delay_between_projectiles_ms
|static_stat3_value                      = 100
|static_stat4_id                         = blazing_cluster_subsequent_targeting_radius
|static_stat4_value                      = 30
|static_stat5_id                         = can_perform_skill_while_moving
|static_stat5_value                      = 1
|static_stat6_id                         = ember_fusillade_damage_+%_final_per_ember_fired
|static_stat6_value                      = 5
|static_stat7_id                         = movement_speed_+%_final_while_performing_action
|static_stat7_value                      = -70
|static_stat8_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat8_value                      = 160
|static_stat9_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat9_value                      = 50
|static_stat10_id                        = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat10_value                     = 1
|static_stat11_id                        = projectile_uses_contact_position
|static_stat11_value                     = 1
|static_stat12_id                        = ember_fusillade_damage_+%_final_per_ember_fired
|static_stat12_value                     = 5
|static_stat13_id                        = quality_display_ember_fusilade_is_gem
|static_stat13_value                     = 1
|static_stat14_id                        = base_skill_effect_duration
|static_stat14_value                     = 1300
|stat_text                               = 5% more Damage for each previous Ember fired in sequence
Hover duration is 1.3 seconds
Can accumulate up to (6-10) Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 3
|level1_stat_text                        = Can accumulate up to 6 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level1_stat1_id                         = spell_maximum_base_fire_damage
|level1_stat1_value                      = 10
|level1_stat2_id                         = spell_minimum_base_fire_damage
|level1_stat2_value                      = 7
|level1_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level1_stat3_value                      = 6
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 4
|level2_stat_text                        = Can accumulate up to 6 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level2_stat1_id                         = spell_maximum_base_fire_damage
|level2_stat1_value                      = 13
|level2_stat2_id                         = spell_minimum_base_fire_damage
|level2_stat2_value                      = 9
|level2_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level2_stat3_value                      = 6
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 5
|level3_stat_text                        = Can accumulate up to 6 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level3_stat1_id                         = spell_maximum_base_fire_damage
|level3_stat1_value                      = 18
|level3_stat2_id                         = spell_minimum_base_fire_damage
|level3_stat2_value                      = 12
|level3_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level3_stat3_value                      = 6
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 5
|level4_stat_text                        = Can accumulate up to 6 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level4_stat1_id                         = spell_maximum_base_fire_damage
|level4_stat1_value                      = 23
|level4_stat2_id                         = spell_minimum_base_fire_damage
|level4_stat2_value                      = 16
|level4_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level4_stat3_value                      = 6
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 6
|level5_stat_text                        = Can accumulate up to 7 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level5_stat1_id                         = spell_maximum_base_fire_damage
|level5_stat1_value                      = 29
|level5_stat2_id                         = spell_minimum_base_fire_damage
|level5_stat2_value                      = 20
|level5_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level5_stat3_value                      = 7
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 7
|level6_stat_text                        = Can accumulate up to 7 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level6_stat1_id                         = spell_maximum_base_fire_damage
|level6_stat1_value                      = 36
|level6_stat2_id                         = spell_minimum_base_fire_damage
|level6_stat2_value                      = 24
|level6_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level6_stat3_value                      = 7
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 8
|level7_stat_text                        = Can accumulate up to 7 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level7_stat1_id                         = spell_maximum_base_fire_damage
|level7_stat1_value                      = 44
|level7_stat2_id                         = spell_minimum_base_fire_damage
|level7_stat2_value                      = 29
|level7_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level7_stat3_value                      = 7
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 10
|level8_stat_text                        = Can accumulate up to 7 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level8_stat1_id                         = spell_maximum_base_fire_damage
|level8_stat1_value                      = 52
|level8_stat2_id                         = spell_minimum_base_fire_damage
|level8_stat2_value                      = 35
|level8_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level8_stat3_value                      = 7
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 11
|level9_stat_text                        = Can accumulate up to 7 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level9_stat1_id                         = spell_maximum_base_fire_damage
|level9_stat1_value                      = 62
|level9_stat2_id                         = spell_minimum_base_fire_damage
|level9_stat2_value                      = 41
|level9_stat3_id                         = blazing_cluster_maximum_number_of_projectiles_allowed
|level9_stat3_value                      = 7
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 12
|level10_stat_text                       = Can accumulate up to 7 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level10_stat1_id                        = spell_maximum_base_fire_damage
|level10_stat1_value                     = 73
|level10_stat2_id                        = spell_minimum_base_fire_damage
|level10_stat2_value                     = 49
|level10_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level10_stat3_value                     = 7
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 14
|level11_stat_text                       = Can accumulate up to 8 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level11_stat1_id                        = spell_maximum_base_fire_damage
|level11_stat1_value                     = 85
|level11_stat2_id                        = spell_minimum_base_fire_damage
|level11_stat2_value                     = 57
|level11_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level11_stat3_value                     = 8
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 16
|level12_stat_text                       = Can accumulate up to 8 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level12_stat1_id                        = spell_maximum_base_fire_damage
|level12_stat1_value                     = 99
|level12_stat2_id                        = spell_minimum_base_fire_damage
|level12_stat2_value                     = 66
|level12_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level12_stat3_value                     = 8
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 18
|level13_stat_text                       = Can accumulate up to 8 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level13_stat1_id                        = spell_maximum_base_fire_damage
|level13_stat1_value                     = 114
|level13_stat2_id                        = spell_minimum_base_fire_damage
|level13_stat2_value                     = 76
|level13_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level13_stat3_value                     = 8
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 20
|level14_stat_text                       = Can accumulate up to 8 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level14_stat1_id                        = spell_maximum_base_fire_damage
|level14_stat1_value                     = 132
|level14_stat2_id                        = spell_minimum_base_fire_damage
|level14_stat2_value                     = 88
|level14_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level14_stat3_value                     = 8
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 22
|level15_stat_text                       = Can accumulate up to 8 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level15_stat1_id                        = spell_maximum_base_fire_damage
|level15_stat1_value                     = 151
|level15_stat2_id                        = spell_minimum_base_fire_damage
|level15_stat2_value                     = 101
|level15_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level15_stat3_value                     = 8
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 24
|level16_stat_text                       = Can accumulate up to 9 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level16_stat1_id                        = spell_maximum_base_fire_damage
|level16_stat1_value                     = 173
|level16_stat2_id                        = spell_minimum_base_fire_damage
|level16_stat2_value                     = 115
|level16_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level16_stat3_value                     = 9
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 27
|level17_stat_text                       = Can accumulate up to 9 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level17_stat1_id                        = spell_maximum_base_fire_damage
|level17_stat1_value                     = 198
|level17_stat2_id                        = spell_minimum_base_fire_damage
|level17_stat2_value                     = 132
|level17_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level17_stat3_value                     = 9
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 30
|level18_stat_text                       = Can accumulate up to 9 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level18_stat1_id                        = spell_maximum_base_fire_damage
|level18_stat1_value                     = 226
|level18_stat2_id                        = spell_minimum_base_fire_damage
|level18_stat2_value                     = 150
|level18_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level18_stat3_value                     = 9
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 33
|level19_stat_text                       = Can accumulate up to 9 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level19_stat1_id                        = spell_maximum_base_fire_damage
|level19_stat1_value                     = 257
|level19_stat2_id                        = spell_minimum_base_fire_damage
|level19_stat2_value                     = 171
|level19_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level19_stat3_value                     = 9
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 37
|level20_stat_text                       = Can accumulate up to 10 Embers
Modifiers to number of Projectiles instead
apply to number of Embers accumulated
|level20_stat1_id                        = spell_maximum_base_fire_damage
|level20_stat1_value                     = 293
|level20_stat2_id                        = spell_minimum_base_fire_damage
|level20_stat2_value                     = 195
|level20_stat3_id                        = blazing_cluster_maximum_number_of_projectiles_allowed
|level20_stat3_value                     = 10
|release_version                         = 0.1.0
}}
Ember Fusillade is a fire projectile spell. Each cast creates a fire ember that hover near you. After not creating any embers for a duration, all the embers are released and fly towards enemies to deal damage. If you have a Lightning Infusion, it is consumed to empower all embers to have them deal additional lightning damage that chains to nearby enemies.

## Skill functions and interactions
This skill seems to pair well with the Unleash support gem. Skill effect duration scales the hover duration, but unlike Kinetic Fusillade in Path of Exile, does not scale the 0.1 second duration between firing projectiles. Casting repeatedly more often than the hover duration never launches any Embers. The highest damage output comes from casting up to the maximum number of Embers and then waiting for the Fusillade to finish. This generally means multiple casts per volley when you do not have large amounts of reduced skill effect duration.

When combined with sources of conditional additional projectiles such as Wildshards I, if the player procs Wildshards (gaining 8 additional embers) and continues to charge up embers without fully depleting all embers, the additional projectiles is snapshotted and can be benefitted from each time you gain embers.{{bug}}

## Gem level progression
{{Skill progression
|c1_abbr              = Maximum
Embers
  |c1_header          = Can accumulate up to x Embers
  |c1_pattern_extract = Can accumulate up to (%d+) Embers
  |c1_pattern_value   = %d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Chain I
|t1_2 = Compressed Duration I
|t1_3 = Zenith I
|t2_1 = Chain II
|t2_2 = Considered Casting
|t2_3 = Nova Projectiles I
|t3_1 = Compressed Duration II
|t3_2 = Gambleshot
|t4_1 = Rapid Casting II
|t5_1 = Fire Mastery
|t5_2 = Wildshards II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0c|
* Ember Fusillade can now be socketed into Spell Totem.
}}
{{Version history table row|0.4.0|
* Ember Fusillade granted by Dusk Vigil Unique Ashen Staff is no longer mistakenly supportable by cooldown supports.
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. Generally speaking, spells that do not have damage number changes called out below will have near-identical base damage at low levels, roughly 5% more damage at gem level 20, and roughly 20% more damage at gem level 30.
* Ember Fusillade: Can now be Infused with Lightning to cause each Ember in an entire Fusillade to create a beam that Chains Lightning damage to enemies. The Infusion is consumed when the Fusillade fires all embers in that Fusillade. Now has a minimum Gem level of 5 (previously 3).
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
}}
{{Version history table row|0.1.1f|
* Updated Ember Fusillade's Skill description to clarify that additional projectiles affect the number of Embers accumulated.
}}
{{Version history table row|0.1.0e|
* Added a marker effect to Ember Fusillade's preferred target.
* Fixed a bug where Ember Fusillade could fail to target enemies.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
