# Ice Nova
source: https://www.poe2wiki.net/wiki/Ice_Nova
last_edit: 2026-07-20T12:26:26Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Cold skill gems, Duration skill gems, Intelligence skill gems, Item tables without results, Nova skill gems, Pages with broken item links, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Ice Nova
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemIceNova
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Cold, Duration, Nova
|gem_tier                                = 1
|skill_id                                = IceNovaPlayer
|gem_description                         = Conjure a wave of ice in all directions, Knocking Back enemies based on how close they are to you. Casting Ice Nova targeting near a Frostbolt Projectile will cause it to originate from the Frostbolt instead of you. Consumes a Cold Infusion if possible to leave a patch of Chilled Ground.
|active_skill_name                       = Ice Nova
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% more Damage with Hits against Enemies that are Chilled
|quality_type1_stat1_id                  = active_skill_damage_+%_final_vs_chilled_enemies
|quality_type1_stat1_value               = 1000
|static_critical_strike_chance           = 12
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 8
|static_stat1_id                         = active_skill_consumes_a_cold_infusion
|static_stat1_value                      = 1
|static_stat2_id                         = base_skill_effect_duration
|static_stat2_value                      = 8000
|static_stat3_id                         = can_perform_skill_while_moving
|static_stat3_value                      = 1
|static_stat4_id                         = generic_knockback_+%_final_at_max_distance
|static_stat4_value                      = -90
|static_stat5_id                         = generic_knockback_+%_final_at_min_distance
|static_stat5_value                      = 50
|static_stat6_id                         = generic_knockback_distance_limit
|static_stat6_value                      = 20
|static_stat7_id                         = ice_nova_number_of_frost_bolts_to_cast_on
|static_stat7_value                      = 1
|static_stat8_id                         = is_area_damage
|static_stat8_value                      = 1
|static_stat9_id                         = movement_speed_+%_final_while_performing_action
|static_stat9_value                      = -70
|static_stat10_id                        = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat10_value                     = 160
|static_stat11_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat11_value                     = 50
|static_stat12_id                        = global_knockback
|static_stat12_value                     = 1
|static_stat13_id                        = active_skill_base_area_of_effect_radius
|static_stat13_value                     = 32
|stat_text                               = Deals (6-131) to (8-196) Cold Damage
(100-157)% more Magnitude of Chill inflicted
(100-157)% more Freeze Buildup
Knocks Back Enemies
Nova radius is 3.2 metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 7
|level1_stat_text                        = Deals 6 to 8 Cold Damage
100% more Magnitude of Chill inflicted
100% more Freeze Buildup
|level1_stat1_id                         = spell_minimum_base_cold_damage
|level1_stat1_value                      = 6
|level1_stat2_id                         = spell_maximum_base_cold_damage
|level1_stat2_value                      = 8
|level1_stat3_id                         = active_skill_chill_effect_+%_final
|level1_stat3_value                      = 100
|level1_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level1_stat4_value                      = 100
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 8
|level2_stat_text                        = Deals 7 to 10 Cold Damage
103% more Magnitude of Chill inflicted
103% more Freeze Buildup
|level2_stat1_id                         = spell_minimum_base_cold_damage
|level2_stat1_value                      = 7
|level2_stat2_id                         = spell_maximum_base_cold_damage
|level2_stat2_value                      = 10
|level2_stat3_id                         = active_skill_chill_effect_+%_final
|level2_stat3_value                      = 103
|level2_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level2_stat4_value                      = 103
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 10
|level3_stat_text                        = Deals 9 to 13 Cold Damage
106% more Magnitude of Chill inflicted
106% more Freeze Buildup
|level3_stat1_id                         = spell_minimum_base_cold_damage
|level3_stat1_value                      = 9
|level3_stat2_id                         = spell_maximum_base_cold_damage
|level3_stat2_value                      = 13
|level3_stat3_id                         = active_skill_chill_effect_+%_final
|level3_stat3_value                      = 106
|level3_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level3_stat4_value                      = 106
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 11
|level4_stat_text                        = Deals 11 to 17 Cold Damage
109% more Magnitude of Chill inflicted
109% more Freeze Buildup
|level4_stat1_id                         = spell_minimum_base_cold_damage
|level4_stat1_value                      = 11
|level4_stat2_id                         = spell_maximum_base_cold_damage
|level4_stat2_value                      = 17
|level4_stat3_id                         = active_skill_chill_effect_+%_final
|level4_stat3_value                      = 109
|level4_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level4_stat4_value                      = 109
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 13
|level5_stat_text                        = Deals 14 to 21 Cold Damage
112% more Magnitude of Chill inflicted
112% more Freeze Buildup
|level5_stat1_id                         = spell_minimum_base_cold_damage
|level5_stat1_value                      = 14
|level5_stat2_id                         = spell_maximum_base_cold_damage
|level5_stat2_value                      = 21
|level5_stat3_id                         = active_skill_chill_effect_+%_final
|level5_stat3_value                      = 112
|level5_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level5_stat4_value                      = 112
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 15
|level6_stat_text                        = Deals 17 to 26 Cold Damage
115% more Magnitude of Chill inflicted
115% more Freeze Buildup
|level6_stat1_id                         = spell_minimum_base_cold_damage
|level6_stat1_value                      = 17
|level6_stat2_id                         = spell_maximum_base_cold_damage
|level6_stat2_value                      = 26
|level6_stat3_id                         = active_skill_chill_effect_+%_final
|level6_stat3_value                      = 115
|level6_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level6_stat4_value                      = 115
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 17
|level7_stat_text                        = Deals 21 to 31 Cold Damage
118% more Magnitude of Chill inflicted
118% more Freeze Buildup
|level7_stat1_id                         = spell_minimum_base_cold_damage
|level7_stat1_value                      = 21
|level7_stat2_id                         = spell_maximum_base_cold_damage
|level7_stat2_value                      = 31
|level7_stat3_id                         = active_skill_chill_effect_+%_final
|level7_stat3_value                      = 118
|level7_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level7_stat4_value                      = 118
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 20
|level8_stat_text                        = Deals 25 to 37 Cold Damage
121% more Magnitude of Chill inflicted
121% more Freeze Buildup
|level8_stat1_id                         = spell_minimum_base_cold_damage
|level8_stat1_value                      = 25
|level8_stat2_id                         = spell_maximum_base_cold_damage
|level8_stat2_value                      = 37
|level8_stat3_id                         = active_skill_chill_effect_+%_final
|level8_stat3_value                      = 121
|level8_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level8_stat4_value                      = 121
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 22
|level9_stat_text                        = Deals 29 to 44 Cold Damage
124% more Magnitude of Chill inflicted
124% more Freeze Buildup
|level9_stat1_id                         = spell_minimum_base_cold_damage
|level9_stat1_value                      = 29
|level9_stat2_id                         = spell_maximum_base_cold_damage
|level9_stat2_value                      = 44
|level9_stat3_id                         = active_skill_chill_effect_+%_final
|level9_stat3_value                      = 124
|level9_stat4_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level9_stat4_value                      = 124
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 25
|level10_stat_text                       = Deals 34 to 51 Cold Damage
127% more Magnitude of Chill inflicted
127% more Freeze Buildup
|level10_stat1_id                        = spell_minimum_base_cold_damage
|level10_stat1_value                     = 34
|level10_stat2_id                        = spell_maximum_base_cold_damage
|level10_stat2_value                     = 51
|level10_stat3_id                        = active_skill_chill_effect_+%_final
|level10_stat3_value                     = 127
|level10_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level10_stat4_value                     = 127
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 28
|level11_stat_text                       = Deals 40 to 60 Cold Damage
130% more Magnitude of Chill inflicted
130% more Freeze Buildup
|level11_stat1_id                        = spell_minimum_base_cold_damage
|level11_stat1_value                     = 40
|level11_stat2_id                        = spell_maximum_base_cold_damage
|level11_stat2_value                     = 60
|level11_stat3_id                        = active_skill_chill_effect_+%_final
|level11_stat3_value                     = 130
|level11_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level11_stat4_value                     = 130
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 32
|level12_stat_text                       = Deals 46 to 69 Cold Damage
133% more Magnitude of Chill inflicted
133% more Freeze Buildup
|level12_stat1_id                        = spell_minimum_base_cold_damage
|level12_stat1_value                     = 46
|level12_stat2_id                        = spell_maximum_base_cold_damage
|level12_stat2_value                     = 69
|level12_stat3_id                        = active_skill_chill_effect_+%_final
|level12_stat3_value                     = 133
|level12_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level12_stat4_value                     = 133
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 36
|level13_stat_text                       = Deals 53 to 79 Cold Damage
136% more Magnitude of Chill inflicted
136% more Freeze Buildup
|level13_stat1_id                        = spell_minimum_base_cold_damage
|level13_stat1_value                     = 53
|level13_stat2_id                        = spell_maximum_base_cold_damage
|level13_stat2_value                     = 79
|level13_stat3_id                        = active_skill_chill_effect_+%_final
|level13_stat3_value                     = 136
|level13_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level13_stat4_value                     = 136
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 40
|level14_stat_text                       = Deals 61 to 91 Cold Damage
139% more Magnitude of Chill inflicted
139% more Freeze Buildup
|level14_stat1_id                        = spell_minimum_base_cold_damage
|level14_stat1_value                     = 61
|level14_stat2_id                        = spell_maximum_base_cold_damage
|level14_stat2_value                     = 91
|level14_stat3_id                        = active_skill_chill_effect_+%_final
|level14_stat3_value                     = 139
|level14_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level14_stat4_value                     = 139
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 44
|level15_stat_text                       = Deals 69 to 104 Cold Damage
142% more Magnitude of Chill inflicted
142% more Freeze Buildup
|level15_stat1_id                        = spell_minimum_base_cold_damage
|level15_stat1_value                     = 69
|level15_stat2_id                        = spell_maximum_base_cold_damage
|level15_stat2_value                     = 104
|level15_stat3_id                        = active_skill_chill_effect_+%_final
|level15_stat3_value                     = 142
|level15_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level15_stat4_value                     = 142
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 49
|level16_stat_text                       = Deals 79 to 119 Cold Damage
145% more Magnitude of Chill inflicted
145% more Freeze Buildup
|level16_stat1_id                        = spell_minimum_base_cold_damage
|level16_stat1_value                     = 79
|level16_stat2_id                        = spell_maximum_base_cold_damage
|level16_stat2_value                     = 119
|level16_stat3_id                        = active_skill_chill_effect_+%_final
|level16_stat3_value                     = 145
|level16_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level16_stat4_value                     = 145
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 55
|level17_stat_text                       = Deals 90 to 135 Cold Damage
148% more Magnitude of Chill inflicted
148% more Freeze Buildup
|level17_stat1_id                        = spell_minimum_base_cold_damage
|level17_stat1_value                     = 90
|level17_stat2_id                        = spell_maximum_base_cold_damage
|level17_stat2_value                     = 135
|level17_stat3_id                        = active_skill_chill_effect_+%_final
|level17_stat3_value                     = 148
|level17_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level17_stat4_value                     = 148
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 61
|level18_stat_text                       = Deals 102 to 153 Cold Damage
151% more Magnitude of Chill inflicted
151% more Freeze Buildup
|level18_stat1_id                        = spell_minimum_base_cold_damage
|level18_stat1_value                     = 102
|level18_stat2_id                        = spell_maximum_base_cold_damage
|level18_stat2_value                     = 153
|level18_stat3_id                        = active_skill_chill_effect_+%_final
|level18_stat3_value                     = 151
|level18_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level18_stat4_value                     = 151
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 67
|level19_stat_text                       = Deals 116 to 173 Cold Damage
154% more Magnitude of Chill inflicted
154% more Freeze Buildup
|level19_stat1_id                        = spell_minimum_base_cold_damage
|level19_stat1_value                     = 116
|level19_stat2_id                        = spell_maximum_base_cold_damage
|level19_stat2_value                     = 173
|level19_stat3_id                        = active_skill_chill_effect_+%_final
|level19_stat3_value                     = 154
|level19_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level19_stat4_value                     = 154
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 74
|level20_stat_text                       = Deals 131 to 196 Cold Damage
157% more Magnitude of Chill inflicted
157% more Freeze Buildup
|level20_stat1_id                        = spell_minimum_base_cold_damage
|level20_stat1_value                     = 131
|level20_stat2_id                        = spell_maximum_base_cold_damage
|level20_stat2_value                     = 196
|level20_stat3_id                        = active_skill_chill_effect_+%_final
|level20_stat3_value                     = 157
|level20_stat4_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level20_stat4_value                     = 157
|release_version                         = 0.1.0
}}

