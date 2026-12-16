# Arc
source: https://www.poe2wiki.net/wiki/Arc
last_edit: 2026-12-09T13:25:08Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Chaining skill gems, Intelligence skill gems, Item tables without results, Lightning skill gems, Pages with broken item links, Projectile skill gems, Repeatable skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Arc
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemArc
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, Projectile, Lightning, Chaining, Repeatable
|gem_tier                                = 5
|skill_id                                = ArcPlayer
|gem_description                         = An arc of Lightning stretches from the caster to a targeted enemy and Chains on to other nearby enemies. Consumes a Lightning Infusion if possible to deal more damage and Chain further.
|active_skill_name                       = Arc
|cast_time                               = 1.1
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Chains +(0.1-2) times
|quality_type1_breakpoints               = 10.0
|quality_type1_stat1_id                  = number_of_chains
|quality_type1_stat1_value               = 100
|static_critical_strike_chance           = 9
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_consumes_a_lightning_infusion
|static_stat1_value                      = 1
|static_stat2_id                         = base_is_projectile
|static_stat2_value                      = 1
|static_stat3_id                         = can_perform_skill_while_moving
|static_stat3_value                      = 1
|static_stat4_id                         = check_for_targets_between_initiator_and_projectile_source
|static_stat4_value                      = 1
|static_stat5_id                         = disable_visual_hit_effect
|static_stat5_value                      = 1
|static_stat6_id                         = movement_speed_+%_final_while_performing_action
|static_stat6_value                      = -70
|static_stat7_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat7_value                      = 160
|static_stat8_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat8_value                      = 50
|static_stat9_id                         = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat9_value                      = 1
|static_stat10_id                        = projectile_uses_contact_direction
|static_stat10_value                     = 1
|static_stat11_id                        = projectile_uses_contact_position
|static_stat11_value                     = 1
|static_stat12_id                        = should_use_additive_aiming_animation
|static_stat12_value                     = 1
|static_stat13_id                        = arc_chains_gained_from_infusion_consumption
|static_stat13_value                     = 6
|static_stat14_id                        = arc_damage_+%_final_from_infusion_consumption
|static_stat14_value                     = 200
|static_stat15_id                        = shock_effect_+%
|static_stat15_value                     = 50
|stat_text                               = Deals (1-20) to (13-386) Lightning Damage
Chains (5-9) times
Chains 6 additional times when Lightning Infused
200% more damage when Lightning Infused
50% increased Magnitude of Shock inflicted
|level1                                  = 1
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 8
|level1_stat_text                        = Deals 1 to 13 Lightning Damage
Chains 5 times
|level1_stat1_id                         = spell_minimum_base_lightning_damage
|level1_stat1_value                      = 1
|level1_stat2_id                         = spell_maximum_base_lightning_damage
|level1_stat2_value                      = 13
|level1_stat3_id                         = number_of_chains
|level1_stat3_value                      = 5
|level2                                  = 2
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 9
|level2_stat_text                        = Deals 1 to 17 Lightning Damage
Chains 5 times
|level2_stat1_id                         = spell_minimum_base_lightning_damage
|level2_stat1_value                      = 1
|level2_stat2_id                         = spell_maximum_base_lightning_damage
|level2_stat2_value                      = 17
|level2_stat3_id                         = number_of_chains
|level2_stat3_value                      = 5
|level3                                  = 3
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 11
|level3_stat_text                        = Deals 1 to 24 Lightning Damage
Chains 5 times
|level3_stat1_id                         = spell_minimum_base_lightning_damage
|level3_stat1_value                      = 1
|level3_stat2_id                         = spell_maximum_base_lightning_damage
|level3_stat2_value                      = 24
|level3_stat3_id                         = number_of_chains
|level3_stat3_value                      = 5
|level4                                  = 4
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 12
|level4_stat_text                        = Deals 2 to 31 Lightning Damage
Chains 5 times
|level4_stat1_id                         = spell_minimum_base_lightning_damage
|level4_stat1_value                      = 2
|level4_stat2_id                         = spell_maximum_base_lightning_damage
|level4_stat2_value                      = 31
|level4_stat3_id                         = number_of_chains
|level4_stat3_value                      = 5
|level5                                  = 5
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 14
|level5_stat_text                        = Deals 2 to 39 Lightning Damage
Chains 6 times
|level5_stat1_id                         = spell_minimum_base_lightning_damage
|level5_stat1_value                      = 2
|level5_stat2_id                         = spell_maximum_base_lightning_damage
|level5_stat2_value                      = 39
|level5_stat3_id                         = number_of_chains
|level5_stat3_value                      = 6
|level6                                  = 6
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 17
|level6_stat_text                        = Deals 3 to 48 Lightning Damage
Chains 6 times
|level6_stat1_id                         = spell_minimum_base_lightning_damage
|level6_stat1_value                      = 3
|level6_stat2_id                         = spell_maximum_base_lightning_damage
|level6_stat2_value                      = 48
|level6_stat3_id                         = number_of_chains
|level6_stat3_value                      = 6
|level7                                  = 7
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 19
|level7_stat_text                        = Deals 3 to 58 Lightning Damage
Chains 6 times
|level7_stat1_id                         = spell_minimum_base_lightning_damage
|level7_stat1_value                      = 3
|level7_stat2_id                         = spell_maximum_base_lightning_damage
|level7_stat2_value                      = 58
|level7_stat3_id                         = number_of_chains
|level7_stat3_value                      = 6
|level8                                  = 8
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 22
|level8_stat_text                        = Deals 4 to 69 Lightning Damage
Chains 6 times
|level8_stat1_id                         = spell_minimum_base_lightning_damage
|level8_stat1_value                      = 4
|level8_stat2_id                         = spell_maximum_base_lightning_damage
|level8_stat2_value                      = 69
|level8_stat3_id                         = number_of_chains
|level8_stat3_value                      = 6
|level9                                  = 9
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 24
|level9_stat_text                        = Deals 4 to 82 Lightning Damage
Chains 6 times
|level9_stat1_id                         = spell_minimum_base_lightning_damage
|level9_stat1_value                      = 4
|level9_stat2_id                         = spell_maximum_base_lightning_damage
|level9_stat2_value                      = 82
|level9_stat3_id                         = number_of_chains
|level9_stat3_value                      = 6
|level10                                 = 10
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 28
|level10_stat_text                       = Deals 5 to 96 Lightning Damage
Chains 7 times
|level10_stat1_id                        = spell_minimum_base_lightning_damage
|level10_stat1_value                     = 5
|level10_stat2_id                        = spell_maximum_base_lightning_damage
|level10_stat2_value                     = 96
|level10_stat3_id                        = number_of_chains
|level10_stat3_value                     = 7
|level11                                 = 11
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 31
|level11_stat_text                       = Deals 6 to 112 Lightning Damage
Chains 7 times
|level11_stat1_id                        = spell_minimum_base_lightning_damage
|level11_stat1_value                     = 6
|level11_stat2_id                        = spell_maximum_base_lightning_damage
|level11_stat2_value                     = 112
|level11_stat3_id                        = number_of_chains
|level11_stat3_value                     = 7
|level12                                 = 12
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 35
|level12_stat_text                       = Deals 7 to 130 Lightning Damage
Chains 7 times
|level12_stat1_id                        = spell_minimum_base_lightning_damage
|level12_stat1_value                     = 7
|level12_stat2_id                        = spell_maximum_base_lightning_damage
|level12_stat2_value                     = 130
|level12_stat3_id                        = number_of_chains
|level12_stat3_value                     = 7
|level13                                 = 13
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 39
|level13_stat_text                       = Deals 8 to 151 Lightning Damage
Chains 7 times
|level13_stat1_id                        = spell_minimum_base_lightning_damage
|level13_stat1_value                     = 8
|level13_stat2_id                        = spell_maximum_base_lightning_damage
|level13_stat2_value                     = 151
|level13_stat3_id                        = number_of_chains
|level13_stat3_value                     = 7
|level14                                 = 14
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 44
|level14_stat_text                       = Deals 9 to 174 Lightning Damage
Chains 7 times
|level14_stat1_id                        = spell_minimum_base_lightning_damage
|level14_stat1_value                     = 9
|level14_stat2_id                        = spell_maximum_base_lightning_damage
|level14_stat2_value                     = 174
|level14_stat3_id                        = number_of_chains
|level14_stat3_value                     = 7
|level15                                 = 15
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 49
|level15_stat_text                       = Deals 10 to 199 Lightning Damage
Chains 8 times
|level15_stat1_id                        = spell_minimum_base_lightning_damage
|level15_stat1_value                     = 10
|level15_stat2_id                        = spell_maximum_base_lightning_damage
|level15_stat2_value                     = 199
|level15_stat3_id                        = number_of_chains
|level15_stat3_value                     = 8
|level16                                 = 16
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 54
|level16_stat_text                       = Deals 12 to 228 Lightning Damage
Chains 8 times
|level16_stat1_id                        = spell_minimum_base_lightning_damage
|level16_stat1_value                     = 12
|level16_stat2_id                        = spell_maximum_base_lightning_damage
|level16_stat2_value                     = 228
|level16_stat3_id                        = number_of_chains
|level16_stat3_value                     = 8
|level17                                 = 17
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 60
|level17_stat_text                       = Deals 14 to 261 Lightning Damage
Chains 8 times
|level17_stat1_id                        = spell_minimum_base_lightning_damage
|level17_stat1_value                     = 14
|level17_stat2_id                        = spell_maximum_base_lightning_damage
|level17_stat2_value                     = 261
|level17_stat3_id                        = number_of_chains
|level17_stat3_value                     = 8
|level18                                 = 18
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 67
|level18_stat_text                       = Deals 16 to 298 Lightning Damage
Chains 8 times
|level18_stat1_id                        = spell_minimum_base_lightning_damage
|level18_stat1_value                     = 16
|level18_stat2_id                        = spell_maximum_base_lightning_damage
|level18_stat2_value                     = 298
|level18_stat3_id                        = number_of_chains
|level18_stat3_value                     = 8
|level19                                 = 19
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 74
|level19_stat_text                       = Deals 18 to 339 Lightning Damage
Chains 8 times
|level19_stat1_id                        = spell_minimum_base_lightning_damage
|level19_stat1_value                     = 18
|level19_stat2_id                        = spell_maximum_base_lightning_damage
|level19_stat2_value                     = 339
|level19_stat3_id                        = number_of_chains
|level19_stat3_value                     = 8
|level20                                 = 20
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 81
|level20_stat_text                       = Deals 20 to 386 Lightning Damage
Chains 9 times
|level20_stat1_id                        = spell_minimum_base_lightning_damage
|level20_stat1_value                     = 20
|level20_stat2_id                        = spell_maximum_base_lightning_damage
|level20_stat2_value                     = 386
|level20_stat3_id                        = number_of_chains
|level20_stat3_value                     = 9
|release_version                         = 0.1.0
}}

