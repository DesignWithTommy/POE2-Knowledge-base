# Summon Infernal Hound
source: https://www.poe2wiki.net/wiki/Summon_Infernal_Hound
last_edit: 2026-12-09T18:04:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy active skills, Base items, Companion skill gems, Fire skill gems, Minion skill gems, Pages with broken item links, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Summon Infernal Hound
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancySummonInfernalHound
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Minion, Companion, Persistent, Fire
|gem_tier                                = 0
|skill_id                                = SummonInfernalHoundPlayer
|gem_description                         = Activate to summon a Reviving Infernal Hound which Ignites enemies near it.
|active_skill_name                       = Summon Infernal Hound
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Minions have (1-20)% more Maximum Life
|quality_type1_stat1_id                  = active_skill_minion_life_+%_final
|quality_type1_stat1_value               = 1000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = display_minion_monster_type
|static_stat1_value                      = 8
|static_stat2_id                         = is_resummoning_minion
|static_stat2_value                      = 1
|static_stat3_id                         = skill_desired_amount_override
|static_stat3_value                      = 1
|static_stat4_id                         = infernal_familiar_minion_burns_for_%_max_life
|static_stat4_value                      = 20
|static_stat5_id                         = infernal_familiar_minion_burn_radius
|static_stat5_value                      = 25
|stat_text                               = Minions Ignite Enemies within a radius of 2.5 metres as though dealt Base Fire Damage equal to 20% of Minion's Maximum Life
|level1                                  = 1
|level1_level_requirement                = 0
|level2                                  = 2
|level2_level_requirement                = 3
|level3                                  = 3
|level3_level_requirement                = 6
|level4                                  = 4
|level4_level_requirement                = 10
|level5                                  = 5
|level5_level_requirement                = 14
|level6                                  = 6
|level6_level_requirement                = 18
|level7                                  = 7
|level7_level_requirement                = 22
|level8                                  = 8
|level8_level_requirement                = 26
|level9                                  = 9
|level9_level_requirement                = 31
|level10                                 = 10
|level10_level_requirement               = 36
|level11                                 = 11
|level11_level_requirement               = 41
|level12                                 = 12
|level12_level_requirement               = 46
|level13                                 = 13
|level13_level_requirement               = 52
|level14                                 = 14
|level14_level_requirement               = 58
|level15                                 = 15
|level15_level_requirement               = 64
|level16                                 = 16
|level16_level_requirement               = 66
|level17                                 = 17
|level17_level_requirement               = 72
|level18                                 = 18
|level18_level_requirement               = 78
|level19                                 = 19
|level19_level_requirement               = 84
|level20                                 = 20
|level20_level_requirement               = 90
|inventory_icon                          = Ascendancy
|drop_enabled                            = false
|drop_text                               = Granted by the Infernalist ascendancy notable Loyal Hellhound.
|release_version                         = 0.1.0
}}

Summon Infernal Hound is a minion skill granted by the Infernalist ascendancy notable Loyal Hellhound that allows the player to summon a Hellhound minion.

## Skill functions and interactions
Summon a Reviving Infernal Hound which Ignites enemies near it. Its Command skill causes them to chase down an enemy and detonate themselves to deal fire damage around it.

Loyal Pack allows you to summon two additional Infernal Hounds.

Ignite Aura: Minions Ignite Enemies within a radius of 2.5 metres as though dealt Base Fire Damage equal to 20% of Minion's Maximum Life. 
* This is similar to the effect granted by Infernal Legion without the drawback of taking a portion of Maximum Life as Fire Damage per second.
* Summon Infernal Hound can be supported by Infernal Legion, but this grants no additional damage and adds the side-effect of the Hound taking Fire Damage per second.
* The area of effect can be scaled with Magnified Effect and passives that scale Minion Area of Effect.
* Fire Exposure support will cause the Ignite Aura to inflict Fire Exposure on affected enemies.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Elemental Armament I
|t1_2 = Last Gasp
|t1_3 = Meat Shield I
|t2_1 = Elemental Armament II
|t2_2 = Loyalty
|t2_3 = Overreach
|t3_1 = Feeding Frenzy I
|t3_2 = Meat Shield II
|t3_3 = Muster
|t4_1 = Feeding Frenzy II
|t4_2 = Hulking Minions
|t4_3 = Searing Flame II
|t5_1 = Elemental Armament III
|t5_2 = Fire Mastery
|t5_3 = Minion Mastery
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Summoned Infernal Hound granted by the Loyal Hellhound Ascendancy Passive Skill is no longer considered a Companion, and now has a Command Skill to Command the Minion to charge at a target and explode dealing Fire damage.
* Added a new Ascendancy Passive Skill, Loyal Pack, which grants Summon 2 additional Infernal Hounds. This requires Loyal Hellhound to allocate.
}}
{{Version history table row|0.3.0|
* The Infernal Hound, granted by the Loyal Hellhound Notable Passive Skill, now Ignites Enemies within 2.5 metres (previously 1.5 metres).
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
* The Loyal Hellhound Ascendancy Passive Skill no longer causes 20% of Damage from Hits to be taken from your Hellhound's Life before you.
* Added "Companion" gem tag.{{Undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
