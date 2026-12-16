# Shred
source: https://www.poe2wiki.net/wiki/Shred
last_edit: 2026-12-09T16:27:55Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Cold skill gems, Item tables without results, Melee skill gems, Pages with broken item links, Payoff skill gems, Projectile skill gems, Shapeshift skill gems, Strike skill gems, Trigger skill gems, Werewolf skill gems

{{Item
|rarity_id                               = normal
|name                                    = Shred
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemWolfShred
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, Shapeshift, Werewolf, AoE, Melee, Strike, Projectile, Trigger, Cold, Payoff
|gem_tier                                = 0
|skill_id                                = WolfShredPlayer
|additional_skill_ids                    = IceFragmentsPlayer
|gem_description                         = Shapeshift into a Werewolf and lash out with a flurry of claw swipes. The first Attack can dash to faraway enemies and the final Attack Strikes twice. Attacking a Frozen enemy will create Ice Fragments, which are Projectiles that land and explode after a short delay.
|active_skill_name                       = Shred
|item_class_id_restriction               = Talisman
|equipment_requirement                   = Talisman
|cast_time                               = 1.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% increased Attack Speed
|quality_type1_stat1_id                  = attack_speed_+%
|quality_type1_stat1_value               = 1000
|static_attack_speed_multiplier          = 200
|static_stat1_id                         = base_melee_dash_range
|static_stat1_value                      = 40
|static_stat2_id                         = frozen_claws_dash_cooldown_ms
|static_stat2_value                      = 1500
|static_stat3_id                         = is_area_damage
|static_stat3_value                      = 1
|static_stat4_id                         = melee_conditional_step_distance
|static_stat4_value                      = 10
|static_stat5_id                         = never_freeze
|static_stat5_value                      = 1
|static_stat6_id                         = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat6_value                      = 1
|static_stat7_id                         = statset_index_for_fifth_animation_combo_index
|static_stat7_value                      = 1
|static_stat8_id                         = statset_index_for_final_animation_combo_index
|static_stat8_value                      = 2
|static_stat9_id                         = statset_index_for_fourth_animation_combo_index
|static_stat9_value                      = 1
|static_stat10_id                        = statset_index_for_third_animation_combo_index
|static_stat10_value                     = 1
|static_stat11_id                        = frozen_claws_hits_trigger_ballistic_ice_chunks_vs_frozen_enemies
|static_stat11_value                     = 1
|stat_text                               = Triggers Ice Fragments on Hit against
Frozen enemies, no more than once per use
|level1                                  = True
|level1_level_requirement                = 0
|level1_damage_multiplier                = 40
|level2                                  = True
|level2_level_requirement                = 3
|level2_damage_multiplier                = 44
|level3                                  = True
|level3_level_requirement                = 6
|level3_damage_multiplier                = 48
|level4                                  = True
|level4_level_requirement                = 10
|level4_damage_multiplier                = 53
|level5                                  = True
|level5_level_requirement                = 14
|level5_damage_multiplier                = 57
|level6                                  = True
|level6_level_requirement                = 18
|level6_damage_multiplier                = 61
|level7                                  = True
|level7_level_requirement                = 22
|level7_damage_multiplier                = 66
|level8                                  = True
|level8_level_requirement                = 26
|level8_damage_multiplier                = 69
|level9                                  = True
|level9_level_requirement                = 31
|level9_damage_multiplier                = 73
|level10                                 = True
|level10_level_requirement               = 36
|level10_damage_multiplier               = 77
|level11                                 = True
|level11_level_requirement               = 41
|level11_damage_multiplier               = 80
|level12                                 = True
|level12_level_requirement               = 46
|level12_damage_multiplier               = 84
|level13                                 = True
|level13_level_requirement               = 52
|level13_damage_multiplier               = 89
|level14                                 = True
|level14_level_requirement               = 58
|level14_damage_multiplier               = 93
|level15                                 = True
|level15_level_requirement               = 64
|level15_damage_multiplier               = 98
|level16                                 = True
|level16_level_requirement               = 66
|level16_damage_multiplier               = 103
|level17                                 = True
|level17_level_requirement               = 72
|level17_damage_multiplier               = 108
|level18                                 = True
|level18_level_requirement               = 78
|level18_damage_multiplier               = 113
|level19                                 = True
|level19_level_requirement               = 84
|level19_damage_multiplier               = 119
|level20                                 = True
|level20_level_requirement               = 90
|level20_damage_multiplier               = 125
|inventory_icon                          = Item
|drop_enabled                            = false
|drop_text                               = Granted as an inherent weapon skill from a Talismans.
|release_version                         = 0.4.0
}}

Shred is a basic attack skill for werewolf.

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Crescendo I
|t1_2 = Magnified Area I
|t1_3 = Rapid Attacks I
|t2_1 = Frozen Spite
|t2_2 = Life Leech I
|t2_3 = Short Fuse I
|t3_1 = Life Leech II
|t3_2 = Magnified Area II
|t3_3 = Rending Apex
|t4_1 = Rage II
|t4_2 = Rapid Attacks II
|t4_3 = Short Fuse II
|t5_1 = Long Fuse II
|t5_2 = Rage III
|t5_3 = Rapid Attacks III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Quality now grants 0-20% increased Attack Speed (previously 0-10% more Attack Speed).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
