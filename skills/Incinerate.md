# Incinerate
source: https://www.poe2wiki.net/wiki/Incinerate
last_edit: 2026-12-09T13:26:28Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Channelling skill gems, Duration skill gems, Fire skill gems, Intelligence skill gems, Item tables without results, Spell skill gems, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Incinerate
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemIncinerate
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Sustained, Fire, Duration, Channelling
|gem_tier                                = 9
|skill_id                                = IncineratePlayer
|gem_description                         = Gain fuel by spending Mana on any Skill, then use the accumulated fuel to conjure a torrent of Fire from your hand, Igniting enemies in front of you. The flames grow stronger the longer you Channel. Consumes a Fire Infusion if possible to also create Ignited Ground. Cannot gain fuel while using this skill.
|active_skill_name                       = Incinerate
|cast_time                               = 0.25
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% more Ignite duration
|quality_type1_stat1_id                  = active_skill_ignite_duration_+%_final
|quality_type1_stat1_value               = 1000
|static_critical_strike_chance           = 6
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_consumes_a_fire_infusion
|static_stat1_value                      = 1
|static_stat2_id                         = active_skill_energy_generated_+%_final
|static_stat2_value                      = -98
|static_stat3_id                         = active_skill_override_turn_duration_ms
|static_stat3_value                      = 360
|static_stat4_id                         = base_minimum_channel_time_ms
|static_stat4_value                      = 600
|static_stat5_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat5_value                      = 1
|static_stat6_id                         = can_perform_skill_while_moving
|static_stat6_value                      = 1
|static_stat7_id                         = incinerate_cone_angle
|static_stat7_value                      = 20
|static_stat8_id                         = incinerate_gain_stage_every_x_ms
|static_stat8_value                      = 250
|static_stat9_id                         = incinerate_maximum_stages
|static_stat9_value                      = 1
|static_stat10_id                        = incinerate_minimum_fuel_to_use
|static_stat10_value                     = 1000
|static_stat11_id                        = is_area_damage
|static_stat11_value                     = 1
|static_stat12_id                        = movement_speed_+%_final_while_performing_action
|static_stat12_value                     = -70
|static_stat13_id                        = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat13_value                     = 160
|static_stat14_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat14_value                     = 50
|static_stat15_id                        = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat15_value                     = 1
|static_stat16_id                        = active_skill_base_area_of_effect_radius
|static_stat16_value                     = 58
|static_stat17_id                        = active_skill_compounding_ignites
|static_stat17_value                     = 1
|static_stat18_id                        = incinerate_maximum_fuel
|static_stat18_value                     = 5000
|stat_text                               = Cone length is 5.8 metres
Ignites from a single use of this Skill Compound if not
from Ignited Ground
Deals (1.7-57.5) Fire Damage per second
Gains (7-2) milliseconds of fuel per Mana spent
Can store up to 5 seconds of fuel
Ignites as though dealing (2-83) to (4-124) Fire damage, every 0.075 seconds
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_stat_text                        = Deals 1.7 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 2 to 4 Fire damage, every 0.075 seconds
|level1_stat1_id                         = base_fire_damage_to_deal_per_minute
|level1_stat1_value                      = 101
|level1_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level1_stat2_value                      = 7
|level1_stat3_id                         = spell_minimum_base_fire_damage
|level1_stat3_value                      = 2
|level1_stat4_id                         = spell_maximum_base_fire_damage
|level1_stat4_value                      = 4
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_stat_text                        = Deals 2.3 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 3 to 5 Fire damage, every 0.075 seconds
|level2_stat1_id                         = base_fire_damage_to_deal_per_minute
|level2_stat1_value                      = 136
|level2_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level2_stat2_value                      = 7
|level2_stat3_id                         = spell_minimum_base_fire_damage
|level2_stat3_value                      = 3
|level2_stat4_id                         = spell_maximum_base_fire_damage
|level2_stat4_value                      = 5
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_stat_text                        = Deals 3.1 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 4 to 7 Fire damage, every 0.075 seconds
|level3_stat1_id                         = base_fire_damage_to_deal_per_minute
|level3_stat1_value                      = 187
|level3_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level3_stat2_value                      = 7
|level3_stat3_id                         = spell_minimum_base_fire_damage
|level3_stat3_value                      = 4
|level3_stat4_id                         = spell_maximum_base_fire_damage
|level3_stat4_value                      = 7
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_stat_text                        = Deals 4.1 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 6 to 9 Fire damage, every 0.075 seconds
|level4_stat1_id                         = base_fire_damage_to_deal_per_minute
|level4_stat1_value                      = 244
|level4_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level4_stat2_value                      = 7
|level4_stat3_id                         = spell_minimum_base_fire_damage
|level4_stat3_value                      = 6
|level4_stat4_id                         = spell_maximum_base_fire_damage
|level4_stat4_value                      = 9
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_stat_text                        = Deals 5.2 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 7 to 11 Fire damage, every 0.075 seconds
|level5_stat1_id                         = base_fire_damage_to_deal_per_minute
|level5_stat1_value                      = 309
|level5_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level5_stat2_value                      = 7
|level5_stat3_id                         = spell_minimum_base_fire_damage
|level5_stat3_value                      = 7
|level5_stat4_id                         = spell_maximum_base_fire_damage
|level5_stat4_value                      = 11
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_stat_text                        = Deals 6.4 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 9 to 14 Fire damage, every 0.075 seconds
|level6_stat1_id                         = base_fire_damage_to_deal_per_minute
|level6_stat1_value                      = 383
|level6_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level6_stat2_value                      = 7
|level6_stat3_id                         = spell_minimum_base_fire_damage
|level6_stat3_value                      = 9
|level6_stat4_id                         = spell_maximum_base_fire_damage
|level6_stat4_value                      = 14
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_stat_text                        = Deals 7.8 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 11 to 17 Fire damage, every 0.075 seconds
|level7_stat1_id                         = base_fire_damage_to_deal_per_minute
|level7_stat1_value                      = 466
|level7_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level7_stat2_value                      = 7
|level7_stat3_id                         = spell_minimum_base_fire_damage
|level7_stat3_value                      = 11
|level7_stat4_id                         = spell_maximum_base_fire_damage
|level7_stat4_value                      = 17
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_stat_text                        = Deals 9.3 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 13 to 20 Fire damage, every 0.075 seconds
|level8_stat1_id                         = base_fire_damage_to_deal_per_minute
|level8_stat1_value                      = 561
|level8_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level8_stat2_value                      = 7
|level8_stat3_id                         = spell_minimum_base_fire_damage
|level8_stat3_value                      = 13
|level8_stat4_id                         = spell_maximum_base_fire_damage
|level8_stat4_value                      = 20
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_stat_text                        = Deals 11.2 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 16 to 24 Fire damage, every 0.075 seconds
|level9_stat1_id                         = base_fire_damage_to_deal_per_minute
|level9_stat1_value                      = 669
|level9_stat2_id                         = incinerate_fuel_gain_per_mana_spent
|level9_stat2_value                      = 7
|level9_stat3_id                         = spell_minimum_base_fire_damage
|level9_stat3_value                      = 16
|level9_stat4_id                         = spell_maximum_base_fire_damage
|level9_stat4_value                      = 24
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_stat_text                       = Deals 13.2 Fire Damage per second
Gains 7 milliseconds of fuel per Mana spent
Ignites as though dealing 19 to 28 Fire damage, every 0.075 seconds
|level10_stat1_id                        = base_fire_damage_to_deal_per_minute
|level10_stat1_value                     = 791
|level10_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level10_stat2_value                     = 7
|level10_stat3_id                        = spell_minimum_base_fire_damage
|level10_stat3_value                     = 19
|level10_stat4_id                        = spell_maximum_base_fire_damage
|level10_stat4_value                     = 28
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_stat_text                       = Deals 15.5 Fire Damage per second
Gains 6 milliseconds of fuel per Mana spent
Ignites as though dealing 22 to 33 Fire damage, every 0.075 seconds
|level11_stat1_id                        = base_fire_damage_to_deal_per_minute
|level11_stat1_value                     = 930
|level11_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level11_stat2_value                     = 6
|level11_stat3_id                        = spell_minimum_base_fire_damage
|level11_stat3_value                     = 22
|level11_stat4_id                        = spell_maximum_base_fire_damage
|level11_stat4_value                     = 33
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_stat_text                       = Deals 18.1 Fire Damage per second
Gains 6 milliseconds of fuel per Mana spent
Ignites as though dealing 26 to 39 Fire damage, every 0.075 seconds
|level12_stat1_id                        = base_fire_damage_to_deal_per_minute
|level12_stat1_value                     = 1087
|level12_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level12_stat2_value                     = 6
|level12_stat3_id                        = spell_minimum_base_fire_damage
|level12_stat3_value                     = 26
|level12_stat4_id                        = spell_maximum_base_fire_damage
|level12_stat4_value                     = 39
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_stat_text                       = Deals 21.1 Fire Damage per second
Gains 6 milliseconds of fuel per Mana spent
Ignites as though dealing 30 to 46 Fire damage, every 0.075 seconds
|level13_stat1_id                        = base_fire_damage_to_deal_per_minute
|level13_stat1_value                     = 1266
|level13_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level13_stat2_value                     = 6
|level13_stat3_id                        = spell_minimum_base_fire_damage
|level13_stat3_value                     = 30
|level13_stat4_id                        = spell_maximum_base_fire_damage
|level13_stat4_value                     = 46
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_stat_text                       = Deals 24.5 Fire Damage per second
Gains 5 milliseconds of fuel per Mana spent
Ignites as though dealing 35 to 53 Fire damage, every 0.075 seconds
|level14_stat1_id                        = base_fire_damage_to_deal_per_minute
|level14_stat1_value                     = 1470
|level14_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level14_stat2_value                     = 5
|level14_stat3_id                        = spell_minimum_base_fire_damage
|level14_stat3_value                     = 35
|level14_stat4_id                        = spell_maximum_base_fire_damage
|level14_stat4_value                     = 53
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_stat_text                       = Deals 28.4 Fire Damage per second
Gains 5 milliseconds of fuel per Mana spent
Ignites as though dealing 41 to 61 Fire damage, every 0.075 seconds
|level15_stat1_id                        = base_fire_damage_to_deal_per_minute
|level15_stat1_value                     = 1702
|level15_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level15_stat2_value                     = 5
|level15_stat3_id                        = spell_minimum_base_fire_damage
|level15_stat3_value                     = 41
|level15_stat4_id                        = spell_maximum_base_fire_damage
|level15_stat4_value                     = 61
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_stat_text                       = Deals 32.8 Fire Damage per second
Gains 4 milliseconds of fuel per Mana spent
Ignites as though dealing 47 to 71 Fire damage, every 0.075 seconds
|level16_stat1_id                        = base_fire_damage_to_deal_per_minute
|level16_stat1_value                     = 1966
|level16_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level16_stat2_value                     = 4
|level16_stat3_id                        = spell_minimum_base_fire_damage
|level16_stat3_value                     = 47
|level16_stat4_id                        = spell_maximum_base_fire_damage
|level16_stat4_value                     = 71
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_stat_text                       = Deals 37.8 Fire Damage per second
Gains 4 milliseconds of fuel per Mana spent
Ignites as though dealing 54 to 82 Fire damage, every 0.075 seconds
|level17_stat1_id                        = base_fire_damage_to_deal_per_minute
|level17_stat1_value                     = 2267
|level17_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level17_stat2_value                     = 4
|level17_stat3_id                        = spell_minimum_base_fire_damage
|level17_stat3_value                     = 54
|level17_stat4_id                        = spell_maximum_base_fire_damage
|level17_stat4_value                     = 82
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_stat_text                       = Deals 43.5 Fire Damage per second
Gains 3 milliseconds of fuel per Mana spent
Ignites as though dealing 63 to 94 Fire damage, every 0.075 seconds
|level18_stat1_id                        = base_fire_damage_to_deal_per_minute
|level18_stat1_value                     = 2611
|level18_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level18_stat2_value                     = 3
|level18_stat3_id                        = spell_minimum_base_fire_damage
|level18_stat3_value                     = 63
|level18_stat4_id                        = spell_maximum_base_fire_damage
|level18_stat4_value                     = 94
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_stat_text                       = Deals 50.1 Fire Damage per second
Gains 3 milliseconds of fuel per Mana spent
Ignites as though dealing 72 to 108 Fire damage, every 0.075 seconds
|level19_stat1_id                        = base_fire_damage_to_deal_per_minute
|level19_stat1_value                     = 3004
|level19_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level19_stat2_value                     = 3
|level19_stat3_id                        = spell_minimum_base_fire_damage
|level19_stat3_value                     = 72
|level19_stat4_id                        = spell_maximum_base_fire_damage
|level19_stat4_value                     = 108
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_stat_text                       = Deals 57.5 Fire Damage per second
Gains 2 milliseconds of fuel per Mana spent
Ignites as though dealing 83 to 124 Fire damage, every 0.075 seconds
|level20_stat1_id                        = base_fire_damage_to_deal_per_minute
|level20_stat1_value                     = 3453
|level20_stat2_id                        = incinerate_fuel_gain_per_mana_spent
|level20_stat2_value                     = 2
|level20_stat3_id                        = spell_minimum_base_fire_damage
|level20_stat3_value                     = 83
|level20_stat4_id                        = spell_maximum_base_fire_damage
|level20_stat4_value                     = 124
|release_version                         = 0.1.0
}}
Incinerate is a fire spell skill. While channelling, you spray a cone of fire in front of you, igniting enemies, with the flames dealing more damage the longer you channel. The skill does not have a mana cost, and instead requires fuel gained by spending mana with other skills. If you have a Fire Infusion, it is spent to have the flames create ignited ground.

