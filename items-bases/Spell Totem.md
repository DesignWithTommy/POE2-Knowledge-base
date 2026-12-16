# Spell Totem
source: https://www.poe2wiki.net/wiki/Spell_Totem
last_edit: 2026-12-09T13:41:08Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Conditional meta gems, Duration meta gems, Item tables without results, Spell meta gems, Totem meta gems

{{Item
|rarity_id                               = normal
|name                                    = Spell Totem
|class_id                                = Meta Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemSpellTotem
|help_text                               = Place one or more Skill Gems into this Meta Gem's sockets in the Skills Panel. The socketed Skills will be incorporated into the Meta Gem's effect.
|strength_percent                        = 50
|intelligence_percent                    = 50
|gem_tags                                = Spell, Totem, Duration, Conditional, Meta
|gem_tier                                = 7
|skill_id                                = SummonMetaTotemSpellTotemPlayer
|additional_skill_ids                    = SupportMetaTotemSpellTotemPlayer
|gem_description                         = Consume any combination of 3 Power and/or Endurance Charges to raise a Totem that uses socketed Spells. Cannot use Skills with Cooldowns.
|active_skill_name                       = Spell Totem
|cast_time                               = 0.5
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.2-4) seconds to Totem duration
|quality_type1_stat1_id                  = base_totem_duration
|quality_type1_stat1_value               = 200000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_requires_X_power_or_endurance_charges
|static_stat1_value                      = 3
|static_stat2_id                         = base_skill_summons_totems
|static_stat2_value                      = 1
|static_stat3_id                         = base_totem_range
|static_stat3_value                      = 80
|static_stat4_id                         = is_spell_totem
|static_stat4_value                      = 1
|static_stat5_id                         = is_totem
|static_stat5_value                      = 1
|static_stat6_id                         = skill_is_deploy_skill
|static_stat6_value                      = 1
|static_stat7_id                         = base_totem_duration
|static_stat7_value                      = 8000
|static_stat8_id                         = quality_display_base_totem_duration_is_gem
|static_stat8_value                      = 1
|static_stat9_id                         = spell_totem_damage_+%_final_per_power_charge_consumed
|static_stat9_value                      = 10
|static_stat10_id                        = spell_totem_maximum_life_+%_final_per_endurance_charge_consumed
|static_stat10_value                     = 20
|static_stat11_id                        = spell_totem_totem_duration_+%_final_per_endurance_charge_consumed
|static_stat11_value                     = 20
|stat_text                               = Totem duration is 8 seconds
Limit (1-2) Totems
Totem gains +(0-75)% to all Elemental Resistances
Socketed Skills deal 10% more
damage per Power Charge Consumed
20% more Totem life per Endurance Charge Consumed
20% more Totem duration per Endurance Charge Consumed
Totem gains +(0-35)% to Chaos Resistance
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 18
|level1_stat_text                        = Limit 1 Totem
|level1_stat1_id                         = base_number_of_totems_allowed
|level1_stat1_value                      = 1
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 20
|level2_stat_text                        = Limit 1 Totem
|level2_stat1_id                         = base_number_of_totems_allowed
|level2_stat1_value                      = 1
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 23
|level3_stat_text                        = Limit 1 Totem
|level3_stat1_id                         = base_number_of_totems_allowed
|level3_stat1_value                      = 1
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 27
|level4_stat_text                        = Limit 1 Totem
|level4_stat1_id                         = base_number_of_totems_allowed
|level4_stat1_value                      = 1
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 30
|level5_stat_text                        = Limit 1 Totem
|level5_stat1_id                         = base_number_of_totems_allowed
|level5_stat1_value                      = 1
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 34
|level6_stat_text                        = Limit 1 Totem
|level6_stat1_id                         = base_number_of_totems_allowed
|level6_stat1_value                      = 1
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 38
|level7_stat_text                        = Limit 1 Totem
|level7_stat1_id                         = base_number_of_totems_allowed
|level7_stat1_value                      = 1
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 42
|level8_stat_text                        = Limit 1 Totem
|level8_stat1_id                         = base_number_of_totems_allowed
|level8_stat1_value                      = 1
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 47
|level9_stat_text                        = Limit 1 Totem
|level9_stat1_id                         = base_number_of_totems_allowed
|level9_stat1_value                      = 1
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 51
|level10_stat_text                       = Limit 1 Totem
|level10_stat1_id                        = base_number_of_totems_allowed
|level10_stat1_value                     = 1
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 57
|level11_stat_text                       = Limit 1 Totem
|level11_stat1_id                        = base_number_of_totems_allowed
|level11_stat1_value                     = 1
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 62
|level12_stat_text                       = Limit 1 Totem
|level12_stat1_id                        = base_number_of_totems_allowed
|level12_stat1_value                     = 1
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 68
|level13_stat_text                       = Limit 1 Totem
Totem gains +5% to all Elemental Resistances
|level13_stat1_id                        = base_number_of_totems_allowed
|level13_stat1_value                     = 1
|level13_stat2_id                        = totem_elemental_resistance_%
|level13_stat2_value                     = 5
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 74
|level14_stat_text                       = Limit 2 Totems
Totem gains +15% to all Elemental Resistances
Totem gains +5% to Chaos Resistance
|level14_stat1_id                        = base_number_of_totems_allowed
|level14_stat1_value                     = 2
|level14_stat2_id                        = totem_elemental_resistance_%
|level14_stat2_value                     = 15
|level14_stat3_id                        = totem_chaos_resistance_%
|level14_stat3_value                     = 5
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 81
|level15_stat_text                       = Limit 2 Totems
Totem gains +25% to all Elemental Resistances
Totem gains +10% to Chaos Resistance
|level15_stat1_id                        = base_number_of_totems_allowed
|level15_stat1_value                     = 2
|level15_stat2_id                        = totem_elemental_resistance_%
|level15_stat2_value                     = 25
|level15_stat3_id                        = totem_chaos_resistance_%
|level15_stat3_value                     = 10
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 88
|level16_stat_text                       = Limit 2 Totems
Totem gains +35% to all Elemental Resistances
Totem gains +15% to Chaos Resistance
|level16_stat1_id                        = base_number_of_totems_allowed
|level16_stat1_value                     = 2
|level16_stat2_id                        = totem_elemental_resistance_%
|level16_stat2_value                     = 35
|level16_stat3_id                        = totem_chaos_resistance_%
|level16_stat3_value                     = 15
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 95
|level17_stat_text                       = Limit 2 Totems
Totem gains +45% to all Elemental Resistances
Totem gains +20% to Chaos Resistance
|level17_stat1_id                        = base_number_of_totems_allowed
|level17_stat1_value                     = 2
|level17_stat2_id                        = totem_elemental_resistance_%
|level17_stat2_value                     = 45
|level17_stat3_id                        = totem_chaos_resistance_%
|level17_stat3_value                     = 20
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 103
|level18_stat_text                       = Limit 2 Totems
Totem gains +55% to all Elemental Resistances
Totem gains +25% to Chaos Resistance
|level18_stat1_id                        = base_number_of_totems_allowed
|level18_stat1_value                     = 2
|level18_stat2_id                        = totem_elemental_resistance_%
|level18_stat2_value                     = 55
|level18_stat3_id                        = totem_chaos_resistance_%
|level18_stat3_value                     = 25
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 112
|level19_stat_text                       = Limit 2 Totems
Totem gains +65% to all Elemental Resistances
Totem gains +30% to Chaos Resistance
|level19_stat1_id                        = base_number_of_totems_allowed
|level19_stat1_value                     = 2
|level19_stat2_id                        = totem_elemental_resistance_%
|level19_stat2_value                     = 65
|level19_stat3_id                        = totem_chaos_resistance_%
|level19_stat3_value                     = 30
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 121
|level20_stat_text                       = Limit 2 Totems
Totem gains +75% to all Elemental Resistances
Totem gains +35% to Chaos Resistance
|level20_stat1_id                        = base_number_of_totems_allowed
|level20_stat1_value                     = 2
|level20_stat2_id                        = totem_elemental_resistance_%
|level20_stat2_value                     = 75
|level20_stat3_id                        = totem_chaos_resistance_%
|level20_stat3_value                     = 35
|release_version                         = 0.4.0
}}

