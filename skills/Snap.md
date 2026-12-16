# Snap
source: https://www.poe2wiki.net/wiki/Snap
last_edit: 2026-12-09T13:27:05Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Cold skill gems, Fire skill gems, Intelligence skill gems, Item tables without results, Lightning skill gems, Pages with broken item links, Payoff skill gems, Remnant skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Snap
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemColdSnap
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Lightning, Cold, Fire, Payoff, Remnant
|gem_tier                                = 5
|skill_id                                = SnapPlayer
|gem_description                         = Consume the elemental energy from a Frozen, Shocked or Ignited enemy, creating an elemental blast that leaves behind an Infusion Remnant. The blast will spread to other enemies affected by the same Ailment, but those blasts cannot spread further. Can also be cast on a Frostbolt to create a larger cold blast.
|active_skill_name                       = Snap
|cast_time                               = 0.5
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.5-10)% chance to spawn an additional Infusion Remnant
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = chance_%_to_spawn_another_infusion_remnant
|quality_type1_stat1_value               = 500
|static_stored_uses                      = 1
|static_cooldown                         = 4
|static_critical_strike_chance           = 13
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat1_value                      = 1
|static_stat2_id                         = can_perform_skill_while_moving
|static_stat2_value                      = 1
|static_stat3_id                         = is_area_damage
|static_stat3_value                      = 1
|static_stat4_id                         = movement_speed_+%_final_while_performing_action
|static_stat4_value                      = -70
|static_stat5_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat5_value                      = 160
|static_stat6_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat6_value                      = 50
|static_stat7_id                         = never_freeze
|static_stat7_value                      = 1
|static_stat8_id                         = never_ignite
|static_stat8_value                      = 1
|static_stat9_id                         = never_shock
|static_stat9_value                      = 1
|static_stat10_id                        = skill_is_infusion_skill
|static_stat10_value                     = 1
|static_stat11_id                        = snap_maximum_proliferation_depth
|static_stat11_value                     = 2
|static_stat12_id                        = snap_proliferation_base_delay_ms
|static_stat12_value                     = 50
|static_stat13_id                        = snap_proliferation_delay_range_ms
|static_stat13_value                     = 200
|static_stat14_id                        = active_skill_base_area_of_effect_radius
|static_stat14_value                     = 16
|static_stat15_id                        = active_skill_base_secondary_area_of_effect_radius
|static_stat15_value                     = 32
|static_stat16_id                        = snap_damage_+%_final_if_created_from_unique
|static_stat16_value                     = 50
|stat_text                               = Deals (14-473) to (21-709) Cold Damage
Enemy explosion radius is 1.6 metres
Frostbolt explosion radius is 3.2 metres
50% more damage with Hits for blasts originating
from a Unique enemy
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 8
|level1_stat_text                        = Deals 14 to 21 Cold Damage
|level1_stat1_id                         = spell_minimum_base_cold_damage
|level1_stat1_value                      = 14
|level1_stat2_id                         = spell_maximum_base_cold_damage
|level1_stat2_value                      = 21
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 10
|level2_stat_text                        = Deals 19 to 28 Cold Damage
|level2_stat1_id                         = spell_minimum_base_cold_damage
|level2_stat1_value                      = 19
|level2_stat2_id                         = spell_maximum_base_cold_damage
|level2_stat2_value                      = 28
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 12
|level3_stat_text                        = Deals 26 to 38 Cold Damage
|level3_stat1_id                         = spell_minimum_base_cold_damage
|level3_stat1_value                      = 26
|level3_stat2_id                         = spell_maximum_base_cold_damage
|level3_stat2_value                      = 38
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 14
|level4_stat_text                        = Deals 33 to 50 Cold Damage
|level4_stat1_id                         = spell_minimum_base_cold_damage
|level4_stat1_value                      = 33
|level4_stat2_id                         = spell_maximum_base_cold_damage
|level4_stat2_value                      = 50
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 16
|level5_stat_text                        = Deals 42 to 63 Cold Damage
|level5_stat1_id                         = spell_minimum_base_cold_damage
|level5_stat1_value                      = 42
|level5_stat2_id                         = spell_maximum_base_cold_damage
|level5_stat2_value                      = 63
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 18
|level6_stat_text                        = Deals 52 to 79 Cold Damage
|level6_stat1_id                         = spell_minimum_base_cold_damage
|level6_stat1_value                      = 52
|level6_stat2_id                         = spell_maximum_base_cold_damage
|level6_stat2_value                      = 79
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 21
|level7_stat_text                        = Deals 64 to 96 Cold Damage
|level7_stat1_id                         = spell_minimum_base_cold_damage
|level7_stat1_value                      = 64
|level7_stat2_id                         = spell_maximum_base_cold_damage
|level7_stat2_value                      = 96
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 24
|level8_stat_text                        = Deals 77 to 115 Cold Damage
|level8_stat1_id                         = spell_minimum_base_cold_damage
|level8_stat1_value                      = 77
|level8_stat2_id                         = spell_maximum_base_cold_damage
|level8_stat2_value                      = 115
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 27
|level9_stat_text                        = Deals 92 to 137 Cold Damage
|level9_stat1_id                         = spell_minimum_base_cold_damage
|level9_stat1_value                      = 92
|level9_stat2_id                         = spell_maximum_base_cold_damage
|level9_stat2_value                      = 137
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 30
|level10_stat_text                       = Deals 108 to 162 Cold Damage
|level10_stat1_id                        = spell_minimum_base_cold_damage
|level10_stat1_value                     = 108
|level10_stat2_id                        = spell_maximum_base_cold_damage
|level10_stat2_value                     = 162
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 34
|level11_stat_text                       = Deals 127 to 191 Cold Damage
|level11_stat1_id                        = spell_minimum_base_cold_damage
|level11_stat1_value                     = 127
|level11_stat2_id                        = spell_maximum_base_cold_damage
|level11_stat2_value                     = 191
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 38
|level12_stat_text                       = Deals 149 to 223 Cold Damage
|level12_stat1_id                        = spell_minimum_base_cold_damage
|level12_stat1_value                     = 149
|level12_stat2_id                        = spell_maximum_base_cold_damage
|level12_stat2_value                     = 223
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 43
|level13_stat_text                       = Deals 173 to 260 Cold Damage
|level13_stat1_id                        = spell_minimum_base_cold_damage
|level13_stat1_value                     = 173
|level13_stat2_id                        = spell_maximum_base_cold_damage
|level13_stat2_value                     = 260
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 48
|level14_stat_text                       = Deals 201 to 302 Cold Damage
|level14_stat1_id                        = spell_minimum_base_cold_damage
|level14_stat1_value                     = 201
|level14_stat2_id                        = spell_maximum_base_cold_damage
|level14_stat2_value                     = 302
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 53
|level15_stat_text                       = Deals 233 to 350 Cold Damage
|level15_stat1_id                        = spell_minimum_base_cold_damage
|level15_stat1_value                     = 233
|level15_stat2_id                        = spell_maximum_base_cold_damage
|level15_stat2_value                     = 350
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 59
|level16_stat_text                       = Deals 269 to 404 Cold Damage
|level16_stat1_id                        = spell_minimum_base_cold_damage
|level16_stat1_value                     = 269
|level16_stat2_id                        = spell_maximum_base_cold_damage
|level16_stat2_value                     = 404
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 65
|level17_stat_text                       = Deals 310 to 466 Cold Damage
|level17_stat1_id                        = spell_minimum_base_cold_damage
|level17_stat1_value                     = 310
|level17_stat2_id                        = spell_maximum_base_cold_damage
|level17_stat2_value                     = 466
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 73
|level18_stat_text                       = Deals 358 to 536 Cold Damage
|level18_stat1_id                        = spell_minimum_base_cold_damage
|level18_stat1_value                     = 358
|level18_stat2_id                        = spell_maximum_base_cold_damage
|level18_stat2_value                     = 536
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 80
|level19_stat_text                       = Deals 411 to 617 Cold Damage
|level19_stat1_id                        = spell_minimum_base_cold_damage
|level19_stat1_value                     = 411
|level19_stat2_id                        = spell_maximum_base_cold_damage
|level19_stat2_value                     = 617
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 89
|level20_stat_text                       = Deals 473 to 709 Cold Damage
|level20_stat1_id                        = spell_minimum_base_cold_damage
|level20_stat1_value                     = 473
|level20_stat2_id                        = spell_maximum_base_cold_damage
|level20_stat2_value                     = 709
|release_version                         = 0.1.0
}}
Snap is a spell skill. It can be used on a frostbolt or a enemy with ignite, shock, and/or freeze applied, detonating the orb or consuming the ailments to deal damage in an area and create an Elemental Infusion of the respective element.

