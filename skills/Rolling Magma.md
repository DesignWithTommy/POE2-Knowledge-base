# Rolling Magma
source: https://www.poe2wiki.net/wiki/Rolling_Magma
last_edit: 2026-12-09T13:40:51Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Detonator skill gems, Fire skill gems, Item tables without results, Pages with broken item links, Projectile skill gems, Shapeshift skill gems, Wyvern skill gems

{{Item
|rarity_id                               = normal
|name                                    = Rolling Magma
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = up_to_level_2_gem, up_to_level_8_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemRollingMagma
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|intelligence_percent                    = 50
|gem_tags                                = Attack, Shapeshift, Wyvern, AoE, Projectile, Fire, Detonator
|gem_tier                                = 3
|skill_id                                = RollingMagmaPlayer
|gem_description                         = Shapeshift into a Wyvern and lob a ball of magma that deals area damage as it hits the ground. The skill Chains, bouncing forward to deal damage multiple times. Impacts on Molten Fissures or Volcanos will activate them as though they were Slammed.
|active_skill_name                       = Rolling Magma
|item_class_id_restriction               = Talisman
|equipment_requirement                   = Talisman
|cast_time                               = 0.7
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.5-10)% more Damage with Hits for each time this Skill has Chained
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = active_skill_damage_+%_final_per_time_chained
|quality_type1_stat1_value               = 500
|static_attack_speed_multiplier          = 85
|static_stat1_id                         = base_is_projectile
|static_stat1_value                      = 1
|static_stat2_id                         = can_perform_skill_while_moving
|static_stat2_value                      = 1
|static_stat3_id                         = disable_quadruped_head_control
|static_stat3_value                      = 1
|static_stat4_id                         = display_projectiles_chain_when_impacting_ground
|static_stat4_value                      = 1
|static_stat5_id                         = extra_distance_from_target_when_feral_invocated
|static_stat5_value                      = 40
|static_stat6_id                         = is_area_damage
|static_stat6_value                      = 1
|static_stat7_id                         = magma_orb_base_bounce_range
|static_stat7_value                      = 10
|static_stat8_id                         = magma_orb_base_projectile_range
|static_stat8_value                      = 25
|static_stat9_id                         = magma_orb_impact_distance_%
|static_stat9_value                      = 40
|static_stat10_id                        = magma_orb_minimum_action_distance
|static_stat10_value                     = 25
|static_stat11_id                        = magma_orb_target_distance_absolute_maximum
|static_stat11_value                     = 50
|static_stat12_id                        = magma_orb_target_distance_absolute_minimum
|static_stat12_value                     = 8
|static_stat13_id                        = movement_speed_+%_final_while_performing_action
|static_stat13_value                     = -70
|static_stat14_id                        = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat14_value                     = 160
|static_stat15_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat15_value                     = 50
|static_stat16_id                        = projectile_uses_contact_direction
|static_stat16_value                     = 1
|static_stat17_id                        = projectile_uses_contact_position
|static_stat17_value                     = 1
|static_stat18_id                        = active_skill_base_physical_damage_%_to_convert_to_fire
|static_stat18_value                     = 100
|static_stat19_id                        = active_skill_ignite_chance_+%_final
|static_stat19_value                     = 100
|static_stat20_id                        = active_skill_ignite_effect_+%_final
|static_stat20_value                     = 100
|stat_text                               = Converts 100% of Physical damage to Fire damage
Chains (3-5) times
Inflicts 100% more Flammability Magnitude
100% more Ignite Magnitude
Impact radius is (1.4-1.8) metres
|level1                                  = 1
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 8
|level1_damage_multiplier                = 70
|level1_stat_text                        = Chains 3 times
Impact radius is 1.4 metres
|level1_stat1_id                         = number_of_chains
|level1_stat1_value                      = 3
|level1_stat2_id                         = active_skill_base_area_of_effect_radius
|level1_stat2_value                      = 14
|level2                                  = 2
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 9
|level2_damage_multiplier                = 77
|level2_stat_text                        = Chains 3 times
Impact radius is 1.4 metres
|level2_stat1_id                         = number_of_chains
|level2_stat1_value                      = 3
|level2_stat2_id                         = active_skill_base_area_of_effect_radius
|level2_stat2_value                      = 14
|level3                                  = 3
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 11
|level3_damage_multiplier                = 85
|level3_stat_text                        = Chains 3 times
Impact radius is 1.4 metres
|level3_stat1_id                         = number_of_chains
|level3_stat1_value                      = 3
|level3_stat2_id                         = active_skill_base_area_of_effect_radius
|level3_stat2_value                      = 14
|level4                                  = 4
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 13
|level4_damage_multiplier                = 92
|level4_stat_text                        = Chains 3 times
Impact radius is 1.4 metres
|level4_stat1_id                         = number_of_chains
|level4_stat1_value                      = 3
|level4_stat2_id                         = active_skill_base_area_of_effect_radius
|level4_stat2_value                      = 14
|level5                                  = 5
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 15
|level5_damage_multiplier                = 100
|level5_stat_text                        = Chains 3 times
Impact radius is 1.5 metres
|level5_stat1_id                         = number_of_chains
|level5_stat1_value                      = 3
|level5_stat2_id                         = active_skill_base_area_of_effect_radius
|level5_stat2_value                      = 15
|level6                                  = 6
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 17
|level6_damage_multiplier                = 107
|level6_stat_text                        = Chains 3 times
Impact radius is 1.5 metres
|level6_stat1_id                         = number_of_chains
|level6_stat1_value                      = 3
|level6_stat2_id                         = active_skill_base_area_of_effect_radius
|level6_stat2_value                      = 15
|level7                                  = 7
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 19
|level7_damage_multiplier                = 115
|level7_stat_text                        = Chains 3 times
Impact radius is 1.5 metres
|level7_stat1_id                         = number_of_chains
|level7_stat1_value                      = 3
|level7_stat2_id                         = active_skill_base_area_of_effect_radius
|level7_stat2_value                      = 15
|level8                                  = 8
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 22
|level8_damage_multiplier                = 122
|level8_stat_text                        = Chains 3 times
Impact radius is 1.5 metres
|level8_stat1_id                         = number_of_chains
|level8_stat1_value                      = 3
|level8_stat2_id                         = active_skill_base_area_of_effect_radius
|level8_stat2_value                      = 15
|level9                                  = 9
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 25
|level9_damage_multiplier                = 128
|level9_stat_text                        = Chains 3 times
Impact radius is 1.5 metres
|level9_stat1_id                         = number_of_chains
|level9_stat1_value                      = 3
|level9_stat2_id                         = active_skill_base_area_of_effect_radius
|level9_stat2_value                      = 15
|level10                                 = 10
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 28
|level10_damage_multiplier               = 134
|level10_stat_text                       = Chains 4 times
Impact radius is 1.6 metres
|level10_stat1_id                        = number_of_chains
|level10_stat1_value                     = 4
|level10_stat2_id                        = active_skill_base_area_of_effect_radius
|level10_stat2_value                     = 16
|level11                                 = 11
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 32
|level11_damage_multiplier               = 141
|level11_stat_text                       = Chains 4 times
Impact radius is 1.6 metres
|level11_stat1_id                        = number_of_chains
|level11_stat1_value                     = 4
|level11_stat2_id                        = active_skill_base_area_of_effect_radius
|level11_stat2_value                     = 16
|level12                                 = 12
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 36
|level12_damage_multiplier               = 148
|level12_stat_text                       = Chains 4 times
Impact radius is 1.6 metres
|level12_stat1_id                        = number_of_chains
|level12_stat1_value                     = 4
|level12_stat2_id                        = active_skill_base_area_of_effect_radius
|level12_stat2_value                     = 16
|level13                                 = 13
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 40
|level13_damage_multiplier               = 155
|level13_stat_text                       = Chains 4 times
Impact radius is 1.6 metres
|level13_stat1_id                        = number_of_chains
|level13_stat1_value                     = 4
|level13_stat2_id                        = active_skill_base_area_of_effect_radius
|level13_stat2_value                     = 16
|level14                                 = 14
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 45
|level14_damage_multiplier               = 163
|level14_stat_text                       = Chains 4 times
Impact radius is 1.6 metres
|level14_stat1_id                        = number_of_chains
|level14_stat1_value                     = 4
|level14_stat2_id                        = active_skill_base_area_of_effect_radius
|level14_stat2_value                     = 16
|level15                                 = 15
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 50
|level15_damage_multiplier               = 171
|level15_stat_text                       = Chains 4 times
Impact radius is 1.7 metres
|level15_stat1_id                        = number_of_chains
|level15_stat1_value                     = 4
|level15_stat2_id                        = active_skill_base_area_of_effect_radius
|level15_stat2_value                     = 17
|level16                                 = 16
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 55
|level16_damage_multiplier               = 180
|level16_stat_text                       = Chains 4 times
Impact radius is 1.7 metres
|level16_stat1_id                        = number_of_chains
|level16_stat1_value                     = 4
|level16_stat2_id                        = active_skill_base_area_of_effect_radius
|level16_stat2_value                     = 17
|level17                                 = 17
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 61
|level17_damage_multiplier               = 189
|level17_stat_text                       = Chains 4 times
Impact radius is 1.7 metres
|level17_stat1_id                        = number_of_chains
|level17_stat1_value                     = 4
|level17_stat2_id                        = active_skill_base_area_of_effect_radius
|level17_stat2_value                     = 17
|level18                                 = 18
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 68
|level18_damage_multiplier               = 198
|level18_stat_text                       = Chains 4 times
Impact radius is 1.7 metres
|level18_stat1_id                        = number_of_chains
|level18_stat1_value                     = 4
|level18_stat2_id                        = active_skill_base_area_of_effect_radius
|level18_stat2_value                     = 17
|level19                                 = 19
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 75
|level19_damage_multiplier               = 208
|level19_stat_text                       = Chains 4 times
Impact radius is 1.7 metres
|level19_stat1_id                        = number_of_chains
|level19_stat1_value                     = 4
|level19_stat2_id                        = active_skill_base_area_of_effect_radius
|level19_stat2_value                     = 17
|level20                                 = 20
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 83
|level20_damage_multiplier               = 218
|level20_stat_text                       = Chains 5 times
Impact radius is 1.8 metres
|level20_stat1_id                        = number_of_chains
|level20_stat1_value                     = 5
|level20_stat2_id                        = active_skill_base_area_of_effect_radius
|level20_stat2_value                     = 18
|release_version                         = 0.4.0
}}

