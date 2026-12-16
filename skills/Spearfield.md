# Spearfield
source: https://www.poe2wiki.net/wiki/Spearfield
last_edit: 2025-12-16T21:41:40Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Dexterity skill gems, Duration skill gems, Hazard skill gems, Item tables without results, Melee skill gems, Pages with broken item links, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Spearfield
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemSpearfield
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Attack, AoE, Melee, Sustained, Duration, Hazard
|gem_tier                                = 5
|skill_id                                = SpearfieldPlayer
|gem_description                         = Stab the ground causing multiple spears to burst out of the ground in front of you in a large area. The spears remain for a duration, or explode when enemies touch them, damaging and Maiming them.
|active_skill_name                       = Spearfield
|item_class_id_restriction               = Spear
|equipment_requirement                   = Spear
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Hazards created by this Skill have (0.5-10)% chance to rearm after they are triggered
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = hazard_rearm_%_chance
|quality_type1_stat1_value               = 500
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 70
|static_duration                         = 10
|static_stat1_id                         = active_skill_base_secondary_area_of_effect_radius
|static_stat1_value                      = 6
|static_stat2_id                         = attack_maximum_action_distance_+
|static_stat2_value                      = 40
|static_stat3_id                         = base_deal_no_damage
|static_stat3_value                      = 1
|static_stat4_id                         = global_maim_on_hit
|static_stat4_value                      = 1
|static_stat5_id                         = is_area_damage
|static_stat5_value                      = 1
|static_stat6_id                         = spearfield_maim_slows_an_additional_%
|static_stat6_value                      = 10
|static_stat7_id                         = spear_wall_cm_per_spear
|static_stat7_value                      = 20
|static_stat8_id                         = ice_crystals_hazard_damage_+%_final_for_first_500_ms_when_not_killed_by_self
|static_stat8_value                      = -80
|static_stat9_id                         = base_skill_effect_duration
|static_stat9_value                      = 10000
|static_stat10_id                        = spear_wall_maximum_active_spears
|static_stat10_value                     = 70
|stat_text                               = Creates 1 Spear per 0.2 metres of Radius
80% less damage if destroyed within 0.5 seconds by something other than you
Spears emerge within a (4-6.9) metre length cone
Spear duration is 10 seconds
Maximum 70 active spears
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 5
|level1_stat_text                        = Spears emerge within a 4 metre length cone
|level1_stat1_id                         = active_skill_base_area_of_effect_radius
|level1_stat1_value                      = 40
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 6
|level2_stat_text                        = Spears emerge within a 4.2 metre length cone
|level2_stat1_id                         = active_skill_base_area_of_effect_radius
|level2_stat1_value                      = 42
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 7
|level3_stat_text                        = Spears emerge within a 4.3 metre length cone
|level3_stat1_id                         = active_skill_base_area_of_effect_radius
|level3_stat1_value                      = 43
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 8
|level4_stat_text                        = Spears emerge within a 4.5 metre length cone
|level4_stat1_id                         = active_skill_base_area_of_effect_radius
|level4_stat1_value                      = 45
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 9
|level5_stat_text                        = Spears emerge within a 4.6 metre length cone
|level5_stat1_id                         = active_skill_base_area_of_effect_radius
|level5_stat1_value                      = 46
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 11
|level6_stat_text                        = Spears emerge within a 4.8 metre length cone
|level6_stat1_id                         = active_skill_base_area_of_effect_radius
|level6_stat1_value                      = 48
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 12
|level7_stat_text                        = Spears emerge within a 4.9 metre length cone
|level7_stat1_id                         = active_skill_base_area_of_effect_radius
|level7_stat1_value                      = 49
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 13
|level8_stat_text                        = Spears emerge within a 5.1 metre length cone
|level8_stat1_id                         = active_skill_base_area_of_effect_radius
|level8_stat1_value                      = 51
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 15
|level9_stat_text                        = Spears emerge within a 5.2 metre length cone
|level9_stat1_id                         = active_skill_base_area_of_effect_radius
|level9_stat1_value                      = 52
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 16
|level10_stat_text                       = Spears emerge within a 5.4 metre length cone
|level10_stat1_id                        = active_skill_base_area_of_effect_radius
|level10_stat1_value                     = 54
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 18
|level11_stat_text                       = Spears emerge within a 5.5 metre length cone
|level11_stat1_id                        = active_skill_base_area_of_effect_radius
|level11_stat1_value                     = 55
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 20
|level12_stat_text                       = Spears emerge within a 5.7 metre length cone
|level12_stat1_id                        = active_skill_base_area_of_effect_radius
|level12_stat1_value                     = 57
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 22
|level13_stat_text                       = Spears emerge within a 5.8 metre length cone
|level13_stat1_id                        = active_skill_base_area_of_effect_radius
|level13_stat1_value                     = 58
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 24
|level14_stat_text                       = Spears emerge within a 6 metre length cone
|level14_stat1_id                        = active_skill_base_area_of_effect_radius
|level14_stat1_value                     = 60
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 26
|level15_stat_text                       = Spears emerge within a 6.1 metre length cone
|level15_stat1_id                        = active_skill_base_area_of_effect_radius
|level15_stat1_value                     = 61
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 28
|level16_stat_text                       = Spears emerge within a 6.3 metre length cone
|level16_stat1_id                        = active_skill_base_area_of_effect_radius
|level16_stat1_value                     = 63
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 31
|level17_stat_text                       = Spears emerge within a 6.4 metre length cone
|level17_stat1_id                        = active_skill_base_area_of_effect_radius
|level17_stat1_value                     = 64
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 33
|level18_stat_text                       = Spears emerge within a 6.6 metre length cone
|level18_stat1_id                        = active_skill_base_area_of_effect_radius
|level18_stat1_value                     = 66
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 36
|level19_stat_text                       = Spears emerge within a 6.7 metre length cone
|level19_stat1_id                        = active_skill_base_area_of_effect_radius
|level19_stat1_value                     = 67
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 39
|level20_stat_text                       = Spears emerge within a 6.9 metre length cone
|level20_stat1_id                        = active_skill_base_area_of_effect_radius
|level20_stat1_value                     = 69
|release_version                         = 0.2.0
}}

Spearfield is a spear skill.

__TOC__

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Cone
Length
  |c1_header          = Spears emerge within a x metre length cone
  |c1_pattern_extract = Spears emerge within a (%d+%.*%d*) metre length cone
  |c1_pattern_value   = %s
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Rage I
|t1_3 = Slow Potency
|t2_1 = Blind I
|t2_2 = Brutality II
|t2_3 = Pin II
|t3_1 = Haemocrystals
|t3_2 = Knockback
|t3_3 = Prolonged Duration II
|t4_1 = Controlled Hazard
|t4_2 = Delayed Reaction
|t4_3 = Rage II
|t5_1 = Brutality III
|t5_2 = Rage III
|t5_3 = Rearm II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Spearfield: Now deals 73-204% of Attack Damage at Gem levels 5-20 (previously 17-49%). It now deals 80% less damage in the first 0.5 seconds of its duration. It no longer has an (unintentionally hidden) 300% more damage after 0.5 seconds.
}}
{{Version history table row|0.2.0e|
* Spearfield now has a Spear duration of 10 seconds (previously 6). The Explosion now deals 17-49% of Attack Damage at Gem levels 5-20 (previously 17-37%).
}}
{{Version history table row|0.2.0d|
* Cull the Weak is offered at uncut gem tier 3+. Spearfield has been moved from tier 3+ to tier 5+.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
