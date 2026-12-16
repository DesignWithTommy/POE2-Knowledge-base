# Shield Charge
source: https://www.poe2wiki.net/wiki/Shield_Charge
last_edit: 2026-06-23T00:45:44Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Articles describing bugs, Articles with unconfirmed statements, Attack skill gems, Base items, Channelling skill gems, Item tables without results, Melee skill gems, Pages with broken item links, Physical skill gems, Strength skill gems, Travel skill gems

{{Item
|rarity_id                               = normal
|name                                    = Shield Charge
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = up_to_level_8_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemShieldCharge
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 100
|gem_tags                                = Attack, AoE, Melee, Physical, Channelling, Travel
|gem_tier                                = 3
|skill_id                                = ShieldChargePlayer
|gem_description                         = Channel to charge in the target direction. You will crash into enemies on your path, stopping your charge and dealing damage to enemies in an area, and extra damage to the enemies you collided with. While charging, your Shield is raised and you will Block all incoming Blockable hits.
|active_skill_name                       = Shield Charge
|item_class_id_restriction               = Shield
|equipment_requirement                   = Armoured Shield
|cast_time                               = 1.0
|static_cost_types                       = ManaPerMinute
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Deals up to an additional +(2-40)% more Damage, based on the distance travelled
|quality_type1_stat1_id                  = base_additional_damage_from_distance_+%_final
|quality_type1_stat1_value               = 2000
|static_critical_strike_chance           = 5
|static_attack_speed_multiplier          = 100
|static_duration                         = 5
|static_attack_time                      = 0.6
|static_stat1_id                         = active_block_cannot_be_stunned
|static_stat1_value                      = 1
|static_stat2_id                         = attack_is_melee_override
|static_stat2_value                      = 1
|static_stat3_id                         = base_minimum_channel_time_ms
|static_stat3_value                      = 1300
|static_stat4_id                         = base_skill_effect_duration
|static_stat4_value                      = 5000
|static_stat5_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat5_value                      = 1
|static_stat6_id                         = is_area_damage
|static_stat6_value                      = 1
|static_stat7_id                         = replace_off_hand_unarmed_attack_stats_with_shield_type
|static_stat7_value                      = 1
|static_stat8_id                         = shield_charge_base_movement_speed
|static_stat8_value                      = 90
|static_stat9_id                         = shield_charge_extra_distance
|static_stat9_value                      = 80
|static_stat10_id                        = shield_charge_hit_damage_stun_multiplier_when_fully_charged_+%_final
|static_stat10_value                     = 400
|static_stat11_id                        = shield_charge_pushiness_+
|static_stat11_value                     = 10
|static_stat12_id                        = shield_charge_pushiness_+_while_fully_charged
|static_stat12_value                     = -20
|static_stat13_id                        = off_hand_minimum_added_physical_damage_per_15_shield_armour
|static_stat13_value                     = 3
|static_stat14_id                        = off_hand_maximum_added_physical_damage_per_15_shield_armour
|static_stat14_value                     = 5
|static_stat15_id                        = base_additional_damage_from_distance_+%_final
|static_stat15_value                     = 100
|static_stat16_id                        = display_charge_speed_is_move_speed
|static_stat16_value                     = 1
|static_stat17_id                        = active_skill_base_area_of_effect_radius
|static_stat17_value                     = 24
|stat_text                               = {{c|gem|Area of Effect}}
(3-85) to (5-128) Base Off Hand Physical Damage
3 to 5 Added Physical Damage per 15 Armour on Shield
Deals up to an additional +100% more Damage, based on the distance travelled
Run speed is affected by movement speed modifiers instead of Attack speed modifiers
Impact radius is 2.4 metres

{{c|gem|Collision}}
{{c|gemproperty|Attack Damage:}} {{c|value|(60–217)% of base}}
(3-85) to (5-128) Base Off Hand Physical Damage
Knocks Back Enemies
6 to 8 Added Physical Damage per 15 Armour on Shield
50% more Stun buildup
Deals up to an additional +100% more Damage, based on the distance travelled
Impact radius is 2.4 metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_cost_amounts                     = 432
|level1_damage_multiplier                = 30
|level1_stat_text                        = 3 to 5 Base Off Hand Physical Damage
|level1_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level1_stat1_value                      = 3
|level1_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level1_stat2_value                      = 5
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 9
|level2_cost_amounts                     = 500
|level2_damage_multiplier                = 33
|level2_stat_text                        = 5 to 8 Base Off Hand Physical Damage
|level2_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level2_stat1_value                      = 5
|level2_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level2_stat2_value                      = 8
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 14
|level3_cost_amounts                     = 573
|level3_damage_multiplier                = 36
|level3_stat_text                        = 8 to 12 Base Off Hand Physical Damage
|level3_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level3_stat1_value                      = 8
|level3_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level3_stat2_value                      = 12
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 21
|level4_cost_amounts                     = 651
|level4_damage_multiplier                = 40
|level4_stat_text                        = 11 to 17 Base Off Hand Physical Damage
|level4_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level4_stat1_value                      = 11
|level4_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level4_stat2_value                      = 17
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 28
|level5_cost_amounts                     = 734
|level5_damage_multiplier                = 43
|level5_stat_text                        = 14 to 21 Base Off Hand Physical Damage
|level5_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level5_stat1_value                      = 14
|level5_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level5_stat2_value                      = 21
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 35
|level6_cost_amounts                     = 823
|level6_damage_multiplier                = 46
|level6_stat_text                        = 18 to 26 Base Off Hand Physical Damage
|level6_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level6_stat1_value                      = 18
|level6_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level6_stat2_value                      = 26
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 41
|level7_cost_amounts                     = 919
|level7_damage_multiplier                = 49
|level7_stat_text                        = 21 to 32 Base Off Hand Physical Damage
|level7_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level7_stat1_value                      = 21
|level7_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level7_stat2_value                      = 32
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 48
|level8_cost_amounts                     = 1021
|level8_damage_multiplier                = 52
|level8_stat_text                        = 25 to 37 Base Off Hand Physical Damage
|level8_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level8_stat1_value                      = 25
|level8_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level8_stat2_value                      = 37
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 57
|level9_cost_amounts                     = 1130
|level9_damage_multiplier                = 55
|level9_stat_text                        = 29 to 43 Base Off Hand Physical Damage
|level9_stat1_id                         = off_hand_weapon_minimum_physical_damage
|level9_stat1_value                      = 29
|level9_stat2_id                         = off_hand_weapon_maximum_physical_damage
|level9_stat2_value                      = 43
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 65
|level10_cost_amounts                    = 1246
|level10_damage_multiplier               = 57
|level10_stat_text                       = 33 to 50 Base Off Hand Physical Damage
|level10_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level10_stat1_value                     = 33
|level10_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level10_stat2_value                     = 50
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 74
|level11_cost_amounts                    = 1371
|level11_damage_multiplier               = 60
|level11_stat_text                       = 37 to 56 Base Off Hand Physical Damage
|level11_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level11_stat1_value                     = 37
|level11_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level11_stat2_value                     = 56
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 82
|level12_cost_amounts                    = 1503
|level12_damage_multiplier               = 63
|level12_stat_text                       = 42 to 63 Base Off Hand Physical Damage
|level12_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level12_stat1_value                     = 42
|level12_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level12_stat2_value                     = 63
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 92
|level13_cost_amounts                    = 1644
|level13_damage_multiplier               = 66
|level13_stat_text                       = 47 to 70 Base Off Hand Physical Damage
|level13_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level13_stat1_value                     = 47
|level13_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level13_stat2_value                     = 70
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 103
|level14_cost_amounts                    = 1795
|level14_damage_multiplier               = 70
|level14_stat_text                       = 52 to 78 Base Off Hand Physical Damage
|level14_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level14_stat1_value                     = 52
|level14_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level14_stat2_value                     = 78
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 113
|level15_cost_amounts                    = 1955
|level15_damage_multiplier               = 73
|level15_stat_text                       = 57 to 85 Base Off Hand Physical Damage
|level15_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level15_stat1_value                     = 57
|level15_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level15_stat2_value                     = 85
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 116
|level16_cost_amounts                    = 2125
|level16_damage_multiplier               = 77
|level16_stat_text                       = 62 to 93 Base Off Hand Physical Damage
|level16_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level16_stat1_value                     = 62
|level16_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level16_stat2_value                     = 93
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 126
|level17_cost_amounts                    = 2306
|level17_damage_multiplier               = 81
|level17_stat_text                       = 68 to 101 Base Off Hand Physical Damage
|level17_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level17_stat1_value                     = 68
|level17_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level17_stat2_value                     = 101
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 137
|level18_cost_amounts                    = 2499
|level18_damage_multiplier               = 85
|level18_stat_text                       = 73 to 110 Base Off Hand Physical Damage
|level18_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level18_stat1_value                     = 73
|level18_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level18_stat2_value                     = 110
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 147
|level19_cost_amounts                    = 2704
|level19_damage_multiplier               = 89
|level19_stat_text                       = 79 to 119 Base Off Hand Physical Damage
|level19_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level19_stat1_value                     = 79
|level19_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level19_stat2_value                     = 119
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 157
|level20_cost_amounts                    = 2921
|level20_damage_multiplier               = 94
|level20_stat_text                       = 85 to 128 Base Off Hand Physical Damage
|level20_stat1_id                        = off_hand_weapon_minimum_physical_damage
|level20_stat1_value                     = 85
|level20_stat2_id                        = off_hand_weapon_maximum_physical_damage
|level20_stat2_value                     = 128
|release_version                         = 0.1.0
}}

