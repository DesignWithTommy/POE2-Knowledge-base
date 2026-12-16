# Ancestral Warrior Totem
source: https://www.poe2wiki.net/wiki/Ancestral_Warrior_Totem
last_edit: 2026-12-09T13:29:07Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE meta gems, Attack meta gems, Base items, Conditional meta gems, Duration meta gems, Item tables without results, Melee meta gems, Strength meta gems, Totem meta gems

{{Item
|rarity_id                               = normal
|name                                    = Ancestral Warrior Totem
|class_id                                = Meta Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemAncestralWarriorTotem
|help_text                               = Place one or more Skill Gems into this Meta Gem's sockets in the Skills Panel. The socketed Skills will be incorporated into the Meta Gem's effect.
|strength_percent                        = 100
|gem_tags                                = Attack, Totem, AoE, Melee, Duration, Conditional, Meta
|gem_tier                                = 13
|skill_id                                = AncestralWarriorTotemPlayer
|additional_skill_ids                    = SupportAncestralWarriorTotemPlayer
|gem_description                         = Consume 3 Endurance Charges to Raise a Totem that uses socketed Mace Skills. Cannot use Channelling Skills or Skills with Cooldowns.
|active_skill_name                       = Ancestral Warrior Totem
|item_class_id_restriction               = One Hand Mace, Two Hand Mace
|equipment_requirement                   = One Hand Mace, Two Hand Mace
|cast_time                               = 0.5
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.1-2) seconds to Totem duration
|quality_type1_stat1_id                  = base_totem_duration
|quality_type1_stat1_value               = 100000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_requires_X_endurance_charges
|static_stat1_value                      = 3
|static_stat2_id                         = ancestral_spirit_base_lockout_time_ms
|static_stat2_value                      = 600
|static_stat3_id                         = base_skill_summons_totems
|static_stat3_value                      = 1
|static_stat4_id                         = base_totem_range
|static_stat4_value                      = 60
|static_stat5_id                         = display_statset_no_hit_damage
|static_stat5_value                      = 1
|static_stat6_id                         = is_totem
|static_stat6_value                      = 1
|static_stat7_id                         = skill_is_deploy_skill
|static_stat7_value                      = 1
|static_stat8_id                         = totem_has_ancestral_warrior_spirit
|static_stat8_value                      = 1
|static_stat9_id                         = base_totem_duration
|static_stat9_value                      = 8000
|static_stat10_id                        = quality_display_base_totem_duration_is_gem
|static_stat10_value                     = 1
|static_stat11_id                        = non_modifiable_totem_limit
|static_stat11_value                     = 10
|stat_text                               = Totem duration is 8 seconds
Totem gains +(0-75)% to all Elemental Resistances
Cannot have more than 10 Ancestral Warrior Totems active
Totem gains +(0-35)% to Chaos Resistance
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_cost_amounts                     = 13
|level1_cost_multiplier                  = 200
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 9
|level2_cost_amounts                     = 15
|level2_cost_multiplier                  = 100
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 14
|level3_cost_amounts                     = 17
|level3_cost_multiplier                  = 100
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 21
|level4_cost_amounts                     = 20
|level4_cost_multiplier                  = 100
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 28
|level5_cost_amounts                     = 23
|level5_cost_multiplier                  = 100
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 35
|level6_cost_amounts                     = 25
|level6_cost_multiplier                  = 100
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 41
|level7_cost_amounts                     = 28
|level7_cost_multiplier                  = 100
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 48
|level8_cost_amounts                     = 31
|level8_cost_multiplier                  = 100
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 57
|level9_cost_amounts                     = 35
|level9_cost_multiplier                  = 100
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 65
|level10_cost_amounts                    = 39
|level10_cost_multiplier                 = 100
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 74
|level11_cost_amounts                    = 42
|level11_cost_multiplier                 = 100
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 82
|level12_cost_amounts                    = 47
|level12_cost_multiplier                 = 100
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 92
|level13_cost_amounts                    = 51
|level13_cost_multiplier                 = 100
|level13_stat_text                       = Totem gains +5% to all Elemental Resistances
|level13_stat1_id                        = totem_elemental_resistance_%
|level13_stat1_value                     = 5
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 103
|level14_cost_amounts                    = 56
|level14_cost_multiplier                 = 100
|level14_stat_text                       = Totem gains +15% to all Elemental Resistances
Totem gains +5% to Chaos Resistance
|level14_stat1_id                        = totem_elemental_resistance_%
|level14_stat1_value                     = 15
|level14_stat2_id                        = totem_chaos_resistance_%
|level14_stat2_value                     = 5
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 113
|level15_cost_amounts                    = 61
|level15_cost_multiplier                 = 100
|level15_stat_text                       = Totem gains +25% to all Elemental Resistances
Totem gains +10% to Chaos Resistance
|level15_stat1_id                        = totem_elemental_resistance_%
|level15_stat1_value                     = 25
|level15_stat2_id                        = totem_chaos_resistance_%
|level15_stat2_value                     = 10
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 116
|level16_cost_amounts                    = 66
|level16_cost_multiplier                 = 100
|level16_stat_text                       = Totem gains +35% to all Elemental Resistances
Totem gains +15% to Chaos Resistance
|level16_stat1_id                        = totem_elemental_resistance_%
|level16_stat1_value                     = 35
|level16_stat2_id                        = totem_chaos_resistance_%
|level16_stat2_value                     = 15
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 126
|level17_cost_amounts                    = 72
|level17_cost_multiplier                 = 100
|level17_stat_text                       = Totem gains +45% to all Elemental Resistances
Totem gains +20% to Chaos Resistance
|level17_stat1_id                        = totem_elemental_resistance_%
|level17_stat1_value                     = 45
|level17_stat2_id                        = totem_chaos_resistance_%
|level17_stat2_value                     = 20
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 137
|level18_cost_amounts                    = 78
|level18_cost_multiplier                 = 100
|level18_stat_text                       = Totem gains +55% to all Elemental Resistances
Totem gains +25% to Chaos Resistance
|level18_stat1_id                        = totem_elemental_resistance_%
|level18_stat1_value                     = 55
|level18_stat2_id                        = totem_chaos_resistance_%
|level18_stat2_value                     = 25
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 147
|level19_cost_amounts                    = 84
|level19_cost_multiplier                 = 100
|level19_stat_text                       = Totem gains +65% to all Elemental Resistances
Totem gains +30% to Chaos Resistance
|level19_stat1_id                        = totem_elemental_resistance_%
|level19_stat1_value                     = 65
|level19_stat2_id                        = totem_chaos_resistance_%
|level19_stat2_value                     = 30
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 157
|level20_cost_amounts                    = 91
|level20_cost_multiplier                 = 100
|level20_stat_text                       = Totem gains +75% to all Elemental Resistances
Totem gains +35% to Chaos Resistance
|level20_stat1_id                        = totem_elemental_resistance_%
|level20_stat1_value                     = 75
|level20_stat2_id                        = totem_chaos_resistance_%
|level20_stat2_value                     = 35
|release_version                         = 0.1.0
}}

