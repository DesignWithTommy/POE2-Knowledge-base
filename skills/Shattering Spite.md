# Shattering Spite
source: https://www.poe2wiki.net/wiki/Shattering_Spite
last_edit: 2026-12-11T18:42:53Z
categories: AoE skill gems, Attack skill gems, Base items, Fire skill gems, Item granted skills, Item tables without results, Lightning skill gems, Pages with broken item links, Physical skill gems

{{Item
|rarity_id                               = normal
|name                                    = Shattering Spite
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemShatteringSpite
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, AoE, Physical, Lightning, Fire
|gem_tier                                = 0
|skill_id                                = ShatteringSpitePlayer
|gem_description                         = Stamp your spear, destroying all Bloodstone Lances on each enemy in your Presence to cause a damaging explosion around that enemy. Each explosion gains new benefits when reaching higher thresholds of Bloodstone Lances removed from an enemy, causing them to deal more damage, have increased area of effect, and Leech Life from enemies caught in the blast.
|active_skill_name                       = Shattering Spite
|item_class_id_restriction               = Spear
|equipment_requirement                   = Spear
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Explosion radius is (0.01-0.2) metres
|quality_type1_breakpoints               = 10.0
|quality_type1_stat1_id                  = active_skill_base_area_of_effect_radius
|quality_type1_stat1_value               = 100
|static_cost_amounts                     = 0
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_base_physical_damage_%_to_convert_to_fire
|static_stat1_value                      = 40
|static_stat2_id                         = active_skill_base_physical_damage_%_to_convert_to_lightning
|static_stat2_value                      = 40
|static_stat3_id                         = total_attack_time_+_ms
|static_stat3_value                      = 350
|static_stat4_id                         = active_skill_damaging_ailment_effect_+%_final
|static_stat4_value                      = -50
|static_stat5_id                         = cannot_inflict_bloodstone_lance
|static_stat5_value                      = 1
|static_stat6_id                         = life_leech_also_recovers_based_on_elemental_damage_types
|static_stat6_value                      = 1
|static_stat7_id                         = active_skill_base_area_of_effect_radius
|static_stat7_value                      = 15
|static_stat8_id                         = damage_per_bloodstone_lance_+%_final
|static_stat8_value                      = 20
|static_stat9_id                         = shattering_spite_area_+%_per_lance_with_at_least_5_lances
|static_stat9_value                      = 5
|static_stat10_id                        = shattering_spite_life_leech_%_with_10_lances
|static_stat10_value                     = 10
|static_stat11_id                        = shattering_spite_%_of_presence_radius
|static_stat11_value                     = 200
|stat_text                               = Converts 40% of Physical damage to Fire damage
Converts 40% of Physical damage to Lightning damage
+0.35 seconds to Total Attack Time
50% less Magnitude of Damaging Ailments inflicted
Cannot inflict Bloodstone Lances
Life Leech recovers based on this Skill's Elemental damage as well as Physical damage
Explosion radius is 1.5 metres
Explosions deal 20% more Damage per Bloodstone Lance
Explosions with at least 5 Bloodstone Lances have 5% increased Area of Effect per Bloodstone Lance
Leech 10% of Physical Attack Damage as Life from Explosions with at least 10 Bloodstone Lances
Bloodstone Lances are shattered based on 200% of your Presence area
|level1                                  = 1
|level1_level_requirement                = 0
|level1_damage_multiplier                = 125
|level2                                  = 2
|level2_level_requirement                = 3
|level2_damage_multiplier                = 138
|level3                                  = 3
|level3_level_requirement                = 6
|level3_damage_multiplier                = 151
|level4                                  = 4
|level4_level_requirement                = 10
|level4_damage_multiplier                = 165
|level5                                  = 5
|level5_level_requirement                = 14
|level5_damage_multiplier                = 179
|level6                                  = 6
|level6_level_requirement                = 18
|level6_damage_multiplier                = 193
|level7                                  = 7
|level7_level_requirement                = 22
|level7_damage_multiplier                = 208
|level8                                  = 8
|level8_level_requirement                = 26
|level8_damage_multiplier                = 221
|level9                                  = 9
|level9_level_requirement                = 31
|level9_damage_multiplier                = 234
|level10                                 = 10
|level10_level_requirement               = 36
|level10_damage_multiplier               = 247
|level11                                 = 11
|level11_level_requirement               = 41
|level11_damage_multiplier               = 261
|level12                                 = 12
|level12_level_requirement               = 46
|level12_damage_multiplier               = 277
|level13                                 = 13
|level13_level_requirement               = 52
|level13_damage_multiplier               = 294
|level14                                 = 14
|level14_level_requirement               = 58
|level14_damage_multiplier               = 312
|level15                                 = 15
|level15_level_requirement               = 64
|level15_damage_multiplier               = 331
|level16                                 = 16
|level16_level_requirement               = 66
|level16_damage_multiplier               = 352
|level17                                 = 17
|level17_level_requirement               = 72
|level17_damage_multiplier               = 374
|level18                                 = 18
|level18_level_requirement               = 78
|level18_damage_multiplier               = 398
|level19                                 = 19
|level19_level_requirement               = 84
|level19_damage_multiplier               = 424
|level20                                 = 20
|level20_level_requirement               = 90
|level20_damage_multiplier               = 453
|inventory_icon                          = Item
|drop_enabled                            = false
|drop_text                               = Granted as an inherent weapon skill from an Atziri's Contempt.
|release_version                         = 0.4.0
}}

Shattering Spite is a attack skill exclusively granted by Atziri's Contempt.

## Skill functions and interactions
Using other spear attacks while wielding Atziri's Contempt will inflict Bloodstone Lances on enemies, up to 30. Using Shattering Spite will cause explosions on enemies with Bloodstone Lances in range equivalent to twice your presence area. The explosions deal more damage per Bloodstone Lance and gain additional effects (scaling AoE and life leech) if the monster is affected by at least 5 or 10 Lances respectively. Physical life leech with this skill also counts elemental damage dealt with this skill.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Elemental Armament I
|t1_2 = Execute I
|t1_3 = Magnified Area I
|t2_1 = Elemental Armament II
|t2_2 = Longshot I
|t2_3 = Pinpoint Critical
|t3_1 = Longshot II
|t3_2 = Magnified Area II
|t3_3 = Supercritical
|t4_1 = Execute II
|t4_2 = Inexorable Critical II
|t4_3 = Living Lightning II
|t5_1 = Culling Strike II
|t5_2 = Physical Mastery
|t5_3 = Stoicism II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
* Shattering Spite, granted by the Atziri's Contempt Unique Spear: Now has 0.45 seconds Added Attack Time (previously 0.35 seconds Total Attack Time).
}}
{{Version history table row|0.5.0|
* Now has 50% Less Magnitude of Damaging Ailments you Inflict. No longer has Life Leech from Explosions with at least 15 Bloodstone Lances is instant.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
