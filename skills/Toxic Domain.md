# Toxic Domain
source: https://www.poe2wiki.net/wiki/Toxic_Domain
last_edit: 2026-12-09T13:16:09Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Buff skill gems, Chaos skill gems, Dexterity skill gems, Duration skill gems, Item tables without results, Pages with broken item links, Physical skill gems, Plant skill gems

{{Item
|rarity_id                               = normal
|name                                    = Toxic Domain
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemToxicDomain
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Buff, Attack, AoE, Physical, Chaos, Duration, Plant
|gem_tier                                = 13
|skill_id                                = ToxicDomainPlayer
|gem_description                         = Create an area of Toxic Bloom on the ground around you. While in the Bloom, you have increased Skill costs, Regenerate Life, and your Projectile Attacks attach a Toxic Pustule, which can be Poisoned. Pustules will Detonate after a duration, shortened by applying Poison, dealing more damage based on the stored Poison damage and applying Poison in an area around it.
|active_skill_name                       = Toxic Domain
|item_class_id_restriction               = Spear, Bow, Crossbow
|equipment_requirement                   = Spear, Bow, Crossbow
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.015-0.3) metres to Toxic Bloom radius
|quality_type1_breakpoints               = 6.666666666666667
|quality_type1_stat1_id                  = active_skill_base_area_of_effect_radius
|quality_type1_stat1_value               = 150
|static_stored_uses                      = 1
|static_cooldown                         = 11
|static_attack_speed_multiplier          = 100
|static_duration                         = 8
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
|static_stat6_id                         = active_skill_base_area_of_effect_radius
|static_stat6_value                      = 30
|static_stat7_id                         = base_skill_effect_duration
|static_stat7_value                      = 8000
|static_stat8_id                         = skill_specific_stat_description_mode
|static_stat8_value                      = 1
|static_stat9_id                         = toxic_domain_mana_cost_+%
|static_stat9_value                      = 25
|static_stat10_id                        = toxic_domain_pustule_chance_%
|static_stat10_value                     = 100
|stat_text                               = {{c|gem|Toxic Bloom}}
Toxic Bloom Radius is 3 metres
Toxic Bloom duration is 8 seconds
Each enemy can have up to 1 Pustule attached
Regenerate (5.67-41.67) life per second
Skill costs are increased by 25%
Projectile Hits attach a Pustule

{{c|gem|Pustule Explosion}}
{{c|gemproperty|Attack Damage:}} {{c|value|(38-119)%}}
Always Poison on Hit
Pustule Detonation radius is 1.6 meters
Pustule Detonates after 15 seconds
Pustules store expected damage from Poisons inflicted on them and detonate sooner when Poisoned
Stored Poison grants up to 300% more explosion Damage
Stored Poison adds up to 1.5 metres to base explosion radius
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 24
|level1_damage_multiplier                = 100
|level1_stat_text                        = Regenerate 5.67 life per second
|level1_stat1_id                         = toxic_domain_healing_per_minute_+
|level1_stat1_value                      = 340
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 27
|level2_damage_multiplier                = 110
|level2_stat_text                        = Regenerate 7.47 life per second
|level2_stat1_id                         = toxic_domain_healing_per_minute_+
|level2_stat1_value                      = 448
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 31
|level3_damage_multiplier                = 121
|level3_stat_text                        = Regenerate 9.27 life per second
|level3_stat1_id                         = toxic_domain_healing_per_minute_+
|level3_stat1_value                      = 556
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 34
|level4_damage_multiplier                = 132
|level4_stat_text                        = Regenerate 11.07 life per second
|level4_stat1_id                         = toxic_domain_healing_per_minute_+
|level4_stat1_value                      = 664
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 38
|level5_damage_multiplier                = 142
|level5_stat_text                        = Regenerate 12.87 life per second
|level5_stat1_id                         = toxic_domain_healing_per_minute_+
|level5_stat1_value                      = 772
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 41
|level6_damage_multiplier                = 153
|level6_stat_text                        = Regenerate 14.67 life per second
|level6_stat1_id                         = toxic_domain_healing_per_minute_+
|level6_stat1_value                      = 880
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 45
|level7_damage_multiplier                = 164
|level7_stat_text                        = Regenerate 16.47 life per second
|level7_stat1_id                         = toxic_domain_healing_per_minute_+
|level7_stat1_value                      = 988
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 49
|level8_damage_multiplier                = 174
|level8_stat_text                        = Regenerate 18.27 life per second
|level8_stat1_id                         = toxic_domain_healing_per_minute_+
|level8_stat1_value                      = 1096
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 53
|level9_damage_multiplier                = 182
|level9_stat_text                        = Regenerate 20.07 life per second
|level9_stat1_id                         = toxic_domain_healing_per_minute_+
|level9_stat1_value                      = 1204
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 57
|level10_damage_multiplier               = 191
|level10_stat_text                       = Regenerate 21.87 life per second
|level10_stat1_id                        = toxic_domain_healing_per_minute_+
|level10_stat1_value                     = 1312
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 61
|level11_damage_multiplier               = 201
|level11_stat_text                       = Regenerate 23.67 life per second
|level11_stat1_id                        = toxic_domain_healing_per_minute_+
|level11_stat1_value                     = 1420
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 66
|level12_damage_multiplier               = 211
|level12_stat_text                       = Regenerate 25.47 life per second
|level12_stat1_id                        = toxic_domain_healing_per_minute_+
|level12_stat1_value                     = 1528
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 70
|level13_damage_multiplier               = 222
|level13_stat_text                       = Regenerate 27.27 life per second
|level13_stat1_id                        = toxic_domain_healing_per_minute_+
|level13_stat1_value                     = 1636
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 75
|level14_damage_multiplier               = 233
|level14_stat_text                       = Regenerate 29.07 life per second
|level14_stat1_id                        = toxic_domain_healing_per_minute_+
|level14_stat1_value                     = 1744
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 80
|level15_damage_multiplier               = 244
|level15_stat_text                       = Regenerate 30.87 life per second
|level15_stat1_id                        = toxic_domain_healing_per_minute_+
|level15_stat1_value                     = 1852
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 85
|level16_damage_multiplier               = 257
|level16_stat_text                       = Regenerate 32.67 life per second
|level16_stat1_id                        = toxic_domain_healing_per_minute_+
|level16_stat1_value                     = 1960
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 90
|level17_damage_multiplier               = 269
|level17_stat_text                       = Regenerate 34.47 life per second
|level17_stat1_id                        = toxic_domain_healing_per_minute_+
|level17_stat1_value                     = 2068
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 95
|level18_damage_multiplier               = 283
|level18_stat_text                       = Regenerate 36.27 life per second
|level18_stat1_id                        = toxic_domain_healing_per_minute_+
|level18_stat1_value                     = 2176
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 101
|level19_damage_multiplier               = 297
|level19_stat_text                       = Regenerate 38.07 life per second
|level19_stat1_id                        = toxic_domain_healing_per_minute_+
|level19_stat1_value                     = 2284
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 106
|level20_damage_multiplier               = 312
|level20_stat_text                       = Regenerate 41.67 life per second
|level20_stat1_id                        = toxic_domain_healing_per_minute_+
|level20_stat1_value                     = 2500
|release_version                         = 0.3.0
}}

