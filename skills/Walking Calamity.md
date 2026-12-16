# Walking Calamity
source: https://www.poe2wiki.net/wiki/Walking_Calamity
last_edit: 2026-09-20T04:45:20Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Bear skill gems, Buff skill gems, Conditional skill gems, Duration skill gems, Fire skill gems, Item tables without results, Shapeshift skill gems, Trigger skill gems

{{Item
|rarity_id                               = normal
|name                                    = Walking Calamity
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemWalkingCalamity
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|intelligence_percent                    = 50
|gem_tags                                = Attack, Shapeshift, Buff, Bear, AoE, Trigger, Fire, Duration, Conditional
|gem_tier                                = 13
|skill_id                                = WalkingCalamityPlayer
|additional_skill_ids                    = WalkingCalamityMeteorPlayer
|gem_description                         = Build Glory by gaining Rage while already at maximum Rage. When you have maximum Glory, roar to the heavens to bring them down upon your enemies. For the duration of the Skill, meteors rain down around you and you Gain Fire damage and Rage regeneration. This Skill's effects are suppressed if you leave Bear form, but will resume if you return to Bear form before the duration expires.
|active_skill_name                       = Walking Calamity
|item_class_id_restriction               = Talisman
|equipment_requirement                   = Talisman
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Buff grants +(0.5-10)% of damage Gained as Fire damage
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = walking_calamity_non_skill_base_all_damage_%_to_gain_as_fire
|quality_type1_stat1_value               = 500
|static_damage_multiplier                = 0
|static_attack_speed_multiplier          = 70
|static_duration                         = 10
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat2_value                      = 1
|static_stat3_id                         = disable_quadruped_head_movement_when_turning
|static_stat3_value                      = 1
|static_stat4_id                         = walking_calamity_ignore_first_x_enemies_for_frequency_increase
|static_stat4_value                      = 1
|static_stat5_id                         = active_skill_requires_X_glory
|static_stat5_value                      = 50
|static_stat6_id                         = bear_skills_additional_base_attack_time_when_performing_from_default_stance
|static_stat6_value                      = 300
|static_stat7_id                         = walking_calamity_spawn_meteor_every_ms
|static_stat7_value                      = 150
|static_stat8_id                         = walking_calamity_large_meteor_every
|static_stat8_value                      = 15
|static_stat9_id                         = active_skill_base_area_of_effect_radius
|static_stat9_value                      = 80
|static_stat10_id                        = walking_calamity_meteor_frequency_+%_per_enemy_in_walking_calamity_radius
|static_stat10_value                     = 50
|static_stat11_id                        = walking_calamity_meteor_frequency_+%_cap
|static_stat11_value                     = 200
|static_stat12_id                        = walking_calamity_large_meteor_same_target_prevention_duration_ms
|static_stat12_value                     = 2000
|static_stat13_id                        = base_skill_effect_duration
|static_stat13_value                     = 10000
|static_stat14_id                        = walking_calamity_base_rage_regeneration_per_minute
|static_stat14_value                     = 300
|static_stat15_id                        = walking_calamity_non_skill_base_all_damage_%_to_gain_as_fire
|static_stat15_value                     = 30
|stat_text                               = Requires 50 Glory to use
+0.3 seconds to base attack time if not standing
Trigger a Meteor every 0.15 seconds
A large Meteor falls every 15 Meteors
Meteors fall in 8 metre radius
Meteors Trigger 50% more frequently for each
additional enemy in radius, up to 200%
Large meteors can target a single enemy only
once every 2 seconds
Buff duration is 10 seconds
Buff grants 5 Rage regenerated per second
Buff grants 30% of damage Gained as Fire damage
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 24
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 28
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 32
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 37
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 41
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 46
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 52
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 58
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 64
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 70
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 78
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 85
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 93
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 102
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 111
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 120
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 131
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 142
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 153
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 166
|release_version                         = 0.4.0
}}

Walking Calamity is a bear skill. After generating enough Glory by gaining rage while at maximum rage, activating this skill will grant a buff that grants extra fire damage and rage regeneration, and also cause fiery meteors to fall down on nearby enemies. This skill's effects are only active while shapeshifted into a bear.

## Skill functions and interactions
While Walking Calamity is active, it will visually cause Bear form's paws to be covered in fire.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Hourglass
|t1_2 = Magnified Area I
|t1_3 = Prolonged Duration I
|t2_1 = Elemental Armament II
|t2_2 = Fiery Death
|t2_3 = Fire Penetration I
|t3_1 = Ignite II
|t3_2 = Magnified Area II
|t3_3 = Prolonged Duration II
|t4_1 = Fire Exposure
|t4_2 = Rageforged I
|t4_3 = Searing Flame II
|t5_1 = Fire Penetration II
|t5_2 = Ignite III
|t5_3 = Rageforged II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0c|
* Large meteors from Walking Calamity will now prioritize targeting bosses if possible.
* Reduced the number of meteors that fall during Walking Calamity when a low amount of enemies are nearby and increased the number of meteors per nearby enemy by 50%.
* Walking Calamity's quality now provides a Buff that grants 10% of damage gained as Fire damage.
* Walking Calamity's quality no longer provides a Large Meteor falls every -2 Meteors.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