Shield Charge is a channelling attack skill for armoured shields that makes the user charge in the target direction. Upon hitting an enemy or terrain the charge stops, dealing physical damage around the user, dealing more damage with distance traveled. During the charge, the character is considered to have their shield raised.

## Skill functions and interactions
User counts as using Active Block from Raise Shield while channelling.

Base damage from this skill scales off of the equipped shield's Armour rating. Conditional modifiers that increase the Armour provided by the shield do not contribute towards the skill's damage. Passive skills with the mod X% increased Defences from Equipped Shield does not affect the skill's damage.

Your weapon's local modifiers will not scale the damage of this skill. Damage is classified as off-hand damage regardless of the type of weapon you have equipped in your main hand or if you're unarmed.

Channelling Shield Charge counts as having your shield lowered, allowing your Heavy Stun bar to deplete {{Bug}}{{confirm}}. Despite this, the skill still triggers effects from Notables such as Towering Shield, as it satisfies the condition for having a Raised Shield if it blocks something during the charge.

Shield Charge's animations are split up into three separate parts:
* Windup: Affected by attack time/speed.
* Movement: +90% to base movement speed, before any increases/reductions
* Winddown: Small finishing animation with short attack time

## Gem level progression
{{Skill progression
|c1_abbr              = Off Hand
Damage
  |c1_header          = x to y Base Off Hand Physical Damage
  |c1_pattern_extract = (%d+) to (%d+) Base Off Hand Physical Damage
  |c1_pattern_value   = %d&nbsp;to&nbsp;%d
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Opening Move
|t1_2 = Stomping Ground
|t1_3 = Vanguard I
|t2_1 = Momentum
|t2_2 = Stun I
|t2_3 = Vanguard II
|t3_1 = Brink II
|t3_2 = Close Combat I
|t3_3 = Steadfast II
|t4_1 = Enduring Impact II
|t4_2 = Heavy Swing
|t4_3 = Stun II
|t5_1 = Heft
|t5_2 = Rapid Attacks III
|t5_3 = Stun III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Shield Charge: Collision now deals 85-254% of Attack Damage (previously 73-217%) at Gem levels 3-20.
}}
{{Version history table row|0.3.0|
* Shield Charge: The skill's base movement speed has been reduced by 25%, but it no longer has a cooldown. Now has a Base Attack Time of 0.6 seconds (previously 0.5), and now deals up to 100% more Damage, based on the distance travelled. Area of Effect now deals 30-94% Attack Damage at gem levels 3-20 (previously 85-254%), while the Collision now deals 60-217% Attack Damage (previously 303-906%). Quality now provides Deals up to +0-40% more Damage, based on the distance travelled (previously 0-10% increased Cooldown Recovery Rate).
}}
{{Version history table row|0.2.0|
* Blocking a hit by raising your shield or parrying now gives you a chance to avoid accumulating heavy stun buildup equal to the chance you would otherwise have had to evade the hit.
* Unified stun mechanics and terminology between players and monsters. The "stagger" that players suffer when blocking too much damage with their shield raised is now a heavy stun. Players are still unable to be heavy stunned unless a mechanic specifically states otherwise.
* Players can no longer be light stunned while their shield is raised.
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Now restricted to Armoured Shields.{{undocumented}}
}}
{{Version history table row|0.1.0e|
* Resonating Shield, Shield Charge and Shield Wall now have 6-8 added Physical Damage per 15 Armour on your Shield at all Levels.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
