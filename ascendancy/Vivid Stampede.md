# Vivid Stampede
source: https://www.poe2wiki.net/wiki/Vivid_Stampede
last_edit: 2026-11-03T16:21:51Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Ascendancy active skills, Attack skill gems, Base items, Duration skill gems, Lightning skill gems, Pages with broken item links, Trigger skill gems

{{Item
|rarity_id                               = normal
|name                                    = Vivid Stampede
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancyVividStampede
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, AoE, Trigger, Lightning, Duration
|gem_tier                                = 0
|skill_id                                = VividStampedePlayer
|gem_description                         = Call upon Spirits of the Stag, sending them leaping forward. Each Stag releases a damaging shockwave each time it lands, and any Stags that travel the maximum possible distance also leave behind Shocked Ground.
|active_skill_name                       = Vivid Stampede
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Warstaff, Claw, Dagger, Spear, Bow, Flail, Crossbow, Unarmed, Talisman
|equipment_requirement                   = Any Martial Weapon, Unarmed
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.025-0.5) metre to Shockwave radius
|quality_type1_breakpoints               = 4.0
|quality_type1_stat1_id                  = active_skill_base_area_of_effect_radius
|quality_type1_stat1_value               = 250
|static_stored_uses                      = 1
|static_cooldown                         = 0.3
|static_attack_speed_multiplier          = 100
|static_duration                         = 4
|static_stat1_id                         = attack_is_not_melee_override
|static_stat1_value                      = 1
|static_stat2_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat2_value                      = 1
|static_stat3_id                         = is_area_damage
|static_stat3_value                      = 1
|static_stat4_id                         = skill_triggered_on_hit_while_have_vivid_stag_wisps
|static_stat4_value                      = 1
|static_stat5_id                         = vivid_stag_spacing
|static_stat5_value                      = 10
|static_stat6_id                         = active_skill_base_physical_damage_%_to_convert_to_lightning
|static_stat6_value                      = 60
|static_stat7_id                         = active_skill_shock_chance_+%_final
|static_stat7_value                      = 50
|static_stat8_id                         = active_skill_base_area_of_effect_radius
|static_stat8_value                      = 20
|static_stat9_id                         = quality_display_active_skill_base_area_of_effect_radius_is_gem
|static_stat9_value                      = 1
|static_stat10_id                        = vivid_stag_cascade_number_of_damaging_areas
|static_stat10_value                     = 4
|static_stat11_id                        = base_skill_effect_duration
|static_stat11_value                     = 4000
|stat_text                               = Converts 60% of Physical damage to Lightning damage
50% more chance to Shock
Shockwave radius is 2 metres
Stags leap 4 times
Shocked Ground duration is 4 seconds
|level1                                  = 1
|level1_level_requirement                = 0
|level1_damage_multiplier                = 100
|level2                                  = 2
|level2_level_requirement                = 3
|level2_damage_multiplier                = 110
|level3                                  = 3
|level3_level_requirement                = 6
|level3_damage_multiplier                = 121
|level4                                  = 4
|level4_level_requirement                = 10
|level4_damage_multiplier                = 132
|level5                                  = 5
|level5_level_requirement                = 14
|level5_damage_multiplier                = 143
|level6                                  = 6
|level6_level_requirement                = 18
|level6_damage_multiplier                = 154
|level7                                  = 7
|level7_level_requirement                = 22
|level7_damage_multiplier                = 166
|level8                                  = 8
|level8_level_requirement                = 26
|level8_damage_multiplier                = 177
|level9                                  = 9
|level9_level_requirement                = 31
|level9_damage_multiplier                = 187
|level10                                 = 10
|level10_level_requirement               = 36
|level10_damage_multiplier               = 198
|level11                                 = 11
|level11_level_requirement               = 41
|level11_damage_multiplier               = 209
|level12                                 = 12
|level12_level_requirement               = 46
|level12_damage_multiplier               = 222
|level13                                 = 13
|level13_level_requirement               = 52
|level13_damage_multiplier               = 235
|level14                                 = 14
|level14_level_requirement               = 58
|level14_damage_multiplier               = 249
|level15                                 = 15
|level15_level_requirement               = 64
|level15_damage_multiplier               = 265
|level16                                 = 16
|level16_level_requirement               = 66
|level16_damage_multiplier               = 281
|level17                                 = 17
|level17_level_requirement               = 72
|level17_damage_multiplier               = 299
|level18                                 = 18
|level18_level_requirement               = 78
|level18_damage_multiplier               = 319
|level19                                 = 19
|level19_level_requirement               = 84
|level19_damage_multiplier               = 340
|level20                                 = 20
|level20_level_requirement               = 90
|level20_damage_multiplier               = 362
|inventory_icon                          = Ascendancy
|drop_enabled                            = false
|drop_text                               = Granted by the Spirit Walker ascendancy notable Vivid Stampede.
|release_version                         = 0.5.0
}}

Vivid Stampede is an triggered attack skill granted by the Spirit Walker ascendancy notable {{psl|Vivid Stampede}}. When triggered, all Vivid Wisps generated by the passive will be consumed to summon Spirit Stags that leap forward. Each time it lands, it creates a damaging shockwave that deals physical and lightning damage and leave behind shocked ground.

## Skill functions and interactions
If {{psl|Sacred Unity}} is allocated, Spirit Stags will leap towards nearby enemies.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Lightning Attunement
|t1_2 = Concentrated Area
|t1_3 = page=Shock (support gem)
|t2_1 = Blind I
|t2_2 = Shock Conduction
|t2_3 = Frenzied Riposte
|t3_1 = Magnified Area II
|t3_2 = Static Shocks
|t3_3 = Electromagnetism
|t4_1 = Overcharge
|t4_2 = Bounty II
|t4_3 = Lightning Exposure
|t5_1 = Blind II
|t5_2 = Lightning Mastery
|t5_3 = Elemental Armament III
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
