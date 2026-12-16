# Skeletal Frost Mage
source: https://www.poe2wiki.net/wiki/Skeletal_Frost_Mage
last_edit: 2026-12-09T13:36:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Cold skill gems, Intelligence skill gems, Item tables without results, Minion skill gems, Pages with broken item links, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Skeletal Frost Mage
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemSkeletalFrostMage
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Minion, Persistent, Cold
|gem_tier                                = 5
|skill_id                                = SummonSkeletalFrostMagesPlayer
|additional_skill_ids                    = CommandSkeletalFrostMagePlayer
|gem_description                         = Activate to summon Reviving Skeletal Frost Mages that can envelop your Minions in an icy shield on Command.
|active_skill_name                       = Skeletal Frost Mage Minion
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Minions deal (1-20)% more damage
|quality_type1_stat1_id                  = active_skill_minion_damage_+%_final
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
|static_stat5_value                      = 35
|stat_text                               = {{c|gem|Command: Ice Armour}}
{{c|gemproperty|Cooldown Time:}} {{c|value|12.00 sec}}
{{c|gemdesc|Command a Skeletal Frost Mage to target a location or Minion and apply Ice Armour to Minions in an area, reducing damage taken from Hits, causing damage to enemies that Hit them, and counting as Frozen for other effects.}}
Ice Armour radius is 4 meters
Ice Armour duration is 6 seconds
Ice Armour grants 40% reduced damage taken from Hits
Ice Armour deals (12-107) to (17-160) Cold damage to enemies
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
|level7_spirit_reservation_flat          = 46
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_spirit_reservation_flat          = 46
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_spirit_reservation_flat          = 46
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_spirit_reservation_flat         = 43
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_spirit_reservation_flat         = 43
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_spirit_reservation_flat         = 43
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_spirit_reservation_flat         = 41
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_spirit_reservation_flat         = 41
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_spirit_reservation_flat         = 41
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_spirit_reservation_flat         = 41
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
|skill_icon                              = Skeletal Frost Mage
|release_version                         = 0.1.0
}}

Skeletal Frost Mage is a minion skill that reserves Spirit to summon persistent skeleton mage minions.

## Skill functions and interactions
Skeletal Frost Mages automatically revive after 7 seconds after being killed, you can decrease that time with passives from skill tree.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Last Gasp
|t1_2 = Multishot I
|t1_3 = Pierce I
|t2_1 = Bidding I
|t2_2 = Freeze
|t2_3 = Multishot II
|t3_1 = Muster
|t3_2 = Pierce II
|t3_3 = Wildshards I
|t4_1 = Bidding II
|t4_2 = Nova Projectiles II
|t4_3 = Projectile Acceleration II
|t5_1 = Minion Mastery
|t5_2 = Projectile Acceleration III
|t5_3 = Wildshards II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Cooldown on Command: Ice Armour is now 6 seconds (previously 12 seconds), and Ice Armour Duration is now 4 seconds (previously 6 seconds).
}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* Skeletal Frost Mage: Has a new Command Skill: Ice Armour. Ice Armour coats minions in an area in frost, reducing the damage they take from Hits, causes enemies that Hit them to take Cold damage, and counts as Frozen for other effects and Skills.Quality now provides Minions deal 0-20% more Damage, instead of 0-10% reduced Reservation.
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
* Skeletal Frost Mage's Ice Bomb now has an 8 second cooldown (previously 6).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
