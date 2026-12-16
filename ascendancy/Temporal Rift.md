# Temporal Rift
source: https://www.poe2wiki.net/wiki/Temporal_Rift
last_edit: 2026-06-23T23:52:57Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy active skills, Base items, Buff skill gems, Persistent skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Temporal Rift
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancyTemporalRift
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Spell, Buff, Persistent
|gem_tier                                = 0
|skill_id                                = TemporalRiftPlayer
|gem_description                         = While active, passively leaves afterimages of your recent past. Cast the Spell to return to the oldest afterimage, teleporting to that location and resetting your Life, Mana and Energy Shield to the values they had at the time. Removes any upcoming damage delayed by Phased Form on use.
|active_skill_name                       = Temporal Rift
|cast_time                               = 0.1
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.5-10)% increased Cooldown Recovery Rate
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = base_cooldown_speed_+%
|quality_type1_stat1_value               = 500
|static_stored_uses                      = 1
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = skill_cannot_be_stunned
|static_stat1_value                      = 1
|static_stat2_id                         = skill_desired_amount_override
|static_stat2_value                      = 1
|static_stat3_id                         = skill_specific_stat_description_mode
|static_stat3_value                      = 1
|static_stat4_id                         = temporal_rift_maximum_snapshots
|static_stat4_value                      = 16
|static_stat5_id                         = temporal_rift_snapshot_interval
|static_stat5_value                      = 250
|static_stat6_id                         = spell_cast_time_cannot_be_modified
|static_stat6_value                      = 1
|stat_text                               = Removes damage delayed by Phased Form
Maximum 16 afterimages
Creates an afterimage every 0.25 seconds
This Spell's Cast Speed cannot be modified
|level1                                  = 1
|level1_level_requirement                = 0
|level1_cooldown                         = 7
|level2                                  = 2
|level2_level_requirement                = 3
|level2_cooldown                         = 6.9
|level3                                  = 3
|level3_level_requirement                = 6
|level3_cooldown                         = 6.8
|level4                                  = 4
|level4_level_requirement                = 10
|level4_cooldown                         = 6.7
|level5                                  = 5
|level5_level_requirement                = 14
|level5_cooldown                         = 6.6
|level6                                  = 6
|level6_level_requirement                = 18
|level6_cooldown                         = 6.5
|level7                                  = 7
|level7_level_requirement                = 22
|level7_cooldown                         = 6.4
|level8                                  = 8
|level8_level_requirement                = 26
|level8_cooldown                         = 6.3
|level9                                  = 9
|level9_level_requirement                = 31
|level9_cooldown                         = 6.2
|level10                                 = 10
|level10_level_requirement               = 36
|level10_cooldown                        = 6.1
|level11                                 = 11
|level11_level_requirement               = 41
|level11_cooldown                        = 6
|level12                                 = 12
|level12_level_requirement               = 46
|level12_cooldown                        = 5.9
|level13                                 = 13
|level13_level_requirement               = 52
|level13_cooldown                        = 5.8
|level14                                 = 14
|level14_level_requirement               = 58
|level14_cooldown                        = 5.7
|level15                                 = 15
|level15_level_requirement               = 64
|level15_cooldown                        = 5.6
|level16                                 = 16
|level16_level_requirement               = 66
|level16_cooldown                        = 5.5
|level17                                 = 17
|level17_level_requirement               = 72
|level17_cooldown                        = 5.4
|level18                                 = 18
|level18_level_requirement               = 78
|level18_cooldown                        = 5.3
|level19                                 = 19
|level19_level_requirement               = 84
|level19_cooldown                        = 5.2
|level20                                 = 20
|level20_level_requirement               = 90
|level20_cooldown                        = 5.1
|inventory_icon                          = Ascendancy
|drop_enabled                            = false
|drop_text                               = Granted by the Chronomancer ascendancy notable Footprints in the Sand.
|release_version                         = 0.1.0
}}

Temporal Rift is a persistent buff skill granted by the Chronomancer ascendancy notable Footprints in the Sand. Once activated, it constantly passively creates afterimages of the player character. When the Temporal Rift skill is cast, it will teleport the player to the location of the oldest afterimage (up to 4 seconds prior), and resets life, mana, and energy shield to the values snapshotted when that afterimage was created. In addition, any damage that was delayed by Phased Form will be removed.

## Skill functions and interactions
Resetting resources through Temporal Rift does not count as recovery or loss and cannot be modified through other stats.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Clarity I
|t1_2 = Vitality I
|t2_1 = Mysticism I
|t2_2 = Second Wind I
|t3_1 = Cooldown Recovery I
|t3_2 = Strong Hearted
|t4_1 = Clarity II
|t4_2 = Cooldown Recovery II
|t4_3 = Second Wind II
|t5_1 = Second Wind III
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* The Temporal Rift Skill granted by the Footprints in the Sand Notable Passive Skill has been updated. It now has a cast time of 0.1 seconds (previously 0.5), and now also removes delayed damage from Phased Form.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}

{{sister|poewiki}}
