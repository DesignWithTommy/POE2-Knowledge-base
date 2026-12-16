# Refutation
source: https://www.poe2wiki.net/wiki/Refutation
last_edit: 2026-12-09T21:19:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff skill gems, Duration skill gems, Item tables without results, Kalguuran gems, Repeatable skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Refutation
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = runeforged, gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemRefutation
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Buff, Spell, Duration, Repeatable
|gem_tier                                = 0
|skill_id                                = RefutationPlayer
|gem_description                         = Spends all your Ward to gain a short-duration Buff that causes you to Block all Blockable Hits and apply Parried to enemies from which you've Blocked a Hit. This Buff is removed if you are Heavy Stunned. While this Buff is active, you cannot be Light Stunned, but Blocking too much damage may Heavy Stun you.
|active_skill_name                       = Refutation
|cast_time                               = 0.65
|static_cost_types                       = Ward
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(1-20)% more Stun Threshold while Buff is active
|quality_type1_stat1_id                  = runic_fortress_stun_threshold_+%_final
|quality_type1_stat1_value               = 1000
|static_stored_uses                      = 1
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 4
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = can_perform_skill_while_moving
|static_stat2_value                      = 1
|static_stat3_id                         = movement_speed_+%_final_while_performing_action
|static_stat3_value                      = -70
|static_stat4_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat4_value                      = 160
|static_stat5_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat5_value                      = 50
|static_stat6_id                         = display_statset_no_hit_damage
|static_stat6_value                      = 1
|static_stat7_id                         = base_skill_effect_duration
|static_stat7_value                      = 4000
|static_stat8_id                         = runic_fortress_stun_threshold_+%_final
|static_stat8_value                      = -50
|static_stat9_id                         = runic_fortress_stun_threshold_+%_final_per_10_ward_spent
|static_stat9_value                      = 5
|static_stat10_id                        = base_parry_buff_damage_taken_+%_final_to_apply
|static_stat10_value                     = 50
|stat_text                               = Cooldown does not recover during Buff effect
While the Buff is active, automatically Block from all directions and inflict Parried to Blocked enemies
Buff duration is 4 seconds
50% less Stun Threshold while Buff is active
5% more Stun Threshold while Buff is active per 10 Runic Ward spent
Parried Debuff makes targets take 50% more Attack Damage
Parried Debuff duration is (2-3.9) seconds
|level1                                  = 1
|level1_level_requirement                = 0
|level1_cost_amounts                     = 3
|level1_cooldown                         = 11.9
|level1_stat_text                        = Parried Debuff duration is 2 seconds
|level1_stat1_id                         = base_parry_duration_ms
|level1_stat1_value                      = 2000
|level2                                  = 2
|level2_level_requirement                = 3
|level2_cost_amounts                     = 3
|level2_cooldown                         = 11.8
|level2_stat_text                        = Parried Debuff duration is 2.1 seconds
|level2_stat1_id                         = base_parry_duration_ms
|level2_stat1_value                      = 2100
|level3                                  = 3
|level3_level_requirement                = 6
|level3_cost_amounts                     = 3
|level3_cooldown                         = 11.7
|level3_stat_text                        = Parried Debuff duration is 2.2 seconds
|level3_stat1_id                         = base_parry_duration_ms
|level3_stat1_value                      = 2200
|level4                                  = 4
|level4_level_requirement                = 10
|level4_cost_amounts                     = 4
|level4_cooldown                         = 11.6
|level4_stat_text                        = Parried Debuff duration is 2.3 seconds
|level4_stat1_id                         = base_parry_duration_ms
|level4_stat1_value                      = 2300
|level5                                  = 5
|level5_level_requirement                = 14
|level5_cost_amounts                     = 4
|level5_cooldown                         = 11.5
|level5_stat_text                        = Parried Debuff duration is 2.4 seconds
|level5_stat1_id                         = base_parry_duration_ms
|level5_stat1_value                      = 2400
|level6                                  = 6
|level6_level_requirement                = 18
|level6_cost_amounts                     = 5
|level6_cooldown                         = 11.4
|level6_stat_text                        = Parried Debuff duration is 2.5 seconds
|level6_stat1_id                         = base_parry_duration_ms
|level6_stat1_value                      = 2500
|level7                                  = 7
|level7_level_requirement                = 22
|level7_cost_amounts                     = 5
|level7_cooldown                         = 11.3
|level7_stat_text                        = Parried Debuff duration is 2.6 seconds
|level7_stat1_id                         = base_parry_duration_ms
|level7_stat1_value                      = 2600
|level8                                  = 8
|level8_level_requirement                = 26
|level8_cost_amounts                     = 6
|level8_cooldown                         = 11.2
|level8_stat_text                        = Parried Debuff duration is 2.7 seconds
|level8_stat1_id                         = base_parry_duration_ms
|level8_stat1_value                      = 2700
|level9                                  = 9
|level9_level_requirement                = 31
|level9_cost_amounts                     = 6
|level9_cooldown                         = 11.1
|level9_stat_text                        = Parried Debuff duration is 2.8 seconds
|level9_stat1_id                         = base_parry_duration_ms
|level9_stat1_value                      = 2800
|level10                                 = 10
|level10_level_requirement               = 36
|level10_cost_amounts                    = 7
|level10_cooldown                        = 11
|level10_stat_text                       = Parried Debuff duration is 2.9 seconds
|level10_stat1_id                        = base_parry_duration_ms
|level10_stat1_value                     = 2900
|level11                                 = 11
|level11_level_requirement               = 41
|level11_cost_amounts                    = 7
|level11_cooldown                        = 10.9
|level11_stat_text                       = Parried Debuff duration is 3 seconds
|level11_stat1_id                        = base_parry_duration_ms
|level11_stat1_value                     = 3000
|level12                                 = 12
|level12_level_requirement               = 46
|level12_cost_amounts                    = 8
|level12_cooldown                        = 10.8
|level12_stat_text                       = Parried Debuff duration is 3.1 seconds
|level12_stat1_id                        = base_parry_duration_ms
|level12_stat1_value                     = 3100
|level13                                 = 13
|level13_level_requirement               = 52
|level13_cost_amounts                    = 8
|level13_cooldown                        = 10.7
|level13_stat_text                       = Parried Debuff duration is 3.2 seconds
|level13_stat1_id                        = base_parry_duration_ms
|level13_stat1_value                     = 3200
|level14                                 = 14
|level14_level_requirement               = 58
|level14_cost_amounts                    = 9
|level14_cooldown                        = 10.6
|level14_stat_text                       = Parried Debuff duration is 3.3 seconds
|level14_stat1_id                        = base_parry_duration_ms
|level14_stat1_value                     = 3300
|level15                                 = 15
|level15_level_requirement               = 64
|level15_cost_amounts                    = 9
|level15_cooldown                        = 10.5
|level15_stat_text                       = Parried Debuff duration is 3.4 seconds
|level15_stat1_id                        = base_parry_duration_ms
|level15_stat1_value                     = 3400
|level16                                 = 16
|level16_level_requirement               = 66
|level16_cost_amounts                    = 10
|level16_cooldown                        = 10.4
|level16_stat_text                       = Parried Debuff duration is 3.5 seconds
|level16_stat1_id                        = base_parry_duration_ms
|level16_stat1_value                     = 3500
|level17                                 = 17
|level17_level_requirement               = 72
|level17_cost_amounts                    = 11
|level17_cooldown                        = 10.3
|level17_stat_text                       = Parried Debuff duration is 3.6 seconds
|level17_stat1_id                        = base_parry_duration_ms
|level17_stat1_value                     = 3600
|level18                                 = 18
|level18_level_requirement               = 78
|level18_cost_amounts                    = 11
|level18_cooldown                        = 10.2
|level18_stat_text                       = Parried Debuff duration is 3.7 seconds
|level18_stat1_id                        = base_parry_duration_ms
|level18_stat1_value                     = 3700
|level19                                 = 19
|level19_level_requirement               = 84
|level19_cost_amounts                    = 12
|level19_cooldown                        = 10.1
|level19_stat_text                       = Parried Debuff duration is 3.8 seconds
|level19_stat1_id                        = base_parry_duration_ms
|level19_stat1_value                     = 3800
|level20                                 = 20
|level20_level_requirement               = 90
|level20_cost_amounts                    = 13
|level20_cooldown                        = 10
|level20_stat_text                       = Parried Debuff duration is 3.9 seconds
|level20_stat1_id                        = base_parry_duration_ms
|level20_stat1_value                     = 3900
|release_version                         = 0.5.0
|drop_enabled                            = false
|removal_version                         = 1.0.0
}}

Refutation is a Kalguuran skill. When cast, all Runic Ward is consumed to grant a buff that automatically blocks incoming damage while applying Parried to enemies whose hits were blocked. All hits taken during the effect will apply Heavy Stun buildup and the buff is removed if you become Heavy Stunned.

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Can no longer be obtained.
}}
{{Version history table row|0.5.1|
* Refutation's Cooldown no longer recovers while the Buff is active.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
