# Firestorm
source: https://www.poe2wiki.net/wiki/Firestorm
last_edit: 2026-12-09T13:26:10Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Duration skill gems, Fire skill gems, Intelligence skill gems, Item tables without results, Spell skill gems, Storm skill gems, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Firestorm
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemFirestorm
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Sustained, Fire, Duration, Storm
|gem_tier                                = 11
|skill_id                                = FirestormPlayer
|gem_description                         = Rain a storm of flaming bolts over the targeted area. Can Consume all three types of Elemental Infusion, creating a much larger storm when Fire-Infused, causing lightning bolts when Lightning-Infused, and raining ice bolts when Cold-Infused.
|active_skill_name                       = Firestorm
|cast_time                               = 1.4
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.01-0.2) metres to impact radius
|quality_type1_breakpoints               = 10.0
|quality_type1_stat1_id                  = active_skill_base_area_of_effect_radius
|quality_type1_stat1_value               = 100
|static_critical_strike_chance           = 7
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 6
|static_stat1_id                         = active_skill_consumes_a_cold_infusion
|static_stat1_value                      = 1
|static_stat2_id                         = active_skill_consumes_a_fire_infusion
|static_stat2_value                      = 1
|static_stat3_id                         = active_skill_consumes_a_lightning_infusion
|static_stat3_value                      = 1
|static_stat4_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat4_value                      = 1
|static_stat5_id                         = can_perform_skill_while_moving
|static_stat5_value                      = 1
|static_stat6_id                         = firestorm_fall_time_ms
|static_stat6_value                      = 500
|static_stat7_id                         = is_area_damage
|static_stat7_value                      = 1
|static_stat8_id                         = movement_speed_+%_final_while_performing_action
|static_stat8_value                      = -70
|static_stat9_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat9_value                      = 160
|static_stat10_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat10_value                     = 50
|static_stat11_id                        = active_skill_base_area_of_effect_radius
|static_stat11_value                     = 10
|static_stat12_id                        = quality_display_active_skill_base_area_of_effect_radius_is_gem
|static_stat12_value                     = 1
|static_stat13_id                        = active_skill_base_secondary_area_of_effect_radius
|static_stat13_value                     = 30
|static_stat14_id                        = base_skill_effect_duration
|static_stat14_value                     = 6000
|static_stat15_id                        = fire_storm_fireball_delay_ms
|static_stat15_value                     = 200
|static_stat16_id                        = firestorm_bolt_frequency_+%_if_consumed_fire_infusion
|static_stat16_value                     = 100
|static_stat17_id                        = firestorm_damage_+%_if_consumed_fire_infusion
|static_stat17_value                     = 100
|static_stat18_id                        = firestorm_secondary_radius_+_if_consumed_fire_infusion
|static_stat18_value                     = 15
|static_stat19_id                        = firestorm_max_number_of_storms
|static_stat19_value                     = 1
|static_stat20_id                        = rain_hit_delay_ms
|static_stat20_value                     = 150
|stat_text                               = Deals (3-111) to (5-167) Fire Damage
Impact radius is 1 metre
Storm radius is 3 metres
Storm duration is 6 seconds
One impact every 0.20 seconds
Fire Infusion grants 100% increased bolt frequency
Fire Infusion grants 100% increased Damage
Fire Infusion grants +1.5 metres to storm radius
Limit 1 Firestorm
Can Hit each enemy only once every 0.15 seconds

{{c|gem|Cold-Infused}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|12.00%}}
Deals (3–95) to (4–143) Cold Damage
Impact radius is 1.5 metres

