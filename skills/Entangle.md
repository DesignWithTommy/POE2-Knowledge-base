# Entangle
source: https://www.poe2wiki.net/wiki/Entangle
last_edit: 2026-06-22T22:36:38Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Duration skill gems, Item tables without results, Pages with broken item links, Physical skill gems, Plant skill gems, Spell skill gems, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Entangle
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemEntangle
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|intelligence_percent                    = 50
|gem_tags                                = Spell, AoE, Sustained, Physical, Duration, Plant
|gem_tier                                = 1
|skill_id                                = EntanglePlayer
|gem_description                         = Conjures a rootbound fissure that crawls forward, damaging enemies in its path. While the fissure persists, vines lash out from it and attach to nearby enemies, damaging and Slowing them.
|active_skill_name                       = Entangle
|cast_time                               = 0.9
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% chance to create an additional Fissure
|quality_type1_stat1_id                  = skill_additional_fissure_chance_%
|quality_type1_stat1_value               = 1000
|static_critical_strike_chance           = 10
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 8
|static_stat1_id                         = can_perform_skill_while_moving
|static_stat1_value                      = 1
|static_stat2_id                         = is_area_damage
|static_stat2_value                      = 1
|static_stat3_id                         = movement_speed_+%_final_while_performing_action
|static_stat3_value                      = -70
|static_stat4_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat4_value                      = 160
|static_stat5_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat5_value                      = 50
|static_stat6_id                         = visual_hit_effect_physical_is_plant
|static_stat6_value                      = 1
|static_stat7_id                         = active_skill_base_area_of_effect_radius
|static_stat7_value                      = 80
|static_stat8_id                         = active_skill_base_secondary_area_of_effect_radius
|static_stat8_value                      = 15
|static_stat9_id                         = base_skill_effect_duration
|static_stat9_value                      = 8000
|static_stat10_id                        = entangle_apply_vines_every_X_ms
|static_stat10_value                     = 100
|static_stat11_id                        = entangle_duration_speed_+%_when_wet
|static_stat11_value                     = -25
|stat_text                               = Deals (4-111) to (6-167) Physical Damage
Fissure length is 8 metres
Attaches Vines to enemies within 1.5 metres
Limit (4-8) Fissures
Fissure duration is 8 seconds
Attaches a Vine every 0.1 seconds
Overgrown fissures expire 25% slower
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 9
|level1_stat_text                        = Deals 4 to 6 Physical Damage
Limit 4 Fissures
|level1_stat1_id                         = spell_minimum_base_physical_damage
|level1_stat1_value                      = 4
|level1_stat2_id                         = spell_maximum_base_physical_damage
|level1_stat2_value                      = 6
|level1_stat3_id                         = base_number_of_entangle_roots_allowed
|level1_stat3_value                      = 4
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 11
|level2_stat_text                        = Deals 5 to 8 Physical Damage
Limit 4 Fissures
|level2_stat1_id                         = spell_minimum_base_physical_damage
|level2_stat1_value                      = 5
|level2_stat2_id                         = spell_maximum_base_physical_damage
|level2_stat2_value                      = 8
|level2_stat3_id                         = base_number_of_entangle_roots_allowed
|level2_stat3_value                      = 4
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 12
|level3_stat_text                        = Deals 7 to 10 Physical Damage
Limit 4 Fissures
|level3_stat1_id                         = spell_minimum_base_physical_damage
|level3_stat1_value                      = 7
|level3_stat2_id                         = spell_maximum_base_physical_damage
|level3_stat2_value                      = 10
|level3_stat3_id                         = base_number_of_entangle_roots_allowed
|level3_stat3_value                      = 4
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 15
|level4_stat_text                        = Deals 9 to 13 Physical Damage
Limit 4 Fissures
|level4_stat1_id                         = spell_minimum_base_physical_damage
|level4_stat1_value                      = 9
|level4_stat2_id                         = spell_maximum_base_physical_damage
|level4_stat2_value                      = 13
|level4_stat3_id                         = base_number_of_entangle_roots_allowed
|level4_stat3_value                      = 4
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 17
|level5_stat_text                        = Deals 11 to 17 Physical Damage
Limit 5 Fissures
|level5_stat1_id                         = spell_minimum_base_physical_damage
|level5_stat1_value                      = 11
|level5_stat2_id                         = spell_maximum_base_physical_damage
|level5_stat2_value                      = 17
|level5_stat3_id                         = base_number_of_entangle_roots_allowed
|level5_stat3_value                      = 5
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 19
|level6_stat_text                        = Deals 14 to 21 Physical Damage
Limit 5 Fissures
|level6_stat1_id                         = spell_minimum_base_physical_damage
|level6_stat1_value                      = 14
|level6_stat2_id                         = spell_maximum_base_physical_damage
|level6_stat2_value                      = 21
|level6_stat3_id                         = base_number_of_entangle_roots_allowed
|level6_stat3_value                      = 5
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 22
|level7_stat_text                        = Deals 17 to 25 Physical Damage
Limit 5 Fissures
|level7_stat1_id                         = spell_minimum_base_physical_damage
|level7_stat1_value                      = 17
|level7_stat2_id                         = spell_maximum_base_physical_damage
|level7_stat2_value                      = 25
|level7_stat3_id                         = base_number_of_entangle_roots_allowed
|level7_stat3_value                      = 5
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 25
|level8_stat_text                        = Deals 20 to 30 Physical Damage
Limit 5 Fissures
|level8_stat1_id                         = spell_minimum_base_physical_damage
|level8_stat1_value                      = 20
|level8_stat2_id                         = spell_maximum_base_physical_damage
|level8_stat2_value                      = 30
|level8_stat3_id                         = base_number_of_entangle_roots_allowed
|level8_stat3_value                      = 5
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 29
|level9_stat_text                        = Deals 24 to 36 Physical Damage
Limit 6 Fissures
|level9_stat1_id                         = spell_minimum_base_physical_damage
|level9_stat1_value                      = 24
|level9_stat2_id                         = spell_maximum_base_physical_damage
|level9_stat2_value                      = 36
|level9_stat3_id                         = base_number_of_entangle_roots_allowed
|level9_stat3_value                      = 6
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 32
|level10_stat_text                       = Deals 28 to 42 Physical Damage
Limit 6 Fissures
|level10_stat1_id                        = spell_minimum_base_physical_damage
|level10_stat1_value                     = 28
|level10_stat2_id                        = spell_maximum_base_physical_damage
|level10_stat2_value                     = 42
|level10_stat3_id                        = base_number_of_entangle_roots_allowed
|level10_stat3_value                     = 6
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 36
|level11_stat_text                       = Deals 32 to 49 Physical Damage
Limit 6 Fissures
|level11_stat1_id                        = spell_minimum_base_physical_damage
|level11_stat1_value                     = 32
|level11_stat2_id                        = spell_maximum_base_physical_damage
|level11_stat2_value                     = 49
|level11_stat3_id                        = base_number_of_entangle_roots_allowed
|level11_stat3_value                     = 6
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 41
|level12_stat_text                       = Deals 38 to 57 Physical Damage
Limit 6 Fissures
|level12_stat1_id                        = spell_minimum_base_physical_damage
|level12_stat1_value                     = 38
|level12_stat2_id                        = spell_maximum_base_physical_damage
|level12_stat2_value                     = 57
|level12_stat3_id                        = base_number_of_entangle_roots_allowed
|level12_stat3_value                     = 6
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 46
|level13_stat_text                       = Deals 44 to 65 Physical Damage
Limit 7 Fissures
|level13_stat1_id                        = spell_minimum_base_physical_damage
|level13_stat1_value                     = 44
|level13_stat2_id                        = spell_maximum_base_physical_damage
|level13_stat2_value                     = 65
|level13_stat3_id                        = base_number_of_entangle_roots_allowed
|level13_stat3_value                     = 7
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 51
|level14_stat_text                       = Deals 50 to 75 Physical Damage
Limit 7 Fissures
|level14_stat1_id                        = spell_minimum_base_physical_damage
|level14_stat1_value                     = 50
|level14_stat2_id                        = spell_maximum_base_physical_damage
|level14_stat2_value                     = 75
|level14_stat3_id                        = base_number_of_entangle_roots_allowed
|level14_stat3_value                     = 7
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 57
|level15_stat_text                       = Deals 58 to 86 Physical Damage
Limit 7 Fissures
|level15_stat1_id                        = spell_minimum_base_physical_damage
|level15_stat1_value                     = 58
|level15_stat2_id                        = spell_maximum_base_physical_damage
|level15_stat2_value                     = 86
|level15_stat3_id                        = base_number_of_entangle_roots_allowed
|level15_stat3_value                     = 7
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 63
|level16_stat_text                       = Deals 66 to 99 Physical Damage
Limit 7 Fissures
|level16_stat1_id                        = spell_minimum_base_physical_damage
|level16_stat1_value                     = 66
|level16_stat2_id                        = spell_maximum_base_physical_damage
|level16_stat2_value                     = 99
|level16_stat3_id                        = base_number_of_entangle_roots_allowed
|level16_stat3_value                     = 7
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 70
|level17_stat_text                       = Deals 75 to 113 Physical Damage
Limit 8 Fissures
|level17_stat1_id                        = spell_minimum_base_physical_damage
|level17_stat1_value                     = 75
|level17_stat2_id                        = spell_maximum_base_physical_damage
|level17_stat2_value                     = 113
|level17_stat3_id                        = base_number_of_entangle_roots_allowed
|level17_stat3_value                     = 8
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 78
|level18_stat_text                       = Deals 86 to 129 Physical Damage
Limit 8 Fissures
|level18_stat1_id                        = spell_minimum_base_physical_damage
|level18_stat1_value                     = 86
|level18_stat2_id                        = spell_maximum_base_physical_damage
|level18_stat2_value                     = 129
|level18_stat3_id                        = base_number_of_entangle_roots_allowed
|level18_stat3_value                     = 8
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 86
|level19_stat_text                       = Deals 98 to 147 Physical Damage
Limit 8 Fissures
|level19_stat1_id                        = spell_minimum_base_physical_damage
|level19_stat1_value                     = 98
|level19_stat2_id                        = spell_maximum_base_physical_damage
|level19_stat2_value                     = 147
|level19_stat3_id                        = base_number_of_entangle_roots_allowed
|level19_stat3_value                     = 8
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 95
|level20_stat_text                       = Deals 111 to 167 Physical Damage
Limit 8 Fissures
|level20_stat1_id                        = spell_minimum_base_physical_damage
|level20_stat1_value                     = 111
|level20_stat2_id                        = spell_maximum_base_physical_damage
|level20_stat2_value                     = 167
|level20_stat3_id                        = base_number_of_entangle_roots_allowed
|level20_stat3_value                     = 8
|release_version                         = 0.4.0
}}

Entangle is a spell skill.

## Skill functions and interactions
The slow only affects the monsters movement speed despite stating its a general slow effect.

## Gem level progression
{{Skill progression
|c1_abbr              = Physical
Damage
  |c1_header          = Deals x to y Physical Damage
  |c1_pattern_extract = Deals (%d+) to (%d+) Physical Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
|c2_abbr              = Fissure
Limit
  |c2_header          = Limit x Fissures
  |c2_pattern_extract = Limit (%d+) Fissures
  |c2_pattern_value   = %d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Prolonged Duration I
|t1_2 = Slow Potency
|t1_3 = Upheaval I
|t2_1 = Accelerated Growth I
|t2_2 = Mana Flare
|t2_3 = Pin II
|t3_1 = Knockback
|t3_2 = Poison Spores
|t3_3 = Prolonged Duration II
|t4_1 = Blazing Critical
|t4_2 = Concussive Spells
|t4_3 = Rapid Casting II
|t5_1 = Accelerated Growth II
|t5_2 = Branching Fissures II
|t5_3 = Physical Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
