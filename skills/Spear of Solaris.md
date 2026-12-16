# Spear of Solaris
source: https://www.poe2wiki.net/wiki/Spear_of_Solaris
last_edit: 2026-12-09T13:44:57Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Conditional skill gems, Dexterity skill gems, Fire skill gems, Item tables without results, Projectile skill gems, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Spear of Solaris
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemSpearOfSolaris
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Attack, AoE, Projectile, Sustained, Fire, Conditional
|gem_tier                                = 13
|skill_id                                = SpearOfSolarisPlayer
|gem_description                         = Build Glory by inflicting Freeze, Shock or Ignite on enemies. When you have maximum Glory you may call forth the Azmeri goddess Solaris, jumping backwards and throwing your Spear in the air. On landing the spear deals heavy damage in an area, then calls a divine skybeam that pulses periodically and creates expanding Ignited Ground. Modifiers to number of Projectiles fired do not apply to this skill.
|active_skill_name                       = Spear of Solaris
|item_class_id_restriction               = Spear
|equipment_requirement                   = Spear
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1.25-25)% chance to retain 40% of Glory on use
|quality_type1_stat1_id                  = chance_to_retain_40%_of_glory_on_use_%
|quality_type1_stat1_value               = 1250
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_generates_mp_%_glory_per_freeze
|static_stat1_value                      = 100
|static_stat2_id                         = active_skill_hundred_times_generates_glory_per_ignite
|static_stat2_value                      = 100
|static_stat3_id                         = active_skill_hundred_times_generates_glory_per_shock
|static_stat3_value                      = 100
|static_stat4_id                         = attack_maximum_action_distance_+
|static_stat4_value                      = 60
|static_stat5_id                         = base_is_projectile
|static_stat5_value                      = 1
|static_stat6_id                         = base_skill_enabled_while_mounted
|static_stat6_value                      = 1
|static_stat7_id                         = has_modular_projectiles_enabled
|static_stat7_value                      = 1
|static_stat8_id                         = is_area_damage
|static_stat8_value                      = 1
|static_stat9_id                         = active_skill_base_physical_damage_%_to_convert_to_fire
|static_stat9_value                      = 75
|static_stat10_id                        = active_skill_requires_X_glory
|static_stat10_value                     = 20
|static_stat11_id                        = total_attack_time_+_ms
|static_stat11_value                     = 1400
|static_stat12_id                        = global_always_hit
|static_stat12_value                     = 1
|static_stat13_id                        = active_skill_base_area_of_effect_radius
|static_stat13_value                     = 20
|stat_text                               = {{c|gem|Impact}}
Converts 75% of Physical damage to Fire damage
Requires 20 Glory to use
+1.4 seconds to Total Attack Time
Can't be Evaded
Impact radius is 2 metres

{{c|gem|Pulse}}
{{c|gemproperty|Attack Damage:}} {{c|value|(27–110)% of base}}
Ground spear pulses every 0.2 seconds, up to 20 times
Converts 75% of Physical Damage to Fire Damage
Pulse radius is 2 metres

{{c|gem|Ignited Ground}}
{{c|gemproperty|Attack Damage:}} {{c|value|(350–1429)% of base}}
Converts 100% of Physical Damage to Fire Damage
Ignited Ground radius is 2 metres
Gains Radius over the Ground Spear's lifetime, up to 100% more at the end of the Spear's lifetime
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 13
|level1_damage_multiplier                = 150
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 15
|level2_damage_multiplier                = 165
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 17
|level3_damage_multiplier                = 183
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 20
|level4_damage_multiplier                = 200
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 23
|level5_damage_multiplier                = 218
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 25
|level6_damage_multiplier                = 236
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 28
|level7_damage_multiplier                = 255
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 31
|level8_damage_multiplier                = 273
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 35
|level9_damage_multiplier                = 290
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 39
|level10_damage_multiplier               = 308
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 42
|level11_damage_multiplier               = 328
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 47
|level12_damage_multiplier               = 350
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 51
|level13_damage_multiplier               = 374
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 56
|level14_damage_multiplier               = 399
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 61
|level15_damage_multiplier               = 427
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 66
|level16_damage_multiplier               = 458
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 72
|level17_damage_multiplier               = 492
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 78
|level18_damage_multiplier               = 528
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 84
|level19_damage_multiplier               = 568
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 91
|level20_damage_multiplier               = 612
|release_version                         = 0.2.0
}}

Spear of Solaris is a spear skill.

__TOC__

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Elemental Armament I
|t1_2 = Fire Attunement
|t1_3 = Magnified Area I
|t2_1 = Elemental Armament II
|t2_2 = Encroaching Ground
|t2_3 = Fire Penetration I
|t3_1 = Elemental Focus
|t3_2 = Ignite II
|t3_3 = Searing Flame I
|t4_1 = Execute II
|t4_2 = Fire Exposure
|t4_3 = Searing Flame II
|t5_1 = Fire Penetration II
|t5_2 = Ignite III
|t5_3 = Rageforged II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has 1.4 seconds Added Attack Time (previously 1.4 seconds Total Attack Time), and the Pulse now deals 75-122% Attack Damage at Gem levels 13-20 (previously 67-110%).
}}
{{Version history table row|0.4.0|
* Spear of Solaris: Removed Generates 100% of Monster Power as Glory for this Skill on Heavy Stunning an enemy. Now generates 1 Glory when you inflict Freeze, Shock or Ignite on an enemy.
}}
{{Version history table row|0.3.0|
* Spear of Solaris: Initial Hit now deals approximately 29% less Damage, while the Pulses now deal 50% more Damage. The Ignited Ground now gains up to 100% Radius of the Ground Spear's Lifetime (previously 30%), and now deals 67% more Damage. Quality now provides 0-25% chance to retain 40% of Glory on use, instead of 0-40% more Magnitude of Ignite inflicted.
}}
{{Version history table row|0.2.0e|
* Glory (used by Hammer of the Gods and Spear of Solaris) is now no longer consumed if you are interrupted while using the skill.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
