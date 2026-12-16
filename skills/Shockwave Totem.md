# Shockwave Totem
source: https://www.poe2wiki.net/wiki/Shockwave_Totem
last_edit: 2026-12-09T13:31:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Duration skill gems, Item tables without results, Melee skill gems, Nova skill gems, Pages with broken item links, Slam skill gems, Strength skill gems, Totem skill gems

{{Item
|rarity_id                               = normal
|name                                    = Shockwave Totem
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemShockwaveTotem
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 100
|gem_tags                                = Attack, Totem, AoE, Melee, Slam, Duration, Nova
|gem_tier                                = 3
|skill_id                                = ShockwaveTotemPlayer
|additional_skill_ids                    = ShockwaveTotemQuakePlayer
|gem_description                         = Raise a Totem that Slams the ground around it, repeatedly damaging nearby enemies. Jagged Ground erupts when hit by this Slam, damaging enemies standing on it. The Totem cannot create Jagged Ground. This Skill can be used while Shapeshifted.
|active_skill_name                       = Shockwave Totem
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Warstaff, Claw, Dagger, Spear, Bow, Flail, Crossbow, Talisman
|equipment_requirement                   = Any Martial Weapon
|cast_time                               = 0.6
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.2-4) seconds to Totem duration
|quality_type1_stat1_id                  = base_totem_duration
|quality_type1_stat1_value               = 200000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_totem_range
|static_stat1_value                      = 80
|static_stat2_id                         = cannot_create_jagged_ground
|static_stat2_value                      = 1
|static_stat3_id                         = cascade_aftershock_additional_offset_distance
|static_stat3_value                      = -5
|static_stat4_id                         = cascade_aftershock_angle_offset_override
|static_stat4_value                      = 35
|static_stat5_id                         = console_cast_on_self_custom_range
|static_stat5_value                      = 15
|static_stat6_id                         = is_melee_attack_totem
|static_stat6_value                      = 1
|static_stat7_id                         = is_totem
|static_stat7_value                      = 1
|static_stat8_id                         = skill_is_deploy_skill
|static_stat8_value                      = 1
|static_stat9_id                         = totem_targets_ignoring_action_distance
|static_stat9_value                      = 1
|static_stat10_id                        = base_totem_duration
|static_stat10_value                     = 12000
|static_stat11_id                        = quality_display_base_totem_duration_is_gem
|static_stat11_value                     = 1
|static_stat12_id                        = base_number_of_totems_allowed
|static_stat12_value                     = 1
|stat_text                               = {{c|gem|Totem}}
Totem duration is 12 seconds
Limit 1 Totem
Totem gains +(0-75)% to all Elemental Resistances
Totem gains +(0-35)% to Chaos Resistance

{{c|gem|Slam}}
{{c|gem|Slam}}
{{c|gemproperty|Attack Speed:}} {{c|value|50% of base}}
{{c|gemproperty|Attack Damage:}} {{c|value|(25-66)% of base}}
Shockwave radius is 3 metres
{{c|gem|Jagged Ground Eruption}}
{{c|gemproperty|Attack Damage:}} {{c|value|(90-237)% of base}}
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_cost_amounts                     = 15
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 9
|level2_cost_amounts                     = 17
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 14
|level3_cost_amounts                     = 20
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 21
|level4_cost_amounts                     = 23
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 28
|level5_cost_amounts                     = 25
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 35
|level6_cost_amounts                     = 29
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 41
|level7_cost_amounts                     = 32
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 48
|level8_cost_amounts                     = 36
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 57
|level9_cost_amounts                     = 39
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 65
|level10_cost_amounts                    = 44
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 74
|level11_cost_amounts                    = 48
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 82
|level12_cost_amounts                    = 53
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 92
|level13_cost_amounts                    = 58
|level13_stat_text                       = Totem gains +5% to all Elemental Resistances
|level13_stat1_id                        = totem_elemental_resistance_%
|level13_stat1_value                     = 5
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 103
|level14_cost_amounts                    = 63
|level14_stat_text                       = Totem gains +15% to all Elemental Resistances
Totem gains +5% to Chaos Resistance
|level14_stat1_id                        = totem_elemental_resistance_%
|level14_stat1_value                     = 15
|level14_stat2_id                        = totem_chaos_resistance_%
|level14_stat2_value                     = 5
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 113
|level15_cost_amounts                    = 69
|level15_stat_text                       = Totem gains +25% to all Elemental Resistances
Totem gains +10% to Chaos Resistance
|level15_stat1_id                        = totem_elemental_resistance_%
|level15_stat1_value                     = 25
|level15_stat2_id                        = totem_chaos_resistance_%
|level15_stat2_value                     = 10
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 116
|level16_cost_amounts                    = 75
|level16_stat_text                       = Totem gains +35% to all Elemental Resistances
Totem gains +15% to Chaos Resistance
|level16_stat1_id                        = totem_elemental_resistance_%
|level16_stat1_value                     = 35
|level16_stat2_id                        = totem_chaos_resistance_%
|level16_stat2_value                     = 15
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 126
|level17_cost_amounts                    = 81
|level17_stat_text                       = Totem gains +45% to all Elemental Resistances
Totem gains +20% to Chaos Resistance
|level17_stat1_id                        = totem_elemental_resistance_%
|level17_stat1_value                     = 45
|level17_stat2_id                        = totem_chaos_resistance_%
|level17_stat2_value                     = 20
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 137
|level18_cost_amounts                    = 88
|level18_stat_text                       = Totem gains +55% to all Elemental Resistances
Totem gains +25% to Chaos Resistance
|level18_stat1_id                        = totem_elemental_resistance_%
|level18_stat1_value                     = 55
|level18_stat2_id                        = totem_chaos_resistance_%
|level18_stat2_value                     = 25
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 147
|level19_cost_amounts                    = 95
|level19_stat_text                       = Totem gains +65% to all Elemental Resistances
Totem gains +30% to Chaos Resistance
|level19_stat1_id                        = totem_elemental_resistance_%
|level19_stat1_value                     = 65
|level19_stat2_id                        = totem_chaos_resistance_%
|level19_stat2_value                     = 30
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 157
|level20_cost_amounts                    = 103
|level20_stat_text                       = Totem gains +75% to all Elemental Resistances
Totem gains +35% to Chaos Resistance
|level20_stat1_id                        = totem_elemental_resistance_%
|level20_stat1_value                     = 75
|level20_stat2_id                        = totem_chaos_resistance_%
|level20_stat2_value                     = 35
|release_version                         = 0.1.0
}}

