# Skeletal Cleric
source: https://www.poe2wiki.net/wiki/Skeletal_Cleric
last_edit: 2026-06-01T17:17:10Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence skill gems, Item tables without results, Minion skill gems, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Skeletal Cleric
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemSkeletalCleric
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Minion, Persistent
|gem_tier                                = 13
|skill_id                                = SummonSkeletalClericsPlayer
|gem_description                         = Activate to summon Reviving Skeletal Clerics that heal other minions and revive fallen Skeletons.
|active_skill_name                       = Skeletal Cleric Minion
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Revived Skeletons are immune to Damage for (0.15-3) seconds after being Revived
|quality_type1_stat1_id                  = skeletal_cleric_revived_skeletons_immune_for_X_ms
|quality_type1_stat1_value               = 150000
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
|static_stat5_value                      = 30
|stat_text                               = 
|level1                                  = 1
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_spirit_reservation_flat          = 60
|level2                                  = 2
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_spirit_reservation_flat          = 44
|level3                                  = 3
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_spirit_reservation_flat          = 33
|level4                                  = 4
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_spirit_reservation_flat          = 27
|level5                                  = 5
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_spirit_reservation_flat          = 25
|level6                                  = 6
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_spirit_reservation_flat          = 25
|level7                                  = 7
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_spirit_reservation_flat          = 23
|level8                                  = 8
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_spirit_reservation_flat          = 23
|level9                                  = 9
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_spirit_reservation_flat          = 23
|level10                                 = 10
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_spirit_reservation_flat         = 22
|level11                                 = 11
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_spirit_reservation_flat         = 22
|level12                                 = 12
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_spirit_reservation_flat         = 22
|level13                                 = 13
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_spirit_reservation_flat         = 21
|level14                                 = 14
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_spirit_reservation_flat         = 21
|level15                                 = 15
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_spirit_reservation_flat         = 21
|level16                                 = 16
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_spirit_reservation_flat         = 21
|level17                                 = 17
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_spirit_reservation_flat         = 20
|level18                                 = 18
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_spirit_reservation_flat         = 20
|level19                                 = 19
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_spirit_reservation_flat         = 20
|level20                                 = 20
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_spirit_reservation_flat         = 20
|skill_icon                              = Skeletal Cleric
|release_version                         = 0.1.0
}}

Skeletal Cleric is a minion skill that reserves Spirit to summon persistent skeleton cleric minions.

## Skill functions and interactions
They can heal all other minions and revive your skeletons.

Skeletal Clerics automatically revive 7 seconds after being killed.
This timer is reset whenever one or more minions die, and can be shortened through certain passives on the skill tree or items such as Necromantle.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Last Gasp
|t1_2 = Meat Shield I
|t1_3 = Rapid Casting I
|t2_1 = Deathmarch
|t3_1 = Essence Harvest
|t3_2 = Meat Shield II
|t4_1 = Rapid Casting II
|t5_1 = Minion Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Skeletal Cleric: Quality now provides Revived Skeletons are immune to damage for 0-3 seconds after being revived, instead of 0-30% more Maximum Minion Life.
}}
{{Version history table row|0.2.0c|
* Minions have approximately 15% more Life through the early Campaign, tapering down to be unchanged by Gem Level 30 (or so).
** Gem Level 10 Minions now have 41% More Damage.
** Gem Level 15 Minions now have 50% More Damage.
** Gem Level 20 Minions now have 60% More Damage.
** Gem Level 30 Minions now have 79% More Damage.
* The Life threshold Skeletal Arsonists can target other Minions, and the heal amount of Skeletal Cleric has been adjusted proportionately to the Minion Life changes.
}}
{{Version history table row|0.2.0|
* Adjusted Minion Damage and Life scaling. General Damage and Life is the same early game, but lower than before at higher levels, especially past Gem level 20+.
* Adjusted Skeletal Cleric's Heal Life scaling accordingly.
* Improved Skeletal Cleric behaviour to reduce cases where they would run at enemies and attempt to attack them.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