{{c|gem|Lightning-Infused}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|9.00%}}
Deals (1–16) to (9–302) Lightning Damage
Impact radius is 0.7 metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 14
|level1_stat_text                        = Deals 3 to 5 Fire Damage
|level1_stat1_id                         = spell_minimum_base_fire_damage
|level1_stat1_value                      = 3
|level1_stat2_id                         = spell_maximum_base_fire_damage
|level1_stat2_value                      = 5
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 17
|level2_stat_text                        = Deals 5 to 7 Fire Damage
|level2_stat1_id                         = spell_minimum_base_fire_damage
|level2_stat1_value                      = 5
|level2_stat2_id                         = spell_maximum_base_fire_damage
|level2_stat2_value                      = 7
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 20
|level3_stat_text                        = Deals 6 to 10 Fire Damage
|level3_stat1_id                         = spell_minimum_base_fire_damage
|level3_stat1_value                      = 6
|level3_stat2_id                         = spell_maximum_base_fire_damage
|level3_stat2_value                      = 10
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 23
|level4_stat_text                        = Deals 8 to 13 Fire Damage
|level4_stat1_id                         = spell_minimum_base_fire_damage
|level4_stat1_value                      = 8
|level4_stat2_id                         = spell_maximum_base_fire_damage
|level4_stat2_value                      = 13
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 26
|level5_stat_text                        = Deals 11 to 16 Fire Damage
|level5_stat1_id                         = spell_minimum_base_fire_damage
|level5_stat1_value                      = 11
|level5_stat2_id                         = spell_maximum_base_fire_damage
|level5_stat2_value                      = 16
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 30
|level6_stat_text                        = Deals 13 to 20 Fire Damage
|level6_stat1_id                         = spell_minimum_base_fire_damage
|level6_stat1_value                      = 13
|level6_stat2_id                         = spell_maximum_base_fire_damage
|level6_stat2_value                      = 20
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 35
|level7_stat_text                        = Deals 16 to 24 Fire Damage
|level7_stat1_id                         = spell_minimum_base_fire_damage
|level7_stat1_value                      = 16
|level7_stat2_id                         = spell_maximum_base_fire_damage
|level7_stat2_value                      = 24
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 39
|level8_stat_text                        = Deals 19 to 28 Fire Damage
|level8_stat1_id                         = spell_minimum_base_fire_damage
|level8_stat1_value                      = 19
|level8_stat2_id                         = spell_maximum_base_fire_damage
|level8_stat2_value                      = 28
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 44
|level9_stat_text                        = Deals 23 to 34 Fire Damage
|level9_stat1_id                         = spell_minimum_base_fire_damage
|level9_stat1_value                      = 23
|level9_stat2_id                         = spell_maximum_base_fire_damage
|level9_stat2_value                      = 34
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 50
|level10_stat_text                       = Deals 27 to 40 Fire Damage
|level10_stat1_id                        = spell_minimum_base_fire_damage
|level10_stat1_value                     = 27
|level10_stat2_id                        = spell_maximum_base_fire_damage
|level10_stat2_value                     = 40
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 57
|level11_stat_text                       = Deals 31 to 47 Fire Damage
|level11_stat1_id                        = spell_minimum_base_fire_damage
|level11_stat1_value                     = 31
|level11_stat2_id                        = spell_maximum_base_fire_damage
|level11_stat2_value                     = 47
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 63
|level12_stat_text                       = Deals 36 to 54 Fire Damage
|level12_stat1_id                        = spell_minimum_base_fire_damage
|level12_stat1_value                     = 36
|level12_stat2_id                        = spell_maximum_base_fire_damage
|level12_stat2_value                     = 54
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 71
|level13_stat_text                       = Deals 42 to 63 Fire Damage
|level13_stat1_id                        = spell_minimum_base_fire_damage
|level13_stat1_value                     = 42
|level13_stat2_id                        = spell_maximum_base_fire_damage
|level13_stat2_value                     = 63
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 79
|level14_stat_text                       = Deals 49 to 73 Fire Damage
|level14_stat1_id                        = spell_minimum_base_fire_damage
|level14_stat1_value                     = 49
|level14_stat2_id                        = spell_maximum_base_fire_damage
|level14_stat2_value                     = 73
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 88
|level15_stat_text                       = Deals 56 to 84 Fire Damage
|level15_stat1_id                        = spell_minimum_base_fire_damage
|level15_stat1_value                     = 56
|level15_stat2_id                        = spell_maximum_base_fire_damage
|level15_stat2_value                     = 84
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 98
|level16_stat_text                       = Deals 65 to 97 Fire Damage
|level16_stat1_id                        = spell_minimum_base_fire_damage
|level16_stat1_value                     = 65
|level16_stat2_id                        = spell_maximum_base_fire_damage
|level16_stat2_value                     = 97
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 109
|level17_stat_text                       = Deals 74 to 111 Fire Damage
|level17_stat1_id                        = spell_minimum_base_fire_damage
|level17_stat1_value                     = 74
|level17_stat2_id                        = spell_maximum_base_fire_damage
|level17_stat2_value                     = 111
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 121
|level18_stat_text                       = Deals 85 to 127 Fire Damage
|level18_stat1_id                        = spell_minimum_base_fire_damage
|level18_stat1_value                     = 85
|level18_stat2_id                        = spell_maximum_base_fire_damage
|level18_stat2_value                     = 127
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 133
|level19_stat_text                       = Deals 97 to 146 Fire Damage
|level19_stat1_id                        = spell_minimum_base_fire_damage
|level19_stat1_value                     = 97
|level19_stat2_id                        = spell_maximum_base_fire_damage
|level19_stat2_value                     = 146
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 147
|level20_stat_text                       = Deals 111 to 167 Fire Damage
|level20_stat1_id                        = spell_minimum_base_fire_damage
|level20_stat1_value                     = 111
|level20_stat2_id                        = spell_maximum_base_fire_damage
|level20_stat2_value                     = 167
|release_version                         = 0.1.0
}}

