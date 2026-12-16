# Spear Throw
source: https://www.poe2wiki.net/wiki/Spear_Throw
last_edit: 2026-11-09T00:42:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Item granted skills, Pages with broken item links, Projectile skill gems, Repeatable skill gems

{{Item
|rarity_id                               = normal
|name                                    = Spear Throw
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemPlayerDefaultSpearThrow
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, AoE, Projectile, Repeatable
|gem_tier                                = 0
|skill_id                                = SpearThrowPlayer
|gem_description                         = Hurl your Spear with force. Consumes a Frenzy Charge if you have one to cause the Spear to explode at the end of its flight.
|active_skill_name                       = Spear Throw
|item_class_id_restriction               = Spear
|equipment_requirement                   = Spear
|cast_time                               = 1.0
|static_attack_speed_multiplier          = 70
|static_stat1_id                         = base_is_projectile
|static_stat1_value                      = 1
|static_stat2_id                         = can_perform_skill_while_moving
|static_stat2_value                      = 1
|static_stat3_id                         = check_for_targets_between_initiator_and_projectile_source
|static_stat3_value                      = 1
|static_stat4_id                         = has_modular_projectiles_enabled
|static_stat4_value                      = 1
|static_stat5_id                         = main_hand_weapon_range_+
|static_stat5_value                      = 105
|static_stat6_id                         = movement_speed_+%_final_while_performing_action
|static_stat6_value                      = -70
|static_stat7_id                         = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat7_value                      = 160
|static_stat8_id                         = movement_speed_while_performing_action_locked_duration_%
|static_stat8_value                      = 50
|static_stat9_id                         = projectile_uses_contact_direction
|static_stat9_value                      = 1
|static_stat10_id                        = projectile_uses_contact_position
|static_stat10_value                     = 1
|stat_text                               = {{c|gem|Explosion}}
{{c|gemproperty|Attack Damage:}} {{c|value|(232–724)% of base}}
Explosion radius is 2 metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_damage_multiplier                = 125
|level2                                  = True
|level2_level_requirement                = 3
|level2_damage_multiplier                = 138
|level3                                  = True
|level3_level_requirement                = 6
|level3_damage_multiplier                = 151
|level4                                  = True
|level4_level_requirement                = 10
|level4_damage_multiplier                = 165
|level5                                  = True
|level5_level_requirement                = 14
|level5_damage_multiplier                = 178
|level6                                  = True
|level6_level_requirement                = 18
|level6_damage_multiplier                = 191
|level7                                  = True
|level7_level_requirement                = 22
|level7_damage_multiplier                = 205
|level8                                  = True
|level8_level_requirement                = 26
|level8_damage_multiplier                = 217
|level9                                  = True
|level9_level_requirement                = 31
|level9_damage_multiplier                = 228
|level10                                 = True
|level10_level_requirement               = 36
|level10_damage_multiplier               = 239
|level11                                 = True
|level11_level_requirement               = 41
|level11_damage_multiplier               = 251
|level12                                 = True
|level12_level_requirement               = 46
|level12_damage_multiplier               = 264
|level13                                 = True
|level13_level_requirement               = 52
|level13_damage_multiplier               = 277
|level14                                 = True
|level14_level_requirement               = 58
|level14_damage_multiplier               = 291
|level15                                 = True
|level15_level_requirement               = 64
|level15_damage_multiplier               = 305
|level16                                 = True
|level16_level_requirement               = 66
|level16_damage_multiplier               = 321
|level17                                 = True
|level17_level_requirement               = 72
|level17_damage_multiplier               = 337
|level18                                 = True
|level18_level_requirement               = 78
|level18_damage_multiplier               = 354
|level19                                 = True
|level19_level_requirement               = 84
|level19_damage_multiplier               = 371
|level20                                 = True
|level20_level_requirement               = 90
|level20_damage_multiplier               = 390
|inventory_icon                          = Item
|drop_enabled                            = false
|drop_text                               = Granted by spears.
|release_version                         = 0.2.0
}}

Spear Throw is a projectile attack skill granted by spears that causes the user to throw their spear horizontally in the target direction. If you have a frenzy charge, it will be consumed to cause the projectile explode at the end of its flight, dealing damage in an area around it.

## Skill functions and interactions
"End of flight" refers to when the projectile would despawn upon reaching maximum distance or hitting an enemy while not having any other projectile modifiers that would cause it to continue, such as pierce.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Multishot I
|t1_2 = Perpetual Charge
|t1_3 = Rapid Attacks I
|t2_1 = Armour Break I
|t2_2 = Bounty I
|t2_3 = Multishot II
|t3_1 = Caltrops
|t3_2 = Gambleshot
|t3_3 = Salvo
|t4_1 = Bounty II
|t4_2 = Culling Strike I
|t4_3 = Nova Projectiles II
|t5_1 = Bleed III
|t5_2 = Culling Strike II
|t5_3 = Pierce III
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.1|
* Added "Barrageable" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0c|
* Spear Throw deals ~8% more Damage at all skill levels.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