Arc is a lightning spell skill that fires a lightning projectile forward, which chains to nearby enemies on hit. If you have a Lightning Infusion, it is consumed to add more damage and additional chains.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Lightning
Damage
  |c1_header          = Deals x to y Lightning Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Lightning Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
|c2_abbr              = Chains
  |c2_header          = Chains x times
  |c2_pattern_extract = Chains (%d+) times
  |c2_pattern_value   = %d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Chain I
|t1_2 = Controlled Destruction
|t1_3 = Unleash
|t2_1 = Lightning Penetration
|t2_2 = Mana Flare
|t2_3 = Shock Conduction
|t3_1 = Deliberation
|t3_2 = Elemental Discharge
|t3_3 = Wildshards I
|t4_1 = Lightning Exposure
|t4_2 = Nova Projectiles II
|t4_3 = Rapid Casting II
|t5_1 = Chain III
|t5_2 = Lightning Mastery
|t5_3 = Projectile Acceleration III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now deals 3-59 Lightning Damage at Gem level 5 (previously 2-39), scaling up to 31-585 Lightning damage at Gem level 20 (previously 20-386), and now deals 100% more Damage when Lightning Infused (previously 200%).
}}
{{Version history table row|0.5.0|
* Fixed a bug where Arc provided additional chains regardless of whether Lightning Infusion was consumed.
}}
{{Version history table row|0.4.0|
* Arc: Now has 50% increased Magnitude of Shock inflicted, instead of 50% more Magnitude of Shock inflicted.
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game.
* Arc: Is now a Projectile. It no longer causes explosions against shocked enemies and is no longer a payoff skill. It now chains 6-9 times at Gem levels 5-20 (previously 5-8). It now has 50% more shock magnitude, and can now consume a lightning infusion to chain additional times and deal more damage. Now deals 2-39 damage at Gem level 5 (previously 5-31), scaling up to 20-386 damage at gem level 20 (previously 49-277). Quality now provides Chains +0-2 additional times (previously 0- 2% more Damage for each remaining Chain).
* Removed "Barrageable" and "AoE" gem tags. {{undocumented}}
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0f|
* Improved the visual effects of Arc's explosions on hitting a shocked target.
}}
{{Version history table row|0.2.0e|
* Arc now releases damaging pulses when Shocked enemies are Hit, but can no longer Shock. It does not consume the Shock. The Arc now deals 9 to 51 at Gem level 1{{efn|name=patch0.2.0e}} (previously 9 to 50), scaling up to 82 to 462 at Gem level 20 (previously 72 to 410). The Pulse deals 5 to 31 Lighting Damage at Gem level 1{{efn|name=patch0.2.0e}}, scaling up to 49 to 277 at Gem level 20, and has a radius of 1.5 metres.
* Added "AoE" and "Payoff" gem tags.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Arc no longer deals more Damage for each remaining Chain, and Chains 6-8 times at Gem levels 5-20 (previously 2-5). Quality now provides 0-2% more Damage for each remaining Chain (previously 0-5%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## Notes
{{notelist|notes=
{{efn|name=patch0.2.0e|The patch notes incorrectly state level 1, instead of level 5.}}
}}

{{Navbox Skills}}

{{Sister|poewiki}}
