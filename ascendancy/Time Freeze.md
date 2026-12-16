# Time Freeze
source: https://www.poe2wiki.net/wiki/Time_Freeze
last_edit: 2026-06-01T17:39:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Ascendancy active skills, Base items, Duration skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Time Freeze
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancyTimeFreeze
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Spell, AoE, Duration
|gem_tier                                = 0
|skill_id                                = TimeFreezePlayer
|gem_description                         = Release a large wave that stops time for all affected enemies for a duration. Duration is lower the more times the enemy has had time stopped for them.
|active_skill_name                       = Time Freeze
|cast_time                               = 0.7
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.5-10)% increased Cooldown Recovery Rate
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = base_cooldown_speed_+%
|quality_type1_stat1_value               = 500
|static_cost_amounts                     = 20
|static_stored_uses                      = 1
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 3
|static_stat1_id                         = cannot_cancel_skill_before_contact_point
|static_stat1_value                      = 1
|static_stat2_id                         = active_skill_base_area_of_effect_radius
|static_stat2_value                      = 100
|static_stat3_id                         = base_skill_effect_duration
|static_stat3_value                      = 3000
|static_stat4_id                         = time_freeze_resistance_duration_ms
|static_stat4_value                      = 30000
|stat_text                               = Wave radius is 10 metres
Time Freeze duration is 3 seconds
Affected Enemies have Time Freeze duration halved for each time they've been Time Frozen in the past 30 seconds
|level1                                  = 1
|level1_level_requirement                = 0
|level1_cooldown                         = 65
|level2                                  = 2
|level2_level_requirement                = 3
|level2_cooldown                         = 64.5
|level3                                  = 3
|level3_level_requirement                = 6
|level3_cooldown                         = 64
|level4                                  = 4
|level4_level_requirement                = 10
|level4_cooldown                         = 63.5
|level5                                  = 5
|level5_level_requirement                = 14
|level5_cooldown                         = 63
|level6                                  = 6
|level6_level_requirement                = 18
|level6_cooldown                         = 62.5
|level7                                  = 7
|level7_level_requirement                = 22
|level7_cooldown                         = 62
|level8                                  = 8
|level8_level_requirement                = 26
|level8_cooldown                         = 61.5
|level9                                  = 9
|level9_level_requirement                = 31
|level9_cooldown                         = 61
|level10                                 = 10
|level10_level_requirement               = 36
|level10_cooldown                        = 60.5
|level11                                 = 11
|level11_level_requirement               = 41
|level11_cooldown                        = 60
|level12                                 = 12
|level12_level_requirement               = 46
|level12_cooldown                        = 59.5
|level13                                 = 13
|level13_level_requirement               = 52
|level13_cooldown                        = 59
|level14                                 = 14
|level14_level_requirement               = 58
|level14_cooldown                        = 58.5
|level15                                 = 15
|level15_level_requirement               = 64
|level15_cooldown                        = 58
|level16                                 = 16
|level16_level_requirement               = 66
|level16_cooldown                        = 57.5
|level17                                 = 17
|level17_level_requirement               = 72
|level17_cooldown                        = 57
|level18                                 = 18
|level18_level_requirement               = 78
|level18_cooldown                        = 56.5
|level19                                 = 19
|level19_level_requirement               = 84
|level19_cooldown                        = 56
|level20                                 = 20
|level20_level_requirement               = 90
|level20_cooldown                        = 55.5
|inventory_icon                          = Ascendancy
|drop_enabled                            = false
|drop_text                               = Granted by the Chronomancer ascendancy notable Unbound Encore.
|release_version                         = 0.1.0
}}

Time Freeze is a spell skill granted by the Chronomancer ascendancy notable Ultimate Command. It allows the player to freeze time around them, stopping nearby enemies for a duration.

## Skill functions and interactions
Time Freeze is considered a slow, and is therefore affected by all penalties to slow including monster rarity and number of characters in a party. Time Freeze does not count as Immobilising.

Time Freeze's duration is halved each time the skill was used within the last 30 seconds. This timer begins after Time Freeze expires, so it is not possible to use Time Freeze indefinitely. However, it is possible with sufficient skill effect duration, cooldown reduction/resets (e.g. Time Snap), and Second Wind I to use it multiple times in a row.

Time Freeze is affected by the slower expiry rate of effects from Temporal Chains.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Prolonged Duration I
|t1_3 = Rapid Casting I
|t2_1 = Second Wind I
|t3_1 = Magnified Area II
|t3_2 = Prolonged Duration II
|t4_1 = Cooldown Recovery II
|t4_2 = Rapid Casting II
|t4_3 = Second Wind II
|t5_1 = Second Wind III
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
