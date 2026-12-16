# Contagion
source: https://www.poe2wiki.net/wiki/Contagion
last_edit: 2026-12-09T13:34:26Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Chaos skill gems, Duration skill gems, Intelligence skill gems, Item tables without results, Pages with broken item links, Repeatable skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Contagion
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = up_to_level_8_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemContagion
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Chaos, Duration, Repeatable
|gem_tier                                = 1
|skill_id                                = ContagionPlayer
|gem_description                         = Afflict a single enemy with a Debuff that deals Chaos damage over time. If the enemy dies while affected by Contagion, it spreads itself, Curses, and other Chaos damage over time Debuffs on the target to nearby enemies. This refreshes their durations. Reanimating or detonating a corpse affected by Contagion will cause the Minion or explosion to spread Contagion on hit.
|active_skill_name                       = Contagion
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Contagion targets (0.1-2) additional Enemies when Cast
|quality_type1_breakpoints               = 10.0
|quality_type1_stat1_id                  = contagion_number_of_additional_targets
|quality_type1_stat1_value               = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 5
|static_stat1_id                         = can_perform_skill_while_moving
|static_stat1_value                      = 1
|static_stat2_id                         = movement_speed_+%_final_while_performing_action
|static_stat2_value                      = -70
|static_stat3_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat3_value                      = 160
|static_stat4_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat4_value                      = 50
|static_stat5_id                         = pvp_skill_dot_attack_time_override_ms
|static_stat5_value                      = 10000
|static_stat6_id                         = spell_damage_modifiers_apply_to_skill_dot
|static_stat6_value                      = 1
|static_stat7_id                         = contagion_spread_magnitude_+%_final
|static_stat7_value                      = 100
|static_stat8_id                         = contagion_maximum_spread_magnitude_+%_final
|static_stat8_value                      = 300
|static_stat9_id                         = quality_display_contagion_is_gem
|static_stat9_value                      = 1
|static_stat10_id                        = active_skill_base_area_of_effect_radius
|static_stat10_value                     = 17
|static_stat11_id                        = base_skill_effect_duration
|static_stat11_value                     = 5000
|stat_text                               = Deals (1.9-93.9) Chaos damage per second
Modifiers to Spell Damage apply to Debuff's Damage over Time
Debuff deals 100% more Damage for each
time it has spread, up to 300%
Spread radius is 1.7 metres
Debuff duration is 5 seconds
|level1                                  = 1
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 8
|level1_stat_text                        = Deals 1.9 Chaos damage per second
|level1_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level1_stat1_value                      = 117
|level2                                  = 2
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 9
|level2_stat_text                        = Deals 2.8 Chaos damage per second
|level2_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level2_stat1_value                      = 169
|level3                                  = 3
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 11
|level3_stat_text                        = Deals 4.1 Chaos damage per second
|level3_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level3_stat1_value                      = 245
|level4                                  = 4
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 13
|level4_stat_text                        = Deals 5.5 Chaos damage per second
|level4_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level4_stat1_value                      = 332
|level5                                  = 5
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 15
|level5_stat_text                        = Deals 7.2 Chaos damage per second
|level5_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level5_stat1_value                      = 431
|level6                                  = 6
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 17
|level6_stat_text                        = Deals 9.1 Chaos damage per second
|level6_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level6_stat1_value                      = 544
|level7                                  = 7
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 19
|level7_stat_text                        = Deals 11.2 Chaos damage per second
|level7_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level7_stat1_value                      = 674
|level8                                  = 8
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 22
|level8_stat_text                        = Deals 13.7 Chaos damage per second
|level8_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level8_stat1_value                      = 822
|level9                                  = 9
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 25
|level9_stat_text                        = Deals 16.5 Chaos damage per second
|level9_stat1_id                         = base_chaos_damage_to_deal_per_minute
|level9_stat1_value                      = 991
|level10                                 = 10
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 28
|level10_stat_text                       = Deals 19.7 Chaos damage per second
|level10_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level10_stat1_value                     = 1184
|level11                                 = 11
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 32
|level11_stat_text                       = Deals 23.4 Chaos damage per second
|level11_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level11_stat1_value                     = 1405
|level12                                 = 12
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 36
|level12_stat_text                       = Deals 27.6 Chaos damage per second
|level12_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level12_stat1_value                     = 1658
|level13                                 = 13
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 40
|level13_stat_text                       = Deals 32.5 Chaos damage per second
|level13_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level13_stat1_value                     = 1949
|level14                                 = 14
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 45
|level14_stat_text                       = Deals 38 Chaos damage per second
|level14_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level14_stat1_value                     = 2282
|level15                                 = 15
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 50
|level15_stat_text                       = Deals 44.4 Chaos damage per second
|level15_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level15_stat1_value                     = 2664
|level16                                 = 16
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 55
|level16_stat_text                       = Deals 51.7 Chaos damage per second
|level16_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level16_stat1_value                     = 3103
|level17                                 = 17
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 61
|level17_stat_text                       = Deals 60.1 Chaos damage per second
|level17_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level17_stat1_value                     = 3608
|level18                                 = 18
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 68
|level18_stat_text                       = Deals 69.8 Chaos damage per second
|level18_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level18_stat1_value                     = 4190
|level19                                 = 19
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 75
|level19_stat_text                       = Deals 81 Chaos damage per second
|level19_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level19_stat1_value                     = 4861
|level20                                 = 20
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 83
|level20_stat_text                       = Deals 93.9 Chaos damage per second
|level20_stat1_id                        = base_chaos_damage_to_deal_per_minute
|level20_stat1_value                     = 5635
|release_version                         = 0.1.0
}}

