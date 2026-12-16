# Barrage
source: https://www.poe2wiki.net/wiki/Barrage
last_edit: 2026-12-06T23:44:35Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff skill gems, Dexterity skill gems, Duration skill gems, Item tables without results, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Barrage
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemBarrage
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Spell, Buff, Duration
|gem_tier                                = 5
|skill_id                                = BarragePlayer
|gem_description                         = Ready a volley of arrows or spears, Empowering your next Repeatable Bow or Projectile Spear Attack to Repeat multiple times. Consumes your Frenzy Charges on use to add additional repeats.
|active_skill_name                       = Barrage
|item_class_id_restriction               = Spear, Bow
|equipment_requirement                   = Spear, Bow
|cast_time                               = 0.7
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Repeats deal +(0.25-5)% more Damage
|quality_type1_breakpoints               = 4.0
|quality_type1_stat1_id                  = empower_barrage_damage_-%_final_with_repeated_projectiles
|quality_type1_stat1_value               = -250
|static_stored_uses                      = 1
|static_cooldown                         = 2
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 5
|static_stat1_id                         = active_skill_ignore_setting_aim_stance
|static_stat1_value                      = 1
|static_stat2_id                         = base_deal_no_damage
|static_stat2_value                      = 1
|static_stat3_id                         = can_perform_skill_while_moving
|static_stat3_value                      = 1
|static_stat4_id                         = movement_speed_+%_final_while_performing_action
|static_stat4_value                      = -70
|static_stat5_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat5_value                      = 160
|static_stat6_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat6_value                      = 50
|static_stat7_id                         = empower_barrage_base_number_of_barrage_repeats
|static_stat7_value                      = 2
|static_stat8_id                         = empower_barrage_number_of_barrage_repeats_per_frenzy_charge
|static_stat8_value                      = 1
|static_stat9_id                         = empower_barrage_damage_-%_final_with_repeated_projectiles
|static_stat9_value                      = 50
|static_stat10_id                        = quality_display_barrage_is_gem
|static_stat10_value                     = 1
|static_stat11_id                        = base_skill_effect_duration
|static_stat11_value                     = 5000
|stat_text                               = Empowered Attacks Repeat +2 times, and a further +1 time per Frenzy Charge consumed
Repeats deal 50% less Damage
(600-410)% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
Maximum Buff duration is 5 seconds
|level1                                  = 1
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 11
|level1_stat_text                        = 600% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level1_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level1_stat1_value                      = 600
|level1_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level1_stat2_value                      = 30000
|level2                                  = 2
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 13
|level2_stat_text                        = 590% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level2_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level2_stat1_value                      = 590
|level2_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level2_stat2_value                      = 30000
|level3                                  = 3
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 14
|level3_stat_text                        = 580% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level3_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level3_stat1_value                      = 580
|level3_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level3_stat2_value                      = 30000
|level4                                  = 4
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 16
|level4_stat_text                        = 570% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level4_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level4_stat1_value                      = 570
|level4_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level4_stat2_value                      = 30000
|level5                                  = 5
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 18
|level5_stat_text                        = 560% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level5_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level5_stat1_value                      = 560
|level5_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level5_stat2_value                      = 30000
|level6                                  = 6
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 20
|level6_stat_text                        = 550% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level6_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level6_stat1_value                      = 550
|level6_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level6_stat2_value                      = 30000
|level7                                  = 7
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 21
|level7_stat_text                        = 540% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level7_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level7_stat1_value                      = 540
|level7_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level7_stat2_value                      = 30000
|level8                                  = 8
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 23
|level8_stat_text                        = 530% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level8_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level8_stat1_value                      = 530
|level8_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level8_stat2_value                      = 30000
|level9                                  = 9
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 25
|level9_stat_text                        = 520% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level9_stat1_id                         = empower_barrage_cooldown_%_of_attack_time
|level9_stat1_value                      = 520
|level9_stat2_id                         = empowered_barrage_maximum_cooldown_ms
|level9_stat2_value                      = 30000
|level10                                 = 10
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 27
|level10_stat_text                       = 510% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level10_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level10_stat1_value                     = 510
|level10_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level10_stat2_value                     = 30000
|level11                                 = 11
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 29
|level11_stat_text                       = 500% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level11_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level11_stat1_value                     = 500
|level11_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level11_stat2_value                     = 30000
|level12                                 = 12
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 31
|level12_stat_text                       = 490% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level12_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level12_stat1_value                     = 490
|level12_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level12_stat2_value                     = 30000
|level13                                 = 13
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 34
|level13_stat_text                       = 480% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level13_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level13_stat1_value                     = 480
|level13_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level13_stat2_value                     = 30000
|level14                                 = 14
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 36
|level14_stat_text                       = 470% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level14_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level14_stat1_value                     = 470
|level14_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level14_stat2_value                     = 30000
|level15                                 = 15
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 38
|level15_stat_text                       = 460% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level15_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level15_stat1_value                     = 460
|level15_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level15_stat2_value                     = 30000
|level16                                 = 16
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 41
|level16_stat_text                       = 450% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level16_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level16_stat1_value                     = 450
|level16_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level16_stat2_value                     = 30000
|level17                                 = 17
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 43
|level17_stat_text                       = 440% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level17_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level17_stat1_value                     = 440
|level17_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level17_stat2_value                     = 30000
|level18                                 = 18
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 46
|level18_stat_text                       = 430% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level18_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level18_stat1_value                     = 430
|level18_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level18_stat2_value                     = 30000
|level19                                 = 19
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 48
|level19_stat_text                       = 420% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level19_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level19_stat1_value                     = 420
|level19_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level19_stat2_value                     = 30000
|level20                                 = 20
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 51
|level20_stat_text                       = 410% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
|level20_stat1_id                        = empower_barrage_cooldown_%_of_attack_time
|level20_stat1_value                     = 410
|level20_stat2_id                        = empowered_barrage_maximum_cooldown_ms
|level20_stat2_value                     = 30000
|release_version                         = 0.1.0
}}

Barrage is a buff spell skill which requires a bow or spear.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Repeated
Skill's Cooldown
  |c1_header          = x% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
  |c1_pattern_extract = (%d+)%% of Empowered Skill's attack time is added to this skill's cooldown, to a maximum of 30 seconds
  |c1_pattern_value   = %d%%
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Perpetual Charge
|t2_1 = Heightened Charges
|t2_2 = Lifetap
|t3_1 = Cooldown Recovery I
|t3_2 = Prolonged Duration II
|t4_1 = Cooldown Recovery II
|t4_2 = Efficiency II
|t5_1 = Second Wind III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Barrage Repeats now deal 50% less Damage at all Gem levels (previously 23-15% at Gem levels 5-20). 560-410% of repeated Skill's attack time is now added to this skill's cooldown, to a maximum of 30 seconds at Gem levels 5-20 (previously 1440-1215%). Quality now causes Repeats to deal +0-5% more Damage (previously +0-15%).
}}
{{Version history table row|0.1.0e|
* Barrage now has 25% Less damage on Barraged Attacks [From 60% Less] at Level 1, same Scaling Per Level.
* Barrage now has +2 Repeats base, from +1.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
