# Skeletal Storm Mage
source: https://www.poe2wiki.net/wiki/Skeletal_Storm_Mage
last_edit: 2025-12-17T10:43:26Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence skill gems, Item tables without results, Lightning skill gems, Minion skill gems, Pages with broken item links, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Skeletal Storm Mage
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemSkeletalStormMage
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Minion, Persistent, Lightning
|gem_tier                                = 11
|skill_id                                = SummonSkeletalStormMagesPlayer
|additional_skill_ids                    = CommandSkeletalStormMagePlayer
|gem_description                         = Activate to summon Reviving Skeletal Storm Mages that can call down a lightning strike on dead Skeletons on Command.
|active_skill_name                       = Skeletal Storm Mage Minion
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Minions gain (1-20)% of their maximum Life as Extra maximum Energy Shield
|quality_type1_stat1_id                  = minion_maximum_life_%_to_gain_as_maximum_energy_shield
|quality_type1_stat1_value               = 1000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = display_minion_monster_type
|static_stat1_value                      = 2
|static_stat2_id                         = display_statset_no_hit_damage
|static_stat2_value                      = 1
|static_stat3_id                         = is_resummoning_minion
|static_stat3_value                      = 1
|static_stat4_id                         = minion_base_resummon_time_ms
|static_stat4_value                      = 12000
|static_stat5_id                         = skeletal_graft_buff_effect_magnitude
|static_stat5_value                      = 25
|stat_text                               = {{c|gem|Command: Death Storm}}
{{c|gemproperty|Cooldown Time:}} {{c|value|5.00 sec}}
{{c|gemproperty|Cast Time:}} {{c|value|2.00 sec}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|10.00%}}
{{c|gemdesc|Lightning bolts strike all fallen Skeletons in the area, creating Shocked Ground around them.}}
Deals 10 to 59 Lightning Damage
Bolt explosion radius is 2 metres
Shocked Ground radius is 2 metres
Shocked Ground duration is 6 seconds
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_spirit_reservation_flat          = 120
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_spirit_reservation_flat          = 87
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_spirit_reservation_flat          = 66
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_spirit_reservation_flat          = 54
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_spirit_reservation_flat          = 49
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_spirit_reservation_flat          = 49
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_spirit_reservation_flat          = 45
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_spirit_reservation_flat          = 45
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_spirit_reservation_flat          = 45
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_spirit_reservation_flat         = 42
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_spirit_reservation_flat         = 42
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_spirit_reservation_flat         = 42
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_spirit_reservation_flat         = 40
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_spirit_reservation_flat         = 40
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_spirit_reservation_flat         = 40
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_spirit_reservation_flat         = 40
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_spirit_reservation_flat         = 39
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_spirit_reservation_flat         = 39
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_spirit_reservation_flat         = 39
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_spirit_reservation_flat         = 39
|skill_icon                              = Skeletal Storm Mage
|release_version                         = 0.1.0
}}

Skeletal Storm Mage is a minion skill that reserves Spirit to summon persistent skeleton mage minions.

## Skill functions and interactions
Skeletal Storm Mages automatically revive 7 seconds after being killed.
This timer is reset whenever one or more minions die, and can be shortened through certain passives on the skill tree.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Chain I
|t1_2 = Magnified Area I
|t1_3 = Shock
|t2_1 = Bidding I
|t2_2 = Chain II
|t2_3 = Electrocute
|t3_1 = Elemental Focus
|t3_2 = Feeding Frenzy I
|t3_3 = Muster
|t4_1 = Bidding II
|t4_2 = Feeding Frenzy II
|t4_3 = Overcharge
|t5_1 = Chain III
|t5_2 = Lightning Mastery
|t5_3 = Persistent Ground III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* Skeletal Storm Mage: Command: Death Storm now deals 154-551 to 873-3121 Lightning Damage at Gem levels 11-20 (previously 128-459 to 727-2600). Bolt and Shocked Ground radius is now 2 metres (previously 1.8). Projectiles now Chain 2 times at all Gem levels (previously 2-4).
}}
{{Version history table row|0.2.0c|
* Minions have approximately 15% more Life through the early Campaign, tapering down to be unchanged by Gem Level 30 (or so).
** Gem Level 10 Minions now have 41% More Damage.
** Gem Level 15 Minions now have 50% More Damage.
** Gem Level 20 Minions now have 60% More Damage.
** Gem Level 30 Minions now have 79% More Damage.
}}
{{Version history table row|0.2.0|
* Adjusted Minion Damage and Life scaling. General Damage and Life is the same early game, but lower than before at higher levels, especially past Gem level 20+.
* Skeletal Storm Mage chain count now scales up with minion gem level, up to +4 Chains at Gem level 20 (previously +2 at all levels).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
