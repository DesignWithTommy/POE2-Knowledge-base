# Trail of Caltrops
source: https://www.poe2wiki.net/wiki/Trail_of_Caltrops
last_edit: 2026-12-10T02:39:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Buff skill gems, Dexterity skill gems, Duration skill gems, Hazard skill gems, Item tables without results, Persistent skill gems, Physical skill gems, Projectile skill gems, Trigger skill gems

{{Item
|rarity_id                               = normal
|name                                    = Trail of Caltrops
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemTrailOfCaltrops
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Attack, Buff, Persistent, AoE, Projectile, Trigger, Physical, Duration, Hazard
|gem_tier                                = 8
|skill_id                                = TrailOfCaltropsPlayer
|additional_skill_ids                    = TriggeredTrailOfCaltropsPlayer
|gem_description                         = While active, scatters caltrops in your wake when you dodge.
|active_skill_name                       = Trail of Caltrops
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.25-5) to maximum number of Caltrops allowed
|quality_type1_breakpoints               = 4
|quality_type1_stat1_id                  = 
|quality_type1_stat1_value               = 
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 30
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = caltrops_on_dodge_first_trigger_at_%_dodge
|static_stat2_value                      = 5
|static_stat3_id                         = caltrops_on_dodge_trigger_interval_%_dodge
|static_stat3_value                      = 20
|static_stat4_id                         = generic_ongoing_trigger_does_not_use_energy
|static_stat4_value                      = 1
|static_stat5_id                         = caltrops_on_dodge_X_triggers
|static_stat5_value                      = 3
|stat_text                               = {{c|gem|Trail of Caltrops}}
Scatters 3 caltrops when you dodge

{{c|gem|Caltrops}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|5.00%}}
{{c|gemproperty|Attack Damage:}} {{c|value|(35–143)%}}
{{c|gemdesc|Maims and deal Attack area damage when triggered by an Enemy. Caltrops are destroyed when triggered, and a maximum of 20 Caltrops can be active at once.}}
(6–159) to (9–238) base Physical Damage
Increases and reduction to Thorns Damage apply to Hit Damage with this skill
Maim on Hit
Caltrop radius is 0.5 meters
Caltrop duration is 8 seconds
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|release_version                         = 0.2.0
}}

Trail of Caltrops is a persistent buff skill that causes you to drop caltrop hazards whenever you dodge roll or use a Travel skill. These caltrops deal physical damage, which can scale with increased/decreased thorns damage, and apply maim to enemies that step on them.

__TOC__

## Skill functions and interactions
While dual wielding this skill will only use the main hand weapon. 

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Multishot I
|t1_2 = Precision I
|t2_1 = Brutality II
|t2_2 = Nova Projectiles I
|t2_3 = Thornskin I
|t3_1 = Life Leech II
|t3_2 = Rearm I
|t4_1 = Delayed Reaction
|t5_1 = Physical Mastery
|t5_2 = Retreat III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now creates 3 Caltrops when you Dodge or Use a Travel Skill (previously only when you Dodged)
}}
{{Version history table row|0.2.0f|
* (Hotfix 7) Fixed a bug where Trail of Caltrops could be used to trigger skills when socketed into a Meta Gem.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