Ice Nova is a cold spell that deals damage and knocks enemies back in a wave centered either on the player or a Frostbolt projectile.

## Skill functions and interactions
Casting Ice Nova targeting near a Frostbolt Projectile will cause it to originate from the Frostbolt instead of you.

## Gem level progression
{{Skill progression
|c1_abbr              = Cold
Damage
  |c1_header          = Deals x to y Cold Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Cold Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
|c2_abbr              = Chill
Magnitude
  |c2_header          = x% more Magnitude of Chill inflicted
  |c2_pattern_extract = (%d+)%% more Magnitude of Chill inflicted
  |c2_pattern_value   = %d%%
|c3_abbr              = Freeze
Buildup
  |c3_header          = x% more Freeze Buildup
  |c3_pattern_extract = (%d+)%% more Freeze Buildup
  |c3_pattern_value   = %d%%
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Deep Freeze
|t1_2 = Hourglass
|t1_3 = Magnified Area I
|t2_1 = Considered Casting
|t2_2 = Encroaching Ground
|t2_3 = Rising Tempest
|t3_1 = Astral Projection
|t3_2 = Execrate
|t3_3 = Inexorable Critical I
|t4_1 = Cold Exposure
|t4_2 = Rapid Casting II
|t5_1 = Cold Mastery
|t5_2 = Persistent Ground III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Is no longer able to originate from Frostbolt while cascading sideways. 
}}
{{Version history table row|0.4.0|
* Ice Nova: Cold-Infused Ice Nova explosion and Chilled Ground radius are now 4.8 metres (previously 3.2). Cold-Infused Ice Nova now Deals 15 to 22 Cold Damage at Gem level 1-20 (previously 13-20), scaling to 448 to 672 Cold Damage at Gem level 20 (previously 394 to 591).
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. Generally speaking, spells that do not have damage number changes called out below will have near-identical base damage at low levels, roughly 5% more damage at gem level 20, and roughly 20% more damage at gem level 30.
* Ice Nova: Can now consume a Cold Infusion to deal more damage and create an area of chilled ground.
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0e|
* The Freeze Buildup from Ice Nova and Ice Nova when cast near a Frostbolt are now matching. Ice Nova now has 100-157% more Freeze Buildup at Gem levels 1-20 (previously 50% only when cast on Frostbolt).
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}

{{Sister|poewiki}}