Shockwave Totem is a skill that summons a totem which attacks by slamming the ground in an area, which releases a shockwave (a type of Nova) that deals physical damage. Shockwaves release additional aftershocks on any jagged ground they hit.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Elemental
Resistances
  |c1_header          = Totem gains +x% to all Elemental Resistances
  |c1_pattern_extract = Totem gains %+(%d+)%% to all Elemental Resistances
  |c1_pattern_value   = +%d%%
|c2_abbr              = Chaos
Resistances
  |c2_header          = Totem gains +x% to Chaos Resistance
  |c2_pattern_extract = Totem gains %+(%d+)%% to Chaos Resistance
  |c2_pattern_value   = +%d%%
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Overabundance I
|t1_3 = Prolonged Duration I
|t2_1 = Font of Blood
|t2_2 = Stun I
|t2_3 = Urgent Totems I
|t3_1 = Astral Projection
|t3_2 = Reinforced Totems I
|t3_3 = Splinter Totem I
|t4_1 = Hardy Totems II
|t4_2 = Overabundance II
|t4_3 = Urgent Totems III
|t5_1 = Brutality III
|t5_2 = Reinforced Totems II
|t5_3 = Splinter Totem II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Mana cost has been reduced by 70%.
}}
{{Version history table row|0.5.0|
* Fixed an issue where Shockwave Totem was able to be socketed into Ancestral Warrior Totem.
}}
{{Version history table row|0.3.0|
* Shockwave Totem, Ancestral Warrior Totem, Artillery Ballista and Siege Ballista now use your equipped weapon(s). They no longer have their own flat damage, base critical hit chance, or base attack time.
* Slam now has an Attack Speed of 50% of base (previously 100%). Slam now deals 30-66% Attack Damage at Gem levels 3-20 (previously 96-211%), while the Jagged Ground Eruption now deals 108-237% Attack Damage (previously 24-53%). No longer has the Physical tag. Quality now has +0-4 seconds to Totem Duration (previously Totem base attack time is 0 to -0.2 seconds). Shockwave Totem cannot itself create Jagged Ground, and supports no longer apply to Shockwave Totem.
}}
{{Version history table row|0.2.0f|
* All Totem Skills now start gaining Elemental Resistances and Chaos Resistance, scaling up with Skill level, from around Gem level 13. At gem level 20 they have +75% to all Elemental Resistances and +35% to Chaos Resistances.
* Shockwave Totem's base attack time is now 1.5 seconds (previously 3 seconds). Shockwave Totem's slam now deals 96-211% of Attack Damage at Gem levels 3-20 (previously 169-369%), while the Jagged Ground Eruption damage is unchanged. Quality now provides 0 to -0.2 seconds to Totem base attack time (previously 0 to -0.55 seconds).
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
}}
{{Version history table row|0.1.1|
* Fixed a bug where Shockwave Totem did not work when used with the Support Gem "Astral Projection".
* (Hotfix 1) Fixed a bug where Shockwave Totem would sometimes fail to attack if surrounded by enemies or if there were no nearby enemies at all.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