## Skill functions and interactions
Can also be cast on Frostbolt spell to cause it to explode and create cold infusion remnant.

The Snap spread radius scales with area of effect. It will only spread to enemies affected by the same ailment as the enemy Snap was cast on.

## Gem level progression
{{Skill progression
|c1_abbr              = Cold
Damage
  |c1_header          = Deals x to y Cold Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Cold Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Rapid Casting I
|t1_3 = Rapid Casting I
|t2_1 = Harmonic Remnants I
|t2_2 = Inhibitor
|t3_1 = Elemental Focus
|t3_2 = Harmonic Remnants II
|t3_3 = Magnified Area II
|t4_1 = Bounty II
|t4_2 = Execute II
|t4_3 = Rapid Casting II
|t5_1 = Cold Mastery
|t5_2 = Fire Mastery
|t5_3 = Lightning Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has a Cast Time of 0.75 seconds (previously 0.5 seconds), and can now Consume Freeze multiple times on Rare and Unique Enemies.
* Now offered as a Tier 3 Skill Gem (previously Tier 5).
* No longer has 50% More damage with Hits for Explosions originating from a Unique Enemy.
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game.
* Cold Snap: Has been reworked, and renamed to Snap. It can now be used on any frozen, shocked or ignited enemy or on a Frostbolt, causing an explosion of the corresponding damage type and creating a remnant of the corresponding type from enemies. This explosion can chain react to a limited extent from enemies hit that are affected by the same ailment. Now deals 48-540 to 72-810 Cold Damage, 2-27 to 46-512 Lightning Damage, or 17-192 to 26-288 Fire Damage at Gem levels 5–20 (previously 70-670 to 105-1005 Cold Damage). Quality now grants 0-10% chance to spawn an additional remnant (previously 0-20% chance to not consume freeze). Cold Explosion now deals 50% more Damage against Unique Enemies. Now has a 4 second Cooldown.
}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Cold Snap now has an explosion radius of 1.6 metres (previously 0.7 metres).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