Toxic Domain is a buff skill that create an area of Toxic Bloom on the ground around you. While in the Bloom, you have increased Skill costs, regenerate Life, and your Projectile Attacks attach a Toxic Pustule, which can be Poisoned. Pustules detonate sooner when Poisoned, dealing damage and applying Poison in an area around them.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Regenerate
Life
  |c1_header          = Regenerate x life per second
  |c1_pattern_extract = Regenerate (%d+%.*%d*) life per second
  |c1_pattern_value   = %s
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Corrosion
|t1_2 = Magnified Area I
|t1_3 = Prolonged Duration I
|t2_1 = Blind I
|t2_2 = Bounty I
|t2_3 = Short Fuse I
|t3_1 = Cooldown Recovery I
|t3_2 = Magnified Area II
|t3_3 = Prolonged Duration II
|t4_1 = Cooldown Recovery II
|t4_2 = Long Fuse I
|t4_3 = Short Fuse II
|t5_1 = Blind II
|t5_2 = Chaos Mastery
|t5_3 = Long Fuse II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Toxic Pustule explosion now deals 89-138% damage at Gem levels 13-20 (previously 84-119%).
* Life Regeneration while in the domain is now 52.87-81.67 life per second (previously 27.27-41.67).
* The Pustule Explosion has also been changed to allow for smoother progression when gaining gem levels.
* Previously the per level poison damage required for the pustules to detonate faster could result in players forgoing levelling up their Toxic Domain as pustules would take too long to Detonate. While this can still occur this has been significantly improved.
}}
{{Version history table row|0.4.0|
* Toxic Domain: Now grants Regenerate 54-82 life per second at Gem levels 13-20 (previously 27-41). Pustule explosion mechanics are now consistent across skills, pustules have a base Detonation duration of 15 seconds which can be caused to Detonate faster by poisoning the pustules, resulting in a more violent explosion.
}}
{{Version history table row|0.3.0c|
* Toxic Domain now requires a Bow, Spear, or Crossbow to use.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
