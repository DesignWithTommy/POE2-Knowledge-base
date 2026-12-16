# Escape Shot
source: https://www.poe2wiki.net/wiki/Escape_Shot
last_edit: 2026-12-09T16:27:10Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Cold skill gems, Dexterity skill gems, Item tables without results, Projectile skill gems, Trigger skill gems

{{Item
|rarity_id                               = normal
|name                                    = Escape Shot
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemEscapeShot
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Attack, AoE, Projectile, Trigger, Cold
|gem_tier                                = 1
|skill_id                                = EscapeShotPlayer
|additional_skill_ids                    = EscapeShotIceFragmentPlayer
|gem_description                         = Leap backwards, firing an icy arrow which can Chill or Freeze enemies around the location from which you escaped. This arrow will create Ice Fragments on impact.
|active_skill_name                       = Escape Shot
|item_class_id_restriction               = Bow
|equipment_requirement                   = Bow
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (6-120)% more Freeze Buildup
|quality_type1_stat1_id                  = active_skill_hit_damage_freeze_multiplier_+%_final
|quality_type1_stat1_value               = 6000
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_is_projectile
|static_stat1_value                      = 1
|static_stat2_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat2_value                      = 1
|static_stat3_id                         = check_for_targets_between_initiator_and_projectile_source
|static_stat3_value                      = 1
|static_stat4_id                         = has_modular_projectiles_enabled
|static_stat4_value                      = 1
|static_stat5_id                         = is_area_damage
|static_stat5_value                      = 1
|static_stat6_id                         = projectile_distance_override
|static_stat6_value                      = 20
|static_stat7_id                         = projectile_uses_contact_direction
|static_stat7_value                      = 1
|static_stat8_id                         = projectile_uses_contact_position
|static_stat8_value                      = 1
|static_stat9_id                         = projectiles_fire_at_ground
|static_stat9_value                      = 1
|static_stat10_id                        = active_skill_base_physical_damage_%_to_convert_to_cold
|static_stat10_value                     = 80
|static_stat11_id                        = modifiers_to_projectile_count_do_not_apply
|static_stat11_value                     = 1
|static_stat12_id                        = total_attack_time_+_ms
|static_stat12_value                     = 700
|static_stat13_id                        = skill_can_fire_arrows
|static_stat13_value                     = 1
|static_stat14_id                        = active_skill_base_area_of_effect_radius
|static_stat14_value                     = 24
|stat_text                               = Converts 80% of Physical damage to Cold damage
(300-585)% more Magnitude of Chill inflicted
Projectile count cannot be modified
+0.7 seconds to Total Attack Time
(300-585)% more Freeze Buildup
Impact radius is 2.4 metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_cost_amounts                     = 11
|level1_damage_multiplier                = 65
|level1_stat_text                        = 300% more Magnitude of Chill inflicted
300% more Freeze Buildup
|level1_stat1_id                         = active_skill_chill_effect_+%_final
|level1_stat1_value                      = 300
|level1_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level1_stat2_value                      = 300
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level2_cost_amounts                     = 12
|level2_damage_multiplier                = 72
|level2_stat_text                        = 315% more Magnitude of Chill inflicted
315% more Freeze Buildup
|level2_stat1_id                         = active_skill_chill_effect_+%_final
|level2_stat1_value                      = 315
|level2_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level2_stat2_value                      = 315
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level3_cost_amounts                     = 14
|level3_damage_multiplier                = 79
|level3_stat_text                        = 330% more Magnitude of Chill inflicted
330% more Freeze Buildup
|level3_stat1_id                         = active_skill_chill_effect_+%_final
|level3_stat1_value                      = 330
|level3_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level3_stat2_value                      = 330
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level4_cost_amounts                     = 16
|level4_damage_multiplier                = 87
|level4_stat_text                        = 345% more Magnitude of Chill inflicted
345% more Freeze Buildup
|level4_stat1_id                         = active_skill_chill_effect_+%_final
|level4_stat1_value                      = 345
|level4_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level4_stat2_value                      = 345
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level5_cost_amounts                     = 18
|level5_damage_multiplier                = 94
|level5_stat_text                        = 360% more Magnitude of Chill inflicted
360% more Freeze Buildup
|level5_stat1_id                         = active_skill_chill_effect_+%_final
|level5_stat1_value                      = 360
|level5_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level5_stat2_value                      = 360
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level6_cost_amounts                     = 21
|level6_damage_multiplier                = 102
|level6_stat_text                        = 375% more Magnitude of Chill inflicted
375% more Freeze Buildup
|level6_stat1_id                         = active_skill_chill_effect_+%_final
|level6_stat1_value                      = 375
|level6_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level6_stat2_value                      = 375
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level7_cost_amounts                     = 23
|level7_damage_multiplier                = 110
|level7_stat_text                        = 390% more Magnitude of Chill inflicted
390% more Freeze Buildup
|level7_stat1_id                         = active_skill_chill_effect_+%_final
|level7_stat1_value                      = 390
|level7_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level7_stat2_value                      = 390
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level8_cost_amounts                     = 26
|level8_damage_multiplier                = 118
|level8_stat_text                        = 405% more Magnitude of Chill inflicted
405% more Freeze Buildup
|level8_stat1_id                         = active_skill_chill_effect_+%_final
|level8_stat1_value                      = 405
|level8_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level8_stat2_value                      = 405
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level9_cost_amounts                     = 28
|level9_damage_multiplier                = 125
|level9_stat_text                        = 420% more Magnitude of Chill inflicted
420% more Freeze Buildup
|level9_stat1_id                         = active_skill_chill_effect_+%_final
|level9_stat1_value                      = 420
|level9_stat2_id                         = active_skill_hit_damage_freeze_multiplier_+%_final
|level9_stat2_value                      = 420
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level10_cost_amounts                    = 31
|level10_damage_multiplier               = 133
|level10_stat_text                       = 435% more Magnitude of Chill inflicted
435% more Freeze Buildup
|level10_stat1_id                        = active_skill_chill_effect_+%_final
|level10_stat1_value                     = 435
|level10_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level10_stat2_value                     = 435
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level11_cost_amounts                    = 35
|level11_damage_multiplier               = 142
|level11_stat_text                       = 450% more Magnitude of Chill inflicted
450% more Freeze Buildup
|level11_stat1_id                        = active_skill_chill_effect_+%_final
|level11_stat1_value                     = 450
|level11_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level11_stat2_value                     = 450
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level12_cost_amounts                    = 38
|level12_damage_multiplier               = 152
|level12_stat_text                       = 465% more Magnitude of Chill inflicted
465% more Freeze Buildup
|level12_stat1_id                        = active_skill_chill_effect_+%_final
|level12_stat1_value                     = 465
|level12_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level12_stat2_value                     = 465
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level13_cost_amounts                    = 42
|level13_damage_multiplier               = 162
|level13_stat_text                       = 480% more Magnitude of Chill inflicted
480% more Freeze Buildup
|level13_stat1_id                        = active_skill_chill_effect_+%_final
|level13_stat1_value                     = 480
|level13_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level13_stat2_value                     = 480
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level14_cost_amounts                    = 45
|level14_damage_multiplier               = 173
|level14_stat_text                       = 495% more Magnitude of Chill inflicted
495% more Freeze Buildup
|level14_stat1_id                        = active_skill_chill_effect_+%_final
|level14_stat1_value                     = 495
|level14_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level14_stat2_value                     = 495
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level15_cost_amounts                    = 49
|level15_damage_multiplier               = 185
|level15_stat_text                       = 510% more Magnitude of Chill inflicted
510% more Freeze Buildup
|level15_stat1_id                        = active_skill_chill_effect_+%_final
|level15_stat1_value                     = 510
|level15_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level15_stat2_value                     = 510
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level16_cost_amounts                    = 54
|level16_damage_multiplier               = 199
|level16_stat_text                       = 525% more Magnitude of Chill inflicted
525% more Freeze Buildup
|level16_stat1_id                        = active_skill_chill_effect_+%_final
|level16_stat1_value                     = 525
|level16_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level16_stat2_value                     = 525
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level17_cost_amounts                    = 58
|level17_damage_multiplier               = 213
|level17_stat_text                       = 540% more Magnitude of Chill inflicted
540% more Freeze Buildup
|level17_stat1_id                        = active_skill_chill_effect_+%_final
|level17_stat1_value                     = 540
|level17_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level17_stat2_value                     = 540
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level18_cost_amounts                    = 63
|level18_damage_multiplier               = 229
|level18_stat_text                       = 555% more Magnitude of Chill inflicted
555% more Freeze Buildup
|level18_stat1_id                        = active_skill_chill_effect_+%_final
|level18_stat1_value                     = 555
|level18_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level18_stat2_value                     = 555
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level19_cost_amounts                    = 69
|level19_damage_multiplier               = 246
|level19_stat_text                       = 570% more Magnitude of Chill inflicted
570% more Freeze Buildup
|level19_stat1_id                        = active_skill_chill_effect_+%_final
|level19_stat1_value                     = 570
|level19_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level19_stat2_value                     = 570
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|level20_cost_amounts                    = 74
|level20_damage_multiplier               = 265
|level20_stat_text                       = 585% more Magnitude of Chill inflicted
585% more Freeze Buildup
|level20_stat1_id                        = active_skill_chill_effect_+%_final
|level20_stat1_value                     = 585
|level20_stat2_id                        = active_skill_hit_damage_freeze_multiplier_+%_final
|level20_stat2_value                     = 585
|release_version                         = 0.1.0
}}