Contagion is a spell skill that applies a debuff that deals chaos damage over time to a single enemy. If an enemy dies while affected by this debuff, it will spread that debuff to nearby enemies in an area, along with any curses and other chaos damage over time debuffs on it. If a skill detonates or reanimates a corpse that died while having the debuff, it will cause that skill to apply Contagion on hit.

## Skill functions and interactions
Other Chaos DoT debuffs in this game include {{sl|Essence Drain}}, Decay from Decaying Hex, and poison.

Enemies that are affected by Essence Drain's damage over time debuff appear to be prioritized targets when casting Contagion.

Contagion also spreads curses similarly to the damage over time debuff regardless of whether or not Decaying Hex is linked to the curse. This is particularly synergistic with Despair or Temporal Chains.

## Gem level progression
{{Skill progression
|c1_abbr              = Chaos
Damage
  |c1_header          = Deals x Chaos damage per second
  |c1_pattern_extract = Deals (%d+%.*%d*) Chaos damage per second
  |c1_pattern_value   = %s
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Minion Pact I
|t1_3 = Profanity I
|t2_1 = Acrimony
|t2_2 = Intense Agony
|t3_1 = Chaotic Freeze
|t3_2 = Drain Ailments
|t3_3 = Prolonged Duration II
|t4_1 = Derange
|t4_2 = Minion Pact II
|t5_1 = Chaos Mastery
|t5_2 = Profanity II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now spreads each Poison affecting the killed target to one enemy in range, rather than spreading each of them to all enemies. The poisons will each be spread to a different enemy if possible.
* Spreading behaviour for other Chaos damage over time debuffs is unchanged.
* Now has Inflicts 1-47 Decay per second at Gem levels 1 to 20.
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. Generally speaking, spells that do not have damage number changes called out below will have near-identical base damage at low levels, roughly 5% more damage at gem level 20, and roughly 20% more damage at gem level 30.
* Contagion: Quality now provides Contagion targets 0-2 additional Enemies when Cast, instead of +0-100% to Maximum Debuff Damage bonus from spreading.
* Removed "Barrageable" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
}}
{{Version history table row|0.1.0e|
* Increased the damage growth per level on Essence Drain, Contagion, Profane Ritual and Chaos Bolt (Wand Skill). Results in approximately 33% more damage at Gem Level 25.
}}
{{Version history table row|0.1.0d|
* Fixed a bug where the Contagion Skill was not spreading Poison.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{Reflist|refs=
}}

{{Navbox Skills}}
{{Sister|poewiki}}
