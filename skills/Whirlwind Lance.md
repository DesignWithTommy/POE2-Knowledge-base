# Whirlwind Lance
source: https://www.poe2wiki.net/wiki/Whirlwind_Lance
last_edit: 2026-12-09T17:17:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Dexterity skill gems, Duration skill gems, Pages with broken item links, Projectile skill gems, Repeatable skill gems, Wind skill gems

- name: Whirlwind Lance
- dexterity_percent: 100
- gem_tags: Attack, AoE, Projectile, Duration, Repeatable, Wind
- gem_tier: 11
- gem_description: Throw a Spear with enough force to kick up a Whirlwind where it lands, Slowing enemies and Blinding them in its area of effect. Entering the Whirlwind collapses it, dealing damage and causing Knockback. Consumes a Frenzy Charge if possible to create the Whirlwind with one more than its normal maximum number of stages.
- active_skill_name: Whirlwind Lance
- item_class_id_restriction: Spear
- equipment_requirement: Spear
- cast_time: 1.0
- static_cost_types: Mana
- quality_type1_stat_text: Collapse deals +(2-40)% more damage per additional stage
- static_attack_speed_multiplier: 60
- level1: True
- level1_level_requirement: 0
- level1_dexterity_requirement: 0
- level1_cost_amounts: 6
- level1_damage_multiplier: 110
- level2: True
- level2_level_requirement: 3
- level2_dexterity_requirement: 9
- level2_cost_amounts: 7
- level2_damage_multiplier: 121
- level3: True
- level3_level_requirement: 6
- level3_dexterity_requirement: 14
- level3_cost_amounts: 9
- level3_damage_multiplier: 133
- level4: True
- level4_level_requirement: 10
- level4_dexterity_requirement: 21
- level4_cost_amounts: 10
- level4_damage_multiplier: 145
- level5: True
- level5_level_requirement: 14
- level5_dexterity_requirement: 28
- level5_cost_amounts: 11
- level5_damage_multiplier: 157
- level6: True
- level6_level_requirement: 18
- level6_dexterity_requirement: 35
- level6_cost_amounts: 12
- level6_damage_multiplier: 168
- level7: True
- level7_level_requirement: 22
- level7_dexterity_requirement: 41
- level7_cost_amounts: 14
- level7_damage_multiplier: 180
- level8: True
- level8_level_requirement: 26
- level8_dexterity_requirement: 48
- level8_cost_amounts: 16
- level8_damage_multiplier: 191
- level9: True
- level9_level_requirement: 31
- level9_dexterity_requirement: 57
- level9_cost_amounts: 17
- level9_damage_multiplier: 201
- level10: True
- level10_level_requirement: 36
- level10_dexterity_requirement: 65
- level10_cost_amounts: 19
- level10_damage_multiplier: 211
- level11: True
- level11_level_requirement: 41
- level11_dexterity_requirement: 74
- level11_cost_amounts: 21
- level11_damage_multiplier: 221
- level12: True
- level12_level_requirement: 46
- level12_dexterity_requirement: 82
- level12_cost_amounts: 23
- level12_damage_multiplier: 232
- level13: True
- level13_level_requirement: 52
- level13_dexterity_requirement: 92
- level13_cost_amounts: 25
- level13_damage_multiplier: 244
- level14: True
- level14_level_requirement: 58
- level14_dexterity_requirement: 103
- level14_cost_amounts: 28
- level14_damage_multiplier: 256
- level15: True
- level15_level_requirement: 64
- level15_dexterity_requirement: 113
- level15_cost_amounts: 30
- level15_damage_multiplier: 269
- level16: True
- level16_level_requirement: 66
- level16_dexterity_requirement: 116
- level16_cost_amounts: 33
- level16_damage_multiplier: 282
- level17: True
- level17_level_requirement: 72
- level17_dexterity_requirement: 126
- level17_cost_amounts: 36
- level17_damage_multiplier: 296
- level18: True
- level18_level_requirement: 78
- level18_dexterity_requirement: 137
- level18_cost_amounts: 39
- level18_damage_multiplier: 311
- level19: True
- level19_level_requirement: 84
- level19_dexterity_requirement: 147
- level19_cost_amounts: 42
- level19_damage_multiplier: 327
- level20: True
- level20_level_requirement: 90
- level20_dexterity_requirement: 157
- level20_cost_amounts: 46
- level20_damage_multiplier: 343
- release_version: 0.2.0

Whirlwind Lance is a ranged spear skill. The user throws a projectile at the target location that damages enemies and creates a Whirlwind where it landed. Moving to the edge of a Whirlwind collapses it, dealing melee damage and knockback enemies within it. If you have a frenzy charge, it will create a whirlwind with a higher maximum number of stages.

__TOC__

## Skill functions and interactions
Whirlwind

Consuming a frenzy charge will create a whirlwind immediately at a maximum stage of 4. 

When firing in random directions or in a circle (e.g. supported by Salvo or Nova Projectiles I and Nova Projectiles II), Whirlwind Lance will still target a small cone in front of the character for all projectiles. This is a forced behaviour, which also works for any additional projectiles you throw.

Barrage does repeat the skill, but projectiles after the first will not grant stages to the initial whirlwind - instead they will create new whirlwinds. Subsequent spears thrown into these overlapping whirlwinds will only grant stages to the first created whirlwind. Spears created by "additional projectile" modifiers will do the same, even if you manage to make them overlap.

## Version history

- 1.0.0: Whirlwind now deals projectile damage instead of melee damage.; Many Spear Skills now have a smaller movement speed penalty during skill use, with the goal of making the weapon feel like a more agile ranged option. Specifically, the following skills now have a 50% movement speed penalty during skill use (previously 70%): Lightning Spear, Twister, Glacial Lance, Explosive Spear, Whirlwind Lance, and Storm Lance.

- 0.4.0: Whirlwinds now take on elements from overlapping allied Elemental Ground for 8 seconds (previously 4).; Added Wind type to the following Skills: Twister, Whirling Slash, Wind Blast, Wing Blast, Whirlwind Lance, Wind Serpent's Fury, Tornado, Tornado Shot, the Projectiles created by Staggering Palm

- 0.3.0: Whirlwind Lance: Collapsing Whirlwind now deals 20% more Damage. Whirlwinds created by Whirlwind Lance now have a Limit of 6 Whirlwinds (previously 5), and a Duration of 15 seconds (previously 8).; Clarified the addition to radius per stage for Whirling Slash and Whirlwind Lance skill descriptions.

- 0.2.1: Added "Barrageable" gem tag.

- 0.2.0f: Whirlwind Lance and The Whirlwind keyword hover now clarify that the Whirlwind's collapse deals melee damage.; Fixed a bug where Perpetual Charge was unable to support Whirlwind Lance.

- 0.2.0d: Additional and barraged projectiles for Whirlwind Lance are now distributed closer together, spread out on and behind the targeted location.

- 0.2.0c: Whirlwind Lance Attack Speed is now 60% of base (from 55%).; All the above skills (except Spear Throw) have had their Mana Costs lowered proportionately to the Attack Speed increases.; Fixed a bug where some Whirlwinds would disappear instantly when Whirlwind Lance had extra Projectiles.

- 0.2.0: Introduced to the game.
