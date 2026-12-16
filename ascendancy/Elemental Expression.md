# Elemental Expression
source: https://www.poe2wiki.net/wiki/Elemental_Expression
last_edit: 2026-12-10T14:19:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Ascendancy active skills, Base items, Chaining skill gems, Cold skill gems, Fire skill gems, Lightning skill gems, Pages with broken item links, Projectile skill gems, Spell skill gems, Trigger skill gems

{{Item
|rarity_id                               = normal
|name                                    = Elemental Expression
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancyElementalExpression
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Spell, AoE, Projectile, Trigger, Lightning, Cold, Fire, Chaining
|gem_tier                                = 0
|skill_id                                = ElementalExpressionTriggeredPlayer
|gem_description                         = Create a fiery explosion, an arcing bolt of lightning, or an icy wave of projectiles. The chance for an explosion is proportional to your Strength, for a bolt proportional to your Dexterity, and for a wave proportional to your Intelligence.
|active_skill_name                       = Elemental Expression
|cast_time                               = 0.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% increased Cooldown Recovery Rate
|quality_type1_stat1_id                  = base_cooldown_speed_+%
|quality_type1_stat1_value               = 1000
|static_stored_uses                      = 1
|static_cooldown                         = 0.25
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = chance_to_be_trigger_elemental_expression_%
|static_stat1_value                      = 100
|stat_text                               = Triggers Fiery Explosion, Arcing Bolt, or Icy Wave on Melee Critical Hit

{{c|gem|Fiery Explosion}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|7.00%}}
Deals (5–152) to (8–228) Fire Damage

{{c|gem|Icy Wave}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|12.00%}}
Pierces all Targets
Fires 3 Projectiles
Deals (4–125) to (7–187) Cold Damage

{{c|gem|Arcing Bolt}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|9.00%}}
Chains 7 Times
Deals (2–53) to (11–298) Lightning Damage
|level1                                  = True
|level1_level_requirement                = 0
|level1_cost_amounts                     = 3
|level2                                  = True
|level2_level_requirement                = 3
|level2_cost_amounts                     = 4
|level3                                  = True
|level3_level_requirement                = 6
|level3_cost_amounts                     = 5
|level4                                  = True
|level4_level_requirement                = 10
|level4_cost_amounts                     = 6
|level5                                  = True
|level5_level_requirement                = 14
|level5_cost_amounts                     = 7
|level6                                  = True
|level6_level_requirement                = 18
|level6_cost_amounts                     = 8
|level7                                  = True
|level7_level_requirement                = 22
|level7_cost_amounts                     = 9
|level8                                  = True
|level8_level_requirement                = 26
|level8_cost_amounts                     = 10
|level9                                  = True
|level9_level_requirement                = 31
|level9_cost_amounts                     = 12
|level10                                 = True
|level10_level_requirement               = 36
|level10_cost_amounts                    = 13
|level11                                 = True
|level11_level_requirement               = 41
|level11_cost_amounts                    = 15
|level12                                 = True
|level12_level_requirement               = 46
|level12_cost_amounts                    = 17
|level13                                 = True
|level13_level_requirement               = 52
|level13_cost_amounts                    = 19
|level14                                 = True
|level14_level_requirement               = 58
|level14_cost_amounts                    = 21
|level15                                 = True
|level15_level_requirement               = 64
|level15_cost_amounts                    = 23
|level16                                 = True
|level16_level_requirement               = 66
|level16_cost_amounts                    = 26
|level17                                 = True
|level17_level_requirement               = 72
|level17_cost_amounts                    = 29
|level18                                 = True
|level18_level_requirement               = 78
|level18_cost_amounts                    = 32
|level19                                 = True
|level19_level_requirement               = 84
|level19_cost_amounts                    = 36
|level20                                 = True
|level20_level_requirement               = 90
|level20_cost_amounts                    = 39
|inventory_icon                          = Ascendancy
|drop_enabled                            = false
|drop_text                               = Granted by the Invoker ascendancy notable ...and Scatter Them to the Winds.
|release_version                         = 0.1.0
}}

Elemental Expression is an attack skill granted by the Invoker ascendancy notable ...and Scatter Them to the Winds. This skill triggers when the user lands a critical hit with a melee attack. When triggered, one of three elemental effect goes off, the odds of each effect depending on the user's attributes.

## Skill functions and interactions
Not all the gem tags on this skill will apply to all three effects. Each of the effects use the following gem tags:
* Fiery Explosion: Fire, AoE, Attack
* Icy Wave: Cold, Projectile, Attack
* Arcing Bolt: Lightning, Chaining, Attack

This skill functions very similarly to Path of Exile 1's Wild Strike.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Controlled Destruction
|t1_2 = Efficiency I
|t1_3 = Multishot I
|t2_1 = Bounty I
|t2_2 = Multishot II
|t2_3 = Rising Tempest
|t3_1 = Cooldown Recovery I
|t3_2 = Elemental Focus
|t3_3 = Gambleshot
|t4_1 = Bounty II
|t4_2 = Cooldown Recovery II
|t5_1 = Blind II
|t5_2 = Fire Mastery
|t5_3 = Retreat III
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Elemental Expression Skill granted by the ...and Scatter Them to the Winds Ascendancy Passive Skill is now an attack. The Fiery Explosion converts 100% of Physical damage to Fire damage and deals 95–296% base damage at levels 1-20. The Arcing Bolt converts 100% of Physical damage to Lightning damage and deals 85–265% base damage at levels 1-20. The Icy Wave converts 100% of Physical damage to Cold damage and deals 75–234% base damage at levels 1-20.
}}
{{Version history table row|0.3.0|
* The Elemental Expression Skill granted by the ...and Scatter Them to the Winds Notable Passive Skill now deals 8-244 to 12-366 Fire Damage with the Fiery Explosion at Gem levels 1-20 (previously 5-152 to 8-228), 7-200 to 10-300 Cold Damage with the Icy Wave (previously 4-125 to 7-187), and 3-84 to 16-477 Lightning Damage with the Arcing Bolt (previously 2-53 to 11-298).
* The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. Generally speaking, spells that do not have damage number changes called out below will have near-identical base damage at low levels, roughly 5% more damage at gem level 20, and roughly 20% more damage at gem level 30.
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The Elemental Expression Skill, granted by the ...and Scatter Them to the Winds Ascendancy Passive Skill, now deals 40% more Damage at all Gem levels.
}}
{{Version history table row|0.1.0e|
* Fixed a bug where the Elemental Expression skill from the Invoker Ascendancy Class had an incorrect hitbox.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
