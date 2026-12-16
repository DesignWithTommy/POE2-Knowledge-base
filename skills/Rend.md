# Rend
source: https://www.poe2wiki.net/wiki/Rend
last_edit: 2026-07-04T21:03:19Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Duration skill gems, Item tables without results, Melee skill gems, Shapeshift skill gems, Strike skill gems, Wyvern skill gems

{{Item
|rarity_id                               = normal
|name                                    = Rend
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemRend
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, Shapeshift, Wyvern, AoE, Melee, Strike, Duration
|gem_tier                                = 0
|skill_id                                = WyvernRendPlayer
|gem_description                         = Shapeshift into a Wyvern and perform a wide slash with your wingtip claws. Consumes a Power Charge if possible to grant you a Buff that gives you extra Lightning damage. While you have the Buff, Rend covers a much larger area but is slower.
|active_skill_name                       = Rend
|item_class_id_restriction               = Talisman
|equipment_requirement                   = Talisman
|cast_time                               = 1.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Buff grants (0.5-10)% of damage Gained as Lightning
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = wyvern_devour_base_all_damage_%_to_gain_as_lightning
|quality_type1_stat1_value               = 500
|static_attack_speed_multiplier          = 90
|static_duration                         = 10
|static_stat1_id                         = base_melee_dash_range
|static_stat1_value                      = 20
|static_stat2_id                         = disable_quadruped_head_control
|static_stat2_value                      = 1
|static_stat3_id                         = is_area_damage
|static_stat3_value                      = 1
|static_stat4_id                         = melee_conditional_step_distance
|static_stat4_value                      = 10
|static_stat5_id                         = base_skill_effect_duration
|static_stat5_value                      = 10000
|static_stat6_id                         = wyvern_devour_base_all_damage_%_to_gain_as_lightning
|static_stat6_value                      = 50
|stat_text                               = Buff duration is 10 seconds
Buff grants 50% of damage Gained as Lightning
|level1                                  = True
|level1_level_requirement                = 0
|level1_damage_multiplier                = 110
|level2                                  = True
|level2_level_requirement                = 3
|level2_damage_multiplier                = 121
|level3                                  = True
|level3_level_requirement                = 6
|level3_damage_multiplier                = 133
|level4                                  = True
|level4_level_requirement                = 10
|level4_damage_multiplier                = 145
|level5                                  = True
|level5_level_requirement                = 14
|level5_damage_multiplier                = 157
|level6                                  = True
|level6_level_requirement                = 18
|level6_damage_multiplier                = 168
|level7                                  = True
|level7_level_requirement                = 22
|level7_damage_multiplier                = 180
|level8                                  = True
|level8_level_requirement                = 26
|level8_damage_multiplier                = 191
|level9                                  = True
|level9_level_requirement                = 31
|level9_damage_multiplier                = 201
|level10                                 = True
|level10_level_requirement               = 36
|level10_damage_multiplier               = 211
|level11                                 = True
|level11_level_requirement               = 41
|level11_damage_multiplier               = 221
|level12                                 = True
|level12_level_requirement               = 46
|level12_damage_multiplier               = 232
|level13                                 = True
|level13_level_requirement               = 52
|level13_damage_multiplier               = 244
|level14                                 = True
|level14_level_requirement               = 58
|level14_damage_multiplier               = 256
|level15                                 = True
|level15_level_requirement               = 64
|level15_damage_multiplier               = 269
|level16                                 = True
|level16_level_requirement               = 66
|level16_damage_multiplier               = 282
|level17                                 = True
|level17_level_requirement               = 72
|level17_damage_multiplier               = 296
|level18                                 = True
|level18_level_requirement               = 78
|level18_damage_multiplier               = 311
|level19                                 = True
|level19_level_requirement               = 84
|level19_damage_multiplier               = 327
|level20                                 = True
|level20_level_requirement               = 90
|level20_damage_multiplier               = 343
|inventory_icon                          = Item
|drop_enabled                            = false
|drop_text                               = Granted as an inherent weapon skill from a Talismans.
|release_version                         = 0.4.0
}}

Maul is a basic attack skill for wyvern.

## Skill functions and interactions
Although this skill hits in a large area, it is considered a strike skill, and can therefore deal splash damage via {{psl|Tribal Fury}}.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Concentrated Area
|t1_2 = Innervate
|t1_3 = Rage I
|t2_1 = Heightened Charges
|t2_2 = Living Lightning I
|t2_3 = Stun I
|t3_1 = Close Combat I
|t3_2 = Magnified Area II
|t3_3 = Prolonged Duration II
|t4_1 = Living Lightning II
|t4_2 = Rage II
|t4_3 = Rapid Attacks II
|t5_1 = Close Combat II
|t5_2 = Life Leech III
|t5_3 = Rage III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Fixed a bug where Lightning-Charged Rend was scaling twice with levels, the Base Damage has been increased to compensate. Lightning-Charged Rend now deals 130-405% Attack Damage at levels 1-20 (previously 120-586%).
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