Ancestral Warrior Totem is a Meta skill that consumes 3 endurance charges to summon a totem that attacks enemies using the socketed Mace skills. This skill has 10 totem limit that can't be modified unlike other totem skills.

## Skill functions and interactions
Unlike most totem skills, Ancestral Warrior Totem does not have a totem limit. It does, however, have a hard maximum number of Ancestral Warrior Totems that can be summoned at a time.

Ancestral Warrior Totem has a hidden lockout time of 0.6 seconds (600 ms) where the totem will not act during the time period. This results in Ancestral Warrior Totems doing less attacks per second than the tooltip suggests.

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
|t1_1 = Efficiency I
|t1_2 = Perpetual Charge
|t1_3 = Prolonged Duration I
|t2_1 = Font of Blood
|t2_2 = Urgent Totems I
|t3_1 = Prolonged Duration II
|t3_2 = Reinforced Totems I
|t4_1 = Heavy Swing
|t5_1 = Reinforced Totems II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer has a Mana cost to place.
}}
{{Version history table row|0.5.0|
* No longer has a hidden 0.6 second delay between skill uses. Instead, this delay is now 50% of the skill's attack time and is described accordingly on the skill.
* Fixed an issue where Shockwave Totem was able to be socketed into Ancestral Warrior Totem.
}}
{{Version history table row|0.4.0|
* No longer has 25% less Totem Attack Speed.
}}
{{Version history table row|0.3.1|
* You are now unable to have more than 10 Ancestral Warrior Totems currently active at once.
* Fixed a bug with Ancestral Warrior Totem that allowed other Totems to bypass their Limit.
}}
{{Version history table row|0.3.0c|
* Ancestral Warrior Totem now uses the weapon in the Weapon Set it has been assigned to, and no longer disappears if swapping to an invalid weapon or Weapon Set.
}}
{{Version history table row|0.3.0|
* Shockwave Totem, Ancestral Warrior Totem, Artillery Ballista and Siege Ballista now use your equipped weapon(s). They no longer have their own flat damage, base critical hit chance, or base attack time.
* Ancestral Warrior Totem: Now have no Limit. Socketed Mace Skills now have 50% less Attack Speed. Now requires consuming 3 Endurance Charges to Raise.
* Removed "Physical" gem tag. {{undocumented}}
* Added "Conditional" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0f|
* All Totem Skills now start gaining Elemental Resistances and Chaos Resistance, scaling up with Skill level, from around Gem level 13. At gem level 20 they have +75% to all Elemental Resistances and +35% to Chaos Resistances.
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Ancestral Warrior Totem now explicitly states that it wields a Two Handed Mace, to clarify that it benefits from your Mace-related stats. Quality is now +0-2 seconds to Totem Duration (previously +0-0.4).
}}
{{Version history table row|0.1.1c|
* Fixed a bug which caused Direct Minions to cause summoned Ancestral Totems to stop using their skills until resummoned.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
