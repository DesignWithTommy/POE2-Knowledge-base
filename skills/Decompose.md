# Decompose
source: https://www.poe2wiki.net/wiki/Decompose
last_edit: 2026-12-09T16:16:26Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Chaos skill gems, Duration skill gems, Fire skill gems, Intelligence skill gems, Item granted skills, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Decompose
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemCorpseCloud
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, AoE, Fire, Chaos, Duration
|gem_tier                                = 0
|skill_id                                = CorpseCloudPlayer
|gem_description                         = Consume a Corpse to create a cloud of flammable Poisonous gas. Any Burning effects or Detonator skills will explode the gas cloud, creating a fiery explosion.
|active_skill_name                       = Decompose
|cast_time                               = 0.8
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.05-1) seconds to Cloud duration
|quality_type1_stat1_id                  = base_skill_effect_duration
|quality_type1_stat1_value               = 50000
|quality_type1_stat2_id                  = base_secondary_skill_effect_duration
|quality_type1_stat2_value               = 50000
|static_cost_amounts                     = 0
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = can_perform_skill_while_moving
|static_stat1_value                      = 1
|static_stat2_id                         = explosion_delay_ms
|static_stat2_value                      = 400
|static_stat3_id                         = is_area_damage
|static_stat3_value                      = 1
|static_stat4_id                         = movement_speed_+%_final_while_performing_action
|static_stat4_value                      = -70
|static_stat5_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat5_value                      = 160
|static_stat6_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat6_value                      = 50
|static_stat7_id                         = spread_contagion_base_radius_when_using_corpse
|static_stat7_value                      = 28
|static_stat8_id                         = number_of_poison_cloud_allowed
|static_stat8_value                      = 6
|static_stat9_id                         = corpse_explosion_monster_life_permillage_chaos
|static_stat9_value                      = 100
|static_stat10_id                        = active_skill_ground_effect_area_of_effect_+%_final_per_second
|static_stat10_value                     = 20
|static_stat11_id                        = active_skill_ground_effect_area_of_effect_+%_final_per_second_max
|static_stat11_value                     = 80
|static_stat12_id                        = active_skill_base_area_of_effect_radius
|static_stat12_value                     = 16
|static_stat13_id                        = base_skill_effect_duration
|static_stat13_value                     = 4000
|static_stat14_id                        = quality_display_base_skill_effect_duration_is_gem
|static_stat14_value                     = 1
|stat_text                               = {{c|gem|Poison Cloud}}
Limit 6 Poison Clouds
Poisons enemies as though dealing Chaos damage equal to 10% of Corpse's maximum Life
Gains +20% more Radius per second, up to a maximum of +80%
Cloud radius is 1.6 metres
Cloud duration is 4 seconds

{{c|gem|Explosion}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|8.00%}}
Cloud radius is 1.6 metres
Cloud duration is 4 seconds
Deals (11–352) to (17–529) Fire Damage
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|inventory_icon                          = item
|drop_enabled                            = false
|drop_text                               = Granted as an inherent skill from Acrid Wand and Corpsewade.
|release_version                         = 0.1.0
}}

Decompose is a spell skill granted as the inherent weapon skill of an Acrid Wand, as well as by the unique item Corpsewade which triggers it on each step. This skill causes nearby corpses to release an expanding poison gas cloud that deals damage based on the corpse's maximum life. The gas clouds can be detonated with burning damage to create a fiery explosion.

## Skill functions and interactions
* Gas clouds are considered to be a ground effect.
* Has a limit of 6 Poison Clouds, this however can be bypassed with the Persistent Ground support gem.
* The skill applies Poisons through Fake Hits.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Corrosion
|t1_2 = Prolonged Duration I
|t1_3 = Withering Touch
|t2_1 = Bounty I
|t2_2 = Bursting Plague
|t2_3 = Encroaching Ground
|t3_1 = Magnified Area II
|t3_2 = Persistent Ground II
|t3_3 = Prolonged Duration II
|t4_1 = Bounty II
|t4_2 = Deadly Poison II
|t5_1 = Chaos Mastery
|t5_2 = Persistent Ground III
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.3.0|
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. 
* The following skills found as inherent skills on Wands and Staves now deal approximately 12% more Damage from skill level 11 onwards: Bone Blast, Chaos Bolt, Decompose, Firebolt, Freezing Shards, Lightning Bolt, Power Siphon, and Solar Orb.
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Decompose, the Skill granted by the Corpsewade Unique Boots, now causes the Poison Cloud to poison enemies as though dealing Chaos damage equal up to 10% of Corpse's Maximum Life at Gem levels 1-20 (previously 30-39.5%).
* Gas Arrow, Gas Grenades and Decompose now have a limit of 6 Poison Clouds.
* Skills with Expanding ground effects were unintentionally scaling radius over time instead of area of effect. They still scale the radius, though we have updated the descriptions and lowered the values on many of the affected skills:
** The Poison Cloud on Gas Arrow, Gas Grenade and Decompose now gain 20% more Radius per second, up to a maximum of 80% (all previously 50%, up to a maximum of 200%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
