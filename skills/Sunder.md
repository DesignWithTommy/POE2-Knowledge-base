# Sunder
source: https://www.poe2wiki.net/wiki/Sunder
last_edit: 2026-12-09T22:22:40Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Duration skill gems, Item tables without results, Melee skill gems, Pages with broken item links, Payoff skill gems, Slam skill gems, Strength skill gems

- name: Sunder
- strength_percent: 100
- gem_tags: Attack, AoE, Melee, Slam, Duration, Payoff
- gem_tier: 9
- gem_description: Slam the ground, creating a roiling fissure that damages enemies in a sequence of areas in front of you. A number of enemies hit by the wave will release a shockwave, damaging other enemies. Hitting an enemy with Fully Broken Armour applies Sundered Armour, making it take additional increased Physical damage.
- active_skill_name: Sunder
- item_class_id_restriction: One Hand Mace, Two Hand Mace
- equipment_requirement: One Hand Mace, Two Hand Mace
- cast_time: 1.0
- static_cost_types: Mana
- quality_type1_stat_text: (2.5-50)% reduced Accuracy penalty based on distance
- static_attack_speed_multiplier: 40
- static_duration: 6
- stat_text: +0.2 metres to wave length for each wave in the Sequence
While Dual Wielding, both weapons hit with 30% less damage
Wave length is 0.9 metres
Wave causes Shockwaves from up to 7 Enemies in each Area
Inflicts Sundered Armour on hitting
Fully Armour Broken targets, causing 20% additional
increased Physical damage taken
Sundered Armour has 6 second duration, or until Fully Broken Armour is removed
- level1: True
- level1_level_requirement: 0
- level1_strength_requirement: 0
- level1_cost_amounts: 15
- level1_damage_multiplier: 160
- level2: True
- level2_level_requirement: 3
- level2_strength_requirement: 9
- level2_cost_amounts: 18
- level2_damage_multiplier: 176
- level3: True
- level3_level_requirement: 6
- level3_strength_requirement: 14
- level3_cost_amounts: 20
- level3_damage_multiplier: 195
- level4: True
- level4_level_requirement: 10
- level4_strength_requirement: 21
- level4_cost_amounts: 23
- level4_damage_multiplier: 214
- level5: True
- level5_level_requirement: 14
- level5_strength_requirement: 28
- level5_cost_amounts: 26
- level5_damage_multiplier: 232
- level6: True
- level6_level_requirement: 18
- level6_strength_requirement: 35
- level6_cost_amounts: 29
- level6_damage_multiplier: 251
- level7: True
- level7_level_requirement: 22
- level7_strength_requirement: 41
- level7_cost_amounts: 33
- level7_damage_multiplier: 271
- level8: True
- level8_level_requirement: 26
- level8_strength_requirement: 48
- level8_cost_amounts: 37
- level8_damage_multiplier: 291
- level9: True
- level9_level_requirement: 31
- level9_strength_requirement: 57
- level9_cost_amounts: 41
- level9_damage_multiplier: 309
- level10: True
- level10_level_requirement: 36
- level10_strength_requirement: 65
- level10_cost_amounts: 45
- level10_damage_multiplier: 329
- level11: True
- level11_level_requirement: 41
- level11_strength_requirement: 74
- level11_cost_amounts: 49
- level11_damage_multiplier: 350
- level12: True
- level12_level_requirement: 46
- level12_strength_requirement: 82
- level12_cost_amounts: 54
- level12_damage_multiplier: 373
- level13: True
- level13_level_requirement: 52
- level13_strength_requirement: 92
- level13_cost_amounts: 59
- level13_damage_multiplier: 398
- level14: True
- level14_level_requirement: 58
- level14_strength_requirement: 103
- level14_cost_amounts: 65
- level14_damage_multiplier: 426
- level15: True
- level15_level_requirement: 64
- level15_strength_requirement: 113
- level15_cost_amounts: 71
- level15_damage_multiplier: 456
- level16: True
- level16_level_requirement: 66
- level16_strength_requirement: 116
- level16_cost_amounts: 77
- level16_damage_multiplier: 489
- level17: True
- level17_level_requirement: 72
- level17_strength_requirement: 126
- level17_cost_amounts: 83
- level17_damage_multiplier: 524
- level18: True
- level18_level_requirement: 78
- level18_strength_requirement: 137
- level18_cost_amounts: 90
- level18_damage_multiplier: 564
- level19: True
- level19_level_requirement: 84
- level19_strength_requirement: 147
- level19_cost_amounts: 98
- level19_damage_multiplier: 606
- level20: True
- level20_level_requirement: 90
- level20_strength_requirement: 157
- level20_cost_amounts: 106
- level20_damage_multiplier: 653
- release_version: 0.1.0

Sunder is a mace slam skill. The user slams down and sends out a wave of fissures forward. The fissure deals damage to enemies and also creates a shockwave around each hit enemy that also damages nearby enemies. If it hits an enemy with Fully Broken Armour, it applies a debuff that increases physical damage taken.

## Skill functions and interactions
SunderedArmour
Sundered Armour: Sundered Armour is a debuff that causes the affected target to take an additional 25% increased physical damage, on top of the effects that already exist on Fully Broken Armour, for a total of 50% increased physical damage taken. It replaces the Fully Broken Armour debuff when applied and interacts with other effects as if it was Fully Broken Armour. Sundered Armour prevents Armour from being broken any further and refresh the duration of Fully Broken Armour on targets when applied, and inherit the duration of that Fully Broken Armour.

The additional physical damage taken from Sundered Armour does not interact with modifiers that alter Fully Broken Armour effect or have it increase damage taken to other damage types.

Sunder is not compatible with effects that consume Fully Broken Armour (e.g. Exploit Weakness).

## Version history

- 1.0.0: The animation has been changed to make it much more fluid to use.; Now continues its momentum if you were using it while moving.; Now has an Attack Speed of 100% of Base (previously 40%), and an Added Attack Time of 0.7 seconds, which scales with Attack Speed.; Sundered Armour and Riven Armour now refresh the duration of Fully Broken Armour on targets when applied, and inherit the duration of that Fully Broken Armour (previously these effects expired either when the Fully Broken Armour expired, or after 6 seconds).; Sundered Armour now grants an additional 25% increased Physical Damage taken (previously 20%).

- 0.4.0: Sunder: Now has 40% of base attack speed (previously 35%).

- 0.3.0: Sunder: No longer has +0.9 seconds to total attack time, but now attacks at 35% of attack speed (previously 65%). No longer consumes Fully Broken Armour to guarantee a Critical Hit. Instead, it inflicts Sundered Armour on Fully Armour Broken targets, inflicting an additional 20% increased Physical Damage Taken for a duration. Adjusted the damaging area to more closely match the visual effects.

- 0.2.0: Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.; The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.; Sunder now has +1 second to Total Attack Time (previously +1.4 seconds), and the Mana cost has been adjusted accordingly.

- 0.1.0: Introduced to the game.
