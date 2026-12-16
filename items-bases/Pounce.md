# Pounce
source: https://www.poe2wiki.net/wiki/Pounce
last_edit: 2026-12-09T16:39:14Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE meta gems, Attack meta gems, Base items, Duration meta gems, Item tables without results, Mark meta gems, Melee meta gems, Minion meta gems, Shapeshift meta gems, Slam meta gems, Travel meta gems, Trigger meta gems, Werewolf meta gems

{{Item
|rarity_id                               = normal
|name                                    = Pounce
|class_id                                = Meta Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemWolfPounce
|help_text                               = Place one or more Skill Gems into this Meta Gem's sockets in the Skills Panel. The socketed Skills will be incorporated into the Meta Gem's effect.
|strength_percent                        = 50
|intelligence_percent                    = 50
|gem_tags                                = Attack, Minion, Shapeshift, Werewolf, AoE, Melee, Slam, Trigger, Mark, Duration, Travel, Meta
|gem_tier                                = 3
|skill_id                                = WolfPouncePlayer
|additional_skill_ids                    = SupportCrossSlashPlayer, WolfPounceMarkPlayer, WolfCrossSlashWolfPlayer
|gem_description                         = Shapeshift into a Werewolf and leap to a target location, damaging enemies in an area around where you land. Predator's Mark will be Triggered targeting the highest Rarity enemy Hit, or if a Mark gem is socketed into this Skill, that Mark will be Triggered instead. Using this Skill allows any Wolf Minions you have to leap immediately.
|active_skill_name                       = Pounce
|item_class_id_restriction               = Talisman
|equipment_requirement                   = Talisman
|cast_time                               = 1.0
|static_cost_types                       = Mana
|static_stored_uses                      = 1
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat1_value                      = 1
|static_stat2_id                         = is_area_damage
|static_stat2_value                      = 1
|static_stat3_id                         = leap_slam_always_knockback_within_range
|static_stat3_value                      = 1
|static_stat4_id                         = wolf_pounce_mark_shockwave_delay_ms
|static_stat4_value                      = 150
|static_stat5_id                         = total_attack_time_+_ms
|static_stat5_value                      = 200
|static_stat6_id                         = active_skill_base_area_of_effect_radius
|static_stat6_value                      = 20
|stat_text                               = {{c|gem|Pounce}}
+0.2 seconds to Total Attack Time
Impact radius is 2 metres

{{c|gem|Predator's Mark}}
{{c|gemproperty|Use Time:}} {{c|value|Instant}}
{{c|gemdesc|Mark a target, causing it to take increased damage based on how many of the target's enemies are near to it. If the target dies, the Mark will Activate to Trigger the Summon Wolf skill and Consume the Mark.}}
Limit 1 Marked Target
Mark Duration is 8 seconds
Marked target takes 3% increased damage for each of its enemies within 6 metres of it, up to 45%

{{c|value|Additional Effects From Quality:}}
Marked target takes (0.05-1)% increased damage for each of its enemies within 6 metres of it, up to (0.75-15)%

{{c|gem|Summon Wolf}}
{{c|gemproperty|Cost:}} {{c|value|0 Mana}}
{{c|gemdesc|This skill is Triggered when Predator's Mark Activates to Summon a Wolf Minion that follows you as long as it lives.}}
Limit 6 Summoned Wolves
Summons +1 Wolf if Marked target is Unique
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 15
|level1_cooldown                         = 6
|level1_damage_multiplier                = 100
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 17
|level2_cooldown                         = 6
|level2_damage_multiplier                = 110
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 20
|level3_cooldown                         = 6
|level3_damage_multiplier                = 121
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 22
|level4_cooldown                         = 5.9
|level4_damage_multiplier                = 132
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 25
|level5_cooldown                         = 5.9
|level5_damage_multiplier                = 142
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 28
|level6_cooldown                         = 5.8
|level6_damage_multiplier                = 153
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 32
|level7_cooldown                         = 5.8
|level7_damage_multiplier                = 164
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 35
|level8_cooldown                         = 5.7
|level8_damage_multiplier                = 174
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 39
|level9_cooldown                         = 5.7
|level9_damage_multiplier                = 182
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 43
|level10_cooldown                        = 5.6
|level10_damage_multiplier               = 191
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 47
|level11_cooldown                        = 5.6
|level11_damage_multiplier               = 201
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 52
|level12_cooldown                        = 5.5
|level12_damage_multiplier               = 211
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 57
|level13_cooldown                        = 5.5
|level13_damage_multiplier               = 222
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 62
|level14_cooldown                        = 5.4
|level14_damage_multiplier               = 233
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 68
|level15_cooldown                        = 5.4
|level15_damage_multiplier               = 244
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 74
|level16_cooldown                        = 5.3
|level16_damage_multiplier               = 257
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 80
|level17_cooldown                        = 5.3
|level17_damage_multiplier               = 269
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 87
|level18_cooldown                        = 5.2
|level18_damage_multiplier               = 283
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 94
|level19_cooldown                        = 5.2
|level19_damage_multiplier               = 297
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 102
|level20_cooldown                        = 5.1
|level20_damage_multiplier               = 312
|release_version                         = 0.4.0
}}

Pounce is a werewolf meta skill. The user leaps to the target location and slams the ground, dealing damage. The skill applies Predator's Mark (or a socketed Mark) on one of the enemies it hits. Predator's Mark causes the marked target to take increased damage per nearby enemy and when activated it summons a wolf minion for the user. 

## Skill functions and interactions
Pounce has three components:
* Pounce: A slam that moves the user to the target location and deal area of effect damage. It will apply a mark to a random enemy hit by the attack, prioritizing the enemy with the highest power. If the skill has a mark skill gem socketed to it, that mark skill will be triggered. Otherwise, it applies Predator's Mark.
* Predator's Mark: A mark that causes the target to take increased damage per nearby enemy (the user and their allies). When the mark is activated or the target dies, it summons a Wolf minion.
* Summon Wolves: A beast minion that uses melee attacks. Wolves are treated as temporary minions, but have an infinite duration.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Fist of War I
|t1_2 = Mark of Siphoning I
|t1_3 = Opening Move
|t2_1 = Crater
|t2_2 = Mark for Death I
|t2_3 = Momentum
|t3_1 = Close Combat I
|t3_2 = Eternal Mark
|t3_3 = Fist of War II
|t4_1 = Heavy Swing
|t4_2 = Mark for Death II
|t4_3 = Mark of Siphoning II
|t5_1 = Close Combat II
|t5_2 = Fist of War III
|t5_3 = Holy Descent
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has 0.35 seconds Added Attack Time (previously 0.2 seconds Total Attack Time).
* Now has a minimum use time of 0.5 seconds.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.5.0|
* Now has a Cooldown of 6-5.1 seconds at gem levels 3-20 (previously 4.9-4 seconds at gem levels 3-20).
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