Firestorm is an AoE fire spell skill that calls a storm, raining down flaming bolts that deal damage in a area. The skill will consume Elemental Infusions on you to create additional bolts of that element.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Fire
Damage
  |c1_header          = Deals x to y Fire Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Fire Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Hourglass
|t1_2 = Overabundance I
|t1_3 = Prolonged Duration I
|t2_1 = Considered Casting
|t2_2 = Rising Tempest
|t3_1 = Deliberation
|t3_2 = Elemental Focus
|t3_3 = Prolonged Duration II
|t4_1 = Execute II
|t4_2 = Fire Exposure
|t4_3 = Overabundance II
|t5_1 = Fire Mastery
|t5_2 = Fire Penetration II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now deals 37-56 Fire Damage at Gem level 11 (previously 31-47), scaling up to 133-200 Fire damage at Gem level 20 (previously 111-167).
* Ice Bolts now deal 32-48 Cold Damage at Gem level 11 (previously 27-40), scaling up to 114-171 Cold damage at Gem level 20 (previously 95-143), and Lightning Bolts now deal 5-101 Lightning Damage at Gem level 11 (previously 4-85), scaling up to 19-361 Lightning damage at Gem level 20 (previously 16-302).
* Fire Infusion grants 100% more Damage (previously increased Damage).
}}
{{Version history table row|0.4.0|
* The per-target hit limits on Firestorm, Icestorm, Rain of Arrows and Hailstorm Rounds are now displayed.
* Firestorm: Now deals 31 to 47 Fire Damage at Gem level 11 (previously 16 to 23), scaling to 111 to 167 Fire Damage at Gem level 20 (previously 56 to 83). Storm radius is now 3 metres (previously 2.8. Now additionally has Fire Infusion grants 100% increased Damage. Fire Infusion now grants +1.5 metres to storm radius (previously 1.8). Fire Infusion now grants 100% increased bolt frequency (previously 200%). Cold infused Ice Bolts now deal 27 to 40 Cold Damage at Gem level 11 (previously 16 to 24), scaling to 95 to 143 Cold Damage at Gem level 20 (previously 58 to 86). Lightning Infused Lightning Bolts now deal 4 to 83 Lightning Damage at Gem level 11 (previously 2 to 44), scaling to 16 to 302 Lightning Damage at Gem level 20 (previously 8 to 156).
}}
{{Version history table row|0.3.1|
* Fixed a bug where Firestorm was still unable to inflict ignite despite no longer consuming ignite.
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game.
* Firestorm: Now has a base Radius of 2.8 metres (previously 5.6), and creates one bolt every 0.2 seconds (previously every 0.1 seconds). No longer consumes Ignite to create improved bolts, instead, it can now consume every type of Elemental Infusion. Fire Infusion causes the storm to double in size and create three times as many bolts. Cold and Lightning Infusions cause the storm to create additional cold and lightning bolts respectively. One of each Infusion can be consumed by a single use of the Skill. Fire Bolt damage is now 16-56 to 23-83 at Gem levels 11-20 (previously 26-96 to 39-144).
}}
{{Version history table row|0.2.1|
* Firestorm can now consume Ignites from corpses in front of you in addition to living enemies.
* Added "Barrageable" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Firestorm's Improved Bolts now have a Critical Hit Chance of 7% (previously 14%).
}}
{{Version history table row|0.1.0d|
* Rain of Arrows and Firestorm now have a hit-rate limit to prevent cases of them absolutely obliterating very large bosses. This will have little to no impact outside of boss fights with very large hitboxes.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