Escape Shot is a bow attack skill that on use causes the player to leap backwards into the air while firing a cold arrow towards the ground, dealing cold damage in an area and leaving behind ice fragments that explode after a short duration to deal damage.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Chill
Magnitude
  |c1_header          = x% more Magnitude of Chill inflicted
  |c1_pattern_extract = (%d+)%% more Magnitude of Chill inflicted
  |c1_pattern_value   = %d%%
|c2_abbr              = Freeze
Buildup
  |c2_header          = x% more Freeze Buildup
  |c2_pattern_extract = (%d+)%% more Freeze Buildup
  |c2_pattern_value   = %d%%
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Cold Attunement
|t1_2 = Deep Freeze
|t1_3 = Ice Bite I
|t2_1 = Freeze
|t2_2 = Frost Nexus
|t2_3 = Short Fuse I
|t3_1 = Alignment I
|t3_2 = Magnified Area II
|t4_1 = Cold Exposure
|t4_2 = Culling Strike I
|t4_3 = Short Fuse II
|t5_1 = Close Combat II
|t5_2 = Holy Descent
|t5_3 = Long Fuse II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has 0.4 seconds Added Attack Time (previously 0.4 seconds Total Attack Time).
* Travel distance reduced by 15%.
* Now has a minimum use time of 0.5 seconds.
* Ice Fragments now deal 60-245% damage (previously 60-187%).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Ice Fragments (created by skills such as from Escape Shot and Ice-Tipped Arrows) are now only able to hit each enemy once per group of Fragments created.
* Escape Shot: Now fires 7 Ice Fragment Projectiles (previously 4), fires additional Ice Fragments as it levels up (11 at Level 20) and now deals 60-265% of Attack Damage (previously 55-172%). Ice Fragments now have an Explosion radius of 2 metres (previously 1.5 metres). Now has equal Magnitude of Chill inflicted as Freeze Buildup.
}}
{{Version history table row|0.3.0|
* Escape Shot: Now creates ice fragments in its area of effect. These fragments explode after a short duration to deal additional damage. Additionally, it now causes you to travel 6 metres back (previously 4.5 metres).
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Escape Shot now scales Freeze Buildup with Gem level, up to 585% more at Gem level 20 (previously 300% at all levels). Quality is now 0-120% more Freeze Buildup (previously 0-80%).
* The jumps performed when using Escape Shot and Toxic Growth now allow you to jump over enemies and small amounts of terrain. Vaulting Impact will also receive this change at a later date.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
