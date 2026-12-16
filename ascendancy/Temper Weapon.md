# Temper Weapon
source: https://www.poe2wiki.net/wiki/Temper_Weapon
last_edit: 2026-01-16T11:55:35Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Ascendancy active skills, Attack skill gems, Base items, Buff skill gems, Channelling skill gems, Fire skill gems, Melee skill gems, Trigger skill gems

{{Item
|rarity_id                               = normal
|name                                    = Temper Weapon
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancyTemperWeapon
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, Buff, AoE, Melee, Trigger, Fire, Channelling
|gem_tier                                = 0
|skill_id                                = TemperWeaponPlayer
|additional_skill_ids                    = TemperWeaponCombustionPlayer
|gem_description                         = Channel to temper your main hand Melee Martial Weapon. Each hit of the hammer against the anvil Empowers subsequent Attacks to Combust when Hitting enemies.
|active_skill_name                       = Temper Weapon
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Warstaff, Claw, Dagger, Spear, Flail
|equipment_requirement                   = Any non-Talisman Melee Martial Weapon
|cast_time                               = 1.125
|static_cost_types                       = ManaPerMinute
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% increased Skill Speed
|quality_type1_stat1_id                  = skill_speed_+%
|quality_type1_stat1_value               = 1000
|static_stored_uses                      = 1
|static_cooldown                         = 5
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = channel_skill_end_animation_duration_override_ms
|static_stat2_value                      = 83
|static_stat3_id                         = imbue_weapon_max_exerts
|static_stat3_value                      = 12
|static_stat4_id                         = no_cost
|static_stat4_value                      = 1
|static_stat5_id                         = temper_weapon_empowers_per_strike
|static_stat5_value                      = 3
|stat_text                               = {{c|gem|Temper Weapon}}
Maximum of 12 Empowered Attacks
Supported Skills Cost nothing
While Channelling each strike of the anvil Empowers your next 3 Melee Attacks
Empowered Attacks Trigger Combust on Hit

{{c|gem|Combust}}
{{c|gemproperty|Attack Damage:}} {{c|value|100-363% of base}}
{{c|gemdesc|Explode, dealing Fire damage in an area.}}
Converts 100% of Physical Damage to Fire Damage
Explosion radius is 3 metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_cost_amounts                     = 174
|level2                                  = True
|level2_level_requirement                = 3
|level2_cost_amounts                     = 201
|level3                                  = True
|level3_level_requirement                = 6
|level3_cost_amounts                     = 231
|level4                                  = True
|level4_level_requirement                = 10
|level4_cost_amounts                     = 262
|level5                                  = True
|level5_level_requirement                = 14
|level5_cost_amounts                     = 296
|level6                                  = True
|level6_level_requirement                = 18
|level6_cost_amounts                     = 332
|level7                                  = True
|level7_level_requirement                = 22
|level7_cost_amounts                     = 371
|level8                                  = True
|level8_level_requirement                = 26
|level8_cost_amounts                     = 412
|level9                                  = True
|level9_level_requirement                = 31
|level9_cost_amounts                     = 456
|level10                                 = True
|level10_level_requirement               = 36
|level10_cost_amounts                    = 503
|level11                                 = True
|level11_level_requirement               = 41
|level11_cost_amounts                    = 553
|level12                                 = True
|level12_level_requirement               = 46
|level12_cost_amounts                    = 606
|level13                                 = True
|level13_level_requirement               = 52
|level13_cost_amounts                    = 663
|level14                                 = True
|level14_level_requirement               = 58
|level14_cost_amounts                    = 724
|level15                                 = True
|level15_level_requirement               = 64
|level15_cost_amounts                    = 789
|level16                                 = True
|level16_level_requirement               = 66
|level16_cost_amounts                    = 857
|level17                                 = True
|level17_level_requirement               = 72
|level17_cost_amounts                    = 930
|level18                                 = True
|level18_level_requirement               = 78
|level18_cost_amounts                    = 1008
|level19                                 = True
|level19_level_requirement               = 84
|level19_cost_amounts                    = 1091
|level20                                 = True
|level20_level_requirement               = 90
|level20_cost_amounts                    = 1179
|inventory_icon                          = Ascendancy
|drop_enabled                            = false
|drop_text                               = Granted by the Smith of Kitava ascendancy notable Against the Anvil.
|release_version                         = 0.2.0
}}

Temper Weapon is a skill granted by the Smith of Kitava ascendancy notable Against the Anvil. While channelling, each strike of the hammer against the anvil will empower your next few attacks. Empowered attacks create a combustion that deals fire damage in an area. This skill requires a melee martial weapon (besides talismans) to use.

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Elemental Armament I
|t1_2 = Fire Attunement
|t2_1 = Elemental Armament II
|t2_2 = Fiery Death
|t2_3 = Fire Penetration I
|t3_1 = Cooldown Recovery I
|t3_2 = Elemental Focus
|t3_3 = Immolate
|t4_1 = Cooldown Recovery II
|t4_2 = Culling Strike I
|t4_3 = Rage II
|t5_1 = Close Combat II
|t5_2 = Fire Mastery
|t5_3 = Fire Penetration II
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0d|
* Updated the weapon requirement for the Smith of Kitava's Temper Weapon skill to explicitly state that it cannot be used with Talismans.
}}
{{Version history table row|0.4.0|
* The Temper Weapon Skill granted by Against the Anvil on Smith of Kitava now costs no mana. The Combust triggered by it's Empowered Attacks now deal 25% more Damage at all Levels and has a base radius of 3 Metres (previously 2.5 metres).
}}
{{Version history table row|0.2.0e|
* The Temper Weapon Skill, granted by the Smith of Kitava's Against the Anvil Ascendancy Passive Skill, now causes each strike of the anvil Empowers your next 3 Melee Attacks while Channelling (previously 1). Now has a maximum of 12 Empowered Attacks (previously 4), and now Channels 25% faster. Combust now deals 80-290% of Attack Damage at Gem levels 1-20 (previously 175-714%).
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
