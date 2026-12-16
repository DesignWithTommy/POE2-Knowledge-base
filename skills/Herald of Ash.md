# Herald of Ash
source: https://www.poe2wiki.net/wiki/Herald_of_Ash
last_edit: 2026-12-09T13:55:22Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Buff skill gems, Duration skill gems, Fire skill gems, Herald skill gems, Item tables without results, Persistent skill gems, Strength skill gems

{{Item
|rarity_id                               = normal
|name                                    = Herald of Ash
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemHeraldOfAsh
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 100
|gem_tags                                = Buff, Persistent, AoE, Fire, Duration, Herald
|gem_tier                                = 4
|skill_id                                = HeraldOfAshPlayer
|gem_description                         = While active, enemies you sufficiently Overkill with non-Herald Attacks will cause an explosion that Ignites nearby enemies based on the Overkill damage dealt.
|active_skill_name                       = Herald of Ash
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Warstaff, Claw, Dagger, Spear, Bow, Flail, Crossbow, Talisman
|equipment_requirement                   = Any Martial Weapon
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = An additional +(0.25-5)% of Overkill damage contributes to base Ignite damage
|quality_type1_stat1_id                  = herald_of_ash_burning_%_overkill_damage_per_minute
|quality_type1_stat1_value               = 15000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 30
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = quality_display_herald_of_ash_burning_%_overkill_damage_per_minute_is_gem
|static_stat2_value                      = 1
|static_stat3_id                         = herald_of_ash_overkill_threshold_%
|static_stat3_value                      = 20
|stat_text                               = Ignite surrounding enemies if Overkill damage is at least 20% of enemy's maximum Life
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 9
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 14
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 21
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 28
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 35
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 41
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 48
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 57
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 65
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 74
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 82
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 92
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 103
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 113
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 116
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 126
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 137
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 147
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 157
|skill_icon                              = Herald of Ash
|release_version                         = 0.1.0
}}

Herald of Ash is a persistent herald buff skill. Whenever you sufficiently overkill an enemy with an attack, it creates a fiery explosion that ignites nearby enemies, deal damage over time based on the overkill damage.

## Skill functions and interactions
## Gem level progression
{{Skill progression}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Precision I
|t2_1 = Direstrike I
|t2_2 = Herbalism I
|t3_1 = Cannibalism I
|t3_2 = Deadly Herald
|t4_1 = Direstrike II
|t4_2 = Herbalism II
|t5_1 = Fire Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now ignites as though dealing 30-49% of overkill Damage as Fire Damage at gem levels 4-20, rather than igniting for 17.67-23% of overkill damage as fire damage per second.
* This does not affect the basic functionality of the skill, but fixes a number of bugs that caused its ignites to not function properly.
}}
{{Version history table row|0.2.0|
* Herald of Ash's Explosion Radius is now 1.2 metres (previously 1).
* Herald of Ash quality now provides "An additional +0-5% of Overkill damage contributes to base Ignite Damage", instead of the previous "Ignite surrounding enemies if Overkill damage is at least 0-2% of Enemy's Maximum Life" benefit that was actively detrimental.
* The on-kill effects of Herald skills can no longer trigger from kills caused by Herald skills.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
{{Navbox Skills}}
