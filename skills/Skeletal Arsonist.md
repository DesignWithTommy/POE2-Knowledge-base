# Skeletal Arsonist
source: https://www.poe2wiki.net/wiki/Skeletal_Arsonist
last_edit: 2026-12-09T13:35:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Detonator skill gems, Fire skill gems, Intelligence skill gems, Item tables without results, Minion skill gems, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Skeletal Arsonist
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemSkeletalArsonist
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Minion, Persistent, Fire, Detonator
|gem_tier                                = 3
|skill_id                                = SummonSkeletalArsonistsPlayer
|additional_skill_ids                    = CommandSkeletalArsonistPlayer
|gem_description                         = Activate to summon bomb-throwing, Reviving Skeletal Arsonists that can detonate other Minions on Command.
|active_skill_name                       = Skeletal Arsonist Minion
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Deals additional Fire Damage equal to +(0.2–4)% of Minion's maximum Life
|quality_type1_stat1_id                  = 
|quality_type1_stat1_value               = 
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
|stat_text                               = {{c|gem|Command: Explosive Demise}}
{{c|gemproperty|Cooldown Time:}} {{c|normal|3.00 sec}}
{{c|gemproperty|Attack Damage:}} {{c|value|300% of base}}
{{c|gemdesc|Detonate an allied Minion whose current Life is below a threshold, dealing heavy Attack damage to nearby enemies.}}
Converts 100% of Physical Damage to Fire Damage
Deals additional Fire Damage equal to 8% of Minion's maximum Life
Can target Minions with (30–1096) Life or less
Explosion radius is 2.4 metres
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
|level4_spirit_reservation_flat          = 47
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_spirit_reservation_flat          = 47
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_spirit_reservation_flat          = 47
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_spirit_reservation_flat          = 44
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_spirit_reservation_flat          = 44
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_spirit_reservation_flat          = 44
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
|skill_icon                              = Skeletal Arsonist
|release_version                         = 0.1.0
}}

Skeletal Arsonist is a minion skill that reserves Spirit to summon persistent skeleton arsonists.

## Skill functions and interactions
During their command skill, Arsonists detonate one other minion that is below the life threshold of the skill, dealing damage to nearby enemies.

Skeletal Arsonists automatically revive after 7 seconds after being killed.
This timer is reset whenever one or more minions die, and can be shortened through certain passives on the skill tree or items such as Necromantle.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Elemental Armament I
|t1_2 = Magnified Area I
|t1_3 = Multishot I
|t2_1 = Bidding I
|t2_2 = Elemental Armament II
|t2_3 = Multishot II
|t3_1 = Eternal Flame II
|t3_2 = Feeding Frenzy I
|t3_3 = Muster
|t4_1 = Bidding II
|t4_2 = Feeding Frenzy II
|t4_3 = Fire Exposure
|t5_1 = Fire Mastery
|t5_2 = Fire Penetration II
|t5_3 = Ignite III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Minions which explode due to Explosive Demise Command skill's effect are now considered detonators.
}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* Skeletal Arsonist: Explosive Demise is now an Attack instead of Spell, dealing 300% Attack Damage. Now deals additional Fire Damage equal to 8% of Minion's maximum Life (previously 12%), and can now target Minions with 30-1096 Life or less (previously 27-913).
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
* Adjusted the target Life Threshold for Skeletal Arsonist's Explosive Demise Skill accordingly with the Life scaling changes.
* Skeletal Arsonist's Explosive Demise Skill deals additional Fire Damage equal to 12% of Minion's maximum Life (previously 15%), and now has 2.4 metres Explosion Radius (previously 2 metres).
}}
{{Version history table row|0.1.0e|
* Skeleton Arsonists' Spirit Costs now match Frost and Ice Mages from Level 5 onwards, making them more expensive while keeping their costs early-game the same.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