Rolling Magma is a wyvern skill. The user fires a magma ball projectile at the target ground, dealing fire damage in an area around it on impact. The projectile chains to bounce further along its trajectory and deal damage again with each bounce. The projectile will also trigger molten fissures and Volcanoes as if it were a slam.

## Skill functions and interactions
## Gem level progression
{{Skill progression
|c1_abbr              = Chains
  |c1_header          = Chains x times
  |c1_pattern_extract = Chains (%d+) times
  |c1_pattern_value   = %d
|c2_abbr              = Impact
Radius
  |c2_header          = Impact radius is x metres
  |c2_pattern_extract = Impact radius is (%d+%.*%d+) metres
  |c2_pattern_value   = %s
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Multishot I
|t1_3 = Projectile Deceleration I
|t2_1 = Chain II
|t2_2 = Elemental Armament II
|t2_3 = Multishot II
|t3_1 = Immolate
|t3_2 = Magnified Area II
|t3_3 = Projectile Deceleration II
|t4_1 = Blazing Critical
|t4_2 = Fire Exposure
|t4_3 = Rapid Attacks II
|t5_1 = Chain III
|t5_2 = Fire Penetration II
|t5_3 = Ignite III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has 100% base attack speed (previously 80%).
* Now has 50% movement speed penalty during use (previously 70%).
}}
{{Version history table row|0.5.0|
* Now Chains 3 times at Gem level 1 (previously 2), scaling up to Chain 5 times at Gem level 20 (previously 4).
}}
{{Version history table row|0.4.0c|
* Rolling Magma now deals 70-218% of attack damage (previously 65-189%).
* Rolling Magma's now scales number of chains every 8 levels (previously every 10).
* We have more substantial improvements we would like to make to Rolling Magma in the future.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
