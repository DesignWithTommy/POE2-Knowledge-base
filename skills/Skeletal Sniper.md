# Skeletal Sniper
source: https://www.poe2wiki.net/wiki/Skeletal_Sniper
last_edit: 2026-12-09T13:37:42Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Chaos skill gems, Fire skill gems, Intelligence skill gems, Item tables without results, Minion skill gems, Pages with broken item links, Persistent skill gems, Physical skill gems

{{Item
|rarity_id                               = normal
|name                                    = Skeletal Sniper
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemSkeletalSniper
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Minion, Persistent, Physical, Fire, Chaos
|gem_tier                                = 1
|skill_id                                = SummonSkeletalSnipersPlayer
|additional_skill_ids                    = CommandSkeletalSniperPlayer
|gem_description                         = Activate to summon long-ranged, Reviving Skeletal Snipers that can fire a gas arrow on Command.
|active_skill_name                       = Skeletal Sniper Minion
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
|static_stat5_value                      = 15
|stat_text                               = 
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_spirit_reservation_flat          = 90
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_spirit_reservation_flat          = 65
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_spirit_reservation_flat          = 50
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_spirit_reservation_flat          = 41
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_spirit_reservation_flat          = 37
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_spirit_reservation_flat          = 37
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_spirit_reservation_flat          = 35
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_spirit_reservation_flat          = 35
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_spirit_reservation_flat          = 35
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_spirit_reservation_flat         = 33
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_spirit_reservation_flat         = 33
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_spirit_reservation_flat         = 33
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_spirit_reservation_flat         = 31
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_spirit_reservation_flat         = 31
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_spirit_reservation_flat         = 31
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_spirit_reservation_flat         = 31
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_spirit_reservation_flat         = 30
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_spirit_reservation_flat         = 30
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_spirit_reservation_flat         = 30
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_spirit_reservation_flat         = 30
|skill_icon                              = Skeletal Sniper
|release_version                         = 0.1.0
}}

Skeletal Sniper is a minion skill that reserves Spirit to summon persistent skeleton archer minions.

## Skill functions and interactions
Skeletal Snipers automatically revive after # seconds after being killed.

Skeletal Snipers create Poison Clouds. Applying a Burning effect or "Detonator" skills on an enemy in the area of a gas cloud will cause it to explode.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Last Gasp
|t1_2 = Meat Shield I
|t1_3 = Sacrificial Lamb I
|t2_1 = Armour Break I
|t2_2 = Brutality II
|t2_3 = Minion Instability
|t3_1 = Essence Harvest
|t3_2 = Feeding Frenzy I
|t3_3 = Sacrificial Lamb II
|t4_1 = Impale
|t4_2 = Infernal Legion II
|t5_1 = Brutality III
|t5_2 = Heft
|t5_3 = Minion Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Cooldown on Command: Gas Arrow is now 4 seconds (previously 6 seconds).
}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* Skeletal Sniper: Command: Gas Arrow cooldown is now 6 seconds (previously 8). Gas Cloud now deals 80% Attack Damage (previously 70%).Quality now provides Minions deal 0-20% more Damage, instead of 0-10% reduced Reservation.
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
* Skeletal Warrior can no longer be engraved in the Gemcutting menu, as it was only provided as a stop-gap until this functionality was implemented. Existing copies of the Skeletal Warrior skill gem have been turned into Skeletal Sniper gems. The Skeletal Warrior skill granted by some sceptres now allows you to summon additional skeletons by reserving spirit, in addition to the two free skeletons it grants automatically.
* Skills with Expanding ground effects were unintentionally scaling radius over time instead of area of effect. They still scale the radius, though we have updated the descriptions and lowered the values on many of the affected skills:
** The Poison Cloud from Skeletal Sniper now gains 20% more Radius per second, up to a maximum of 80% (previously 40%, up to a maximum of 200%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