## Skill functions and interactions
* For the purposes of the Fire Exposure Support gem, Incinerate does Hit monsters, and will apply Exposure upon Igniting an enemy.
* Ignites are applied through Fake Hits.
* This spell can be used by Spell Totem, but totems will use your fuel.

## Gem level progression
{{Skill progression
|c1_abbr              = Fire Damage
Per Second
  |c1_header          = Deals x Fire Damage per second
  |c1_pattern_extract = Deals (%d+%.*%d*) Fire Damage per second
  |c1_pattern_value   = %s
|c2_abbr              = Fuel
Gain
  |c2_header          = Gains x milliseconds of fuel per Mana spent
  |c2_pattern_extract = Gains (%d+) milliseconds of fuel per Mana spent
  |c2_pattern_value   = %d
|c3_abbr              = Ignite
Damage
  |c3_header          = Ignites as though dealing x to y Fire damage, every 0.075 seconds
  |c3_pattern_extract = Ignites as though dealing (%d+) to (%d+) Fire damage
  |c3_pattern_value   = %d&nbsp;to&nbsp;%d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Burgeon I
|t1_2 = Ignite I
|t1_3 = Steadfast I
|t2_1 = Considered Casting
|t2_2 = Fiery Death
|t2_3 = Persistent Ground I
|t3_1 = Ignite II
|t3_2 = Persistent Ground II
|t3_3 = Stoicism I
|t4_1 = Burgeon II
|t4_2 = Searing Flame II
|t5_1 = Ignite III
|t5_2 = Persistent Ground III
|t5_3 = Stoicism II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now Deals 39-201.4 Fire Damage per second from Gem levels 9-20 (previously 11.2-57.6)  Now has a 50% movement speed penalty during skill use (previously 70%).
}}
{{Version history table row|0.4.0b|
* You can no longer gain fuel for Incinerate while your Spell Totem is using Incinerate.
}}
{{Version history table row|0.4.0|
* Incinerate: Now additionally deals 11.1 Fire Damage per second at Gem level 1, scaling to 57.5 Fire Damage per second at Gem level 20. Ignited Ground duration is now 8 seconds (previously 4). Now has Ignites from a single use of this Skill Compound if not from Ignited Ground. Quality now grants 20% more Ignite duration (previously ignite magnitude). Now gains 7-2 milliseconds of fuel per Mana spent (previously 10-5). Now can store up to 5 seconds of fuel (previously 10 seconds). No longer has multiple maximum stages or deals 30% more damage per stage. No longer has 50% Less Ignite duration. No longer has Inflicts 80% less Flammability Magnitude. Now ignites as though dealing 16 to 24 Fire damage at Gem level 9 (previously 80-120), scaling to 83 to 124 Fire damage at Gem level 20 (previously 414-622). Incinerate Fuel can no longer be gained while using Incinerate. Incinerate ignites every 75ms, this will be described on the skill gem in a future patch shortly after 0.4.0.
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. 
* Incinerate: Has been reworked, it now requires fuel gained by spending mana to use. It no longer has a mana cost itself, and no longer applies fire exposure. Its cast speed is now fixed and it gains a stage every 0.25 seconds. Its cone length is now 5.8 metres (previously 4.6). It now has 12 maximum stages (previously 8). It no longer creates burning ground by default. Instead, a fire infusion can be consumed to cause it to create ignited ground. Ignited ground radius is now 1.4 metres (previously 0.8 metres). Its minimum gem level is now 9 (previously 5). Beam now has 50% less Ignite Duration (previously 25%), and deals 30% more Damage per Stage (previously 40%). Beam now Ignites as though dealing 80-414 to 120-622 Fire Damage at Gem levels 9 to 20 (previously 66-314 to 99-470). Now inflicts 80% less Flammability Magnitude.
}}
{{Version history table row|0.2.0e|
* Incinerate's Fire Exposure Duration is now 8 seconds (previously 2 seconds).
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Incinerate now has 25% less Ignite Duration (previously 50%).
* Fixed a bug where Ignited Ground created by Incinerate was not dealing damage correctly compared to other sources of Ignited Ground.
* Added "Staged" tag.{{undocumented}}
}}
{{Version history table row|0.1.0d|
* To improve performance, Incinerate now creates circular areas of ignited ground instead of segments.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
