# Ancestral Cry
source: https://www.poe2wiki.net/wiki/Ancestral_Cry
last_edit: 2026-12-09T16:41:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Buff skill gems, Conditional skill gems, Duration skill gems, Fire skill gems, Item tables without results, Melee skill gems, Nova skill gems, Pages with broken item links, Projectile skill gems, Slam skill gems, Strength skill gems, Trigger skill gems, Warcry skill gems

{{Item
|rarity_id                               = normal
|name                                    = Ancestral Cry
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAncestralCry
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 100
|gem_tags                                = Warcry, Attack, Buff, AoE, Melee, Slam, Projectile, Trigger, Fire, Duration, Nova, Conditional
|gem_tier                                = 13
|skill_id                                = AncestralCryPlayer
|additional_skill_ids                    = AncestralCryShockwavePlayer, AncestralCryProjectilePlayer
|gem_description                         = Perform a Warcry using Glory gained by Igniting enemies to turn you into an embodiment of Kaom. While embodying Kaom, you Trigger Volcanic Steps while travelling, Melee Strikes and Slams are Ancestrally Boosted, and your Melee Strikes Trigger Volcanic Eruption.
|active_skill_name                       = Ancestral Cry
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Unarmed, Warstaff, Claw, Dagger, Spear, Flail, Talisman
|equipment_requirement                   = Any Melee Martial Weapon or Unarmed
|cast_time                               = 0.8
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(1-20)% increased Warcry duration per Endurance Charge consumed
|quality_type1_stat1_id                  = ancestral_cry_duration_+%_final_per_removable_endurance_charge
|quality_type1_stat1_value               = 1000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 8
|static_stat1_id                         = ancestral_cry_empowered_attacks_strike_X_additional_enemies
|static_stat1_value                      = 2
|static_stat2_id                         = base_deal_no_damage
|static_stat2_value                      = 1
|static_stat3_id                         = can_perform_skill_while_moving
|static_stat3_value                      = 1
|static_stat4_id                         = cannot_cancel_skill_before_contact_point
|static_stat4_value                      = 1
|static_stat5_id                         = movement_speed_+%_final_while_performing_action
|static_stat5_value                      = -70
|static_stat6_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat6_value                      = 160
|static_stat7_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat7_value                      = 50
|static_stat8_id                         = skill_empower_limitation_specifier_for_stat_description
|static_stat8_value                      = 1
|static_stat9_id                         = skill_specific_stat_description_mode
|static_stat9_value                      = 1
|static_stat10_id                        = warcry_count_power_from_enemies
|static_stat10_value                     = 1
|static_stat11_id                        = active_skill_generates_mp_%_glory_per_ignite
|static_stat11_value                     = 100
|static_stat12_id                        = active_skill_requires_X_glory
|static_stat12_value                     = 100
|static_stat13_id                        = active_skill_base_area_of_effect_radius
|static_stat13_value                     = 40
|static_stat14_id                        = warcries_knock_back_enemies
|static_stat14_value                     = 1
|static_stat15_id                        = base_skill_effect_duration
|static_stat15_value                     = 8000
|static_stat16_id                        = ancestral_cry_duration_+%_final_per_removable_endurance_charge
|static_stat16_value                     = 50
|static_stat17_id                        = ancestral_cry_non_skill_physical_to_fire_convert_%
|static_stat17_value                     = 100
|static_stat18_id                        = ancestral_cry_triggers_shockwave_every_X_units_travelled
|static_stat18_value                     = 12
|stat_text                               = Generates 100% of Monster Power as Glory for
this Skill on Igniting an enemy
Requires 100 Glory to use
Warcry radius is 4 metres
Knocks back and interrupts enemies in a smaller area
Warcry duration is 8 seconds
Consumes all Endurance Charges to increase Warcry duration by 50% per charge
Converts 100% of Physical Damage to Fire damage with Boosted Attacks
Trigger Volcanic Steps every 1.2 metres travelled
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_cost_amounts                     = 10
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 9
|level2_cost_amounts                     = 11
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 14
|level3_cost_amounts                     = 12
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 21
|level4_cost_amounts                     = 14
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 28
|level5_cost_amounts                     = 15
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 35
|level6_cost_amounts                     = 17
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 41
|level7_cost_amounts                     = 18
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 48
|level8_cost_amounts                     = 20
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 57
|level9_cost_amounts                     = 22
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 65
|level10_cost_amounts                    = 23
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 74
|level11_cost_amounts                    = 25
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 82
|level12_cost_amounts                    = 27
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 92
|level13_cost_amounts                    = 29
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 103
|level14_cost_amounts                    = 31
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 113
|level15_cost_amounts                    = 33
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 116
|level16_cost_amounts                    = 35
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 126
|level17_cost_amounts                    = 37
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 137
|level18_cost_amounts                    = 39
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 147
|level19_cost_amounts                    = 41
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 157
|level20_cost_amounts                    = 44
|release_version                         = 0.3.0
}}

Ancestral Cry is a warcry skill.

## Skill functions and interactions
## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Fire Attunement
|t1_2 = Magnified Area I
|t1_3 = Prolonged Duration I
|t2_1 = Delayed Gratification
|t2_2 = Elemental Armament II
|t2_3 = Heightened Charges
|t3_1 = Immolate
|t3_2 = Prolonged Duration II
|t4_1 = Fire Exposure
|t4_2 = Nova Projectiles II
|t5_1 = Brambleslam
|t5_2 = Close Combat II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Ancestral Cry: Volcanic Eruption now deals 165-211% of Attack Damage (previously 82-105%) at Gem levels 13-20. Now triggers Volcanic Steps every 1.2 metres travelled (previously on footstep).
* Ancestral Cry is no longer mistakenly supportable by cooldown supports.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