Spell Totem is a meta totem skill that casts linked spell skills.

## Skill functions and interactions
Spell Totem gets a limit of 3 totems at gem level 23.

## Gem level progression
{{Skill progression
|c1_abbr              = Totem
Limit
  |c1_header          = Limit x Totems
  |c1_pattern_extract = Limit (%d+) Totems?
  |c1_pattern_value   = %d
|c2_abbr              = Elemental
Resistances
  |c2_header          = Totem gains +x% to all Elemental Resistances
  |c2_pattern_extract = Totem gains %+(%d+)%% to all Elemental Resistances
  |c2_pattern_value   = +%d%%
|c3_abbr              = Chaos
Resistances
  |c3_header          = Totem gains +x% to Chaos Resistance
  |c3_pattern_extract = Totem gains %+(%d+)%% to Chaos Resistance
  |c3_pattern_value   = +%d%%
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Overabundance I
|t1_2 = Perpetual Charge
|t1_3 = Prolonged Duration I
|t2_1 = Font of Blood
|t2_2 = Hardy Totems I
|t2_3 = Urgent Totems I
|t3_1 = Prolonged Duration II
|t3_2 = Reinforced Totems I
|t3_3 = Splinter Totem I
|t4_1 = Hardy Totems II
|t4_2 = Overabundance II
|t4_3 = Urgent Totems III
|t5_1 = Reinforced Totems II
|t5_2 = Splinter Totem II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now causes socketed skills to deal 20% more damage per Power Charge consumed (previously 10%).
}}
{{Version history table row|0.5.0|
* Can now be used while moving, and has received an updated animation.
* Fixed a bug where Fire Skills used by Spell Totems could generate Raging Spirits.
}}
{{Version history table row|0.4.0c|
* Improved the behaviour of multiple Skills when used by Spell Totem.
* Ember Fusillade can now be socketed into Spell Totem.
* Frost Darts can now be socketed into Spell Totem.
* Bone Cage can now be socketed into Spell Totem.
}}
{{Version history table row|0.4.0b|
* You can no longer gain fuel for Incinerate while your Spell Totem is using Incinerate.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
