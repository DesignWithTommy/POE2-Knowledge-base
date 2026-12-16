# Killing Palm
source: https://www.poe2wiki.net/wiki/Killing_Palm
last_edit: 2026-12-09T13:50:09Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Item tables without results, Melee skill gems, Pages with broken item links, Physical skill gems, Strike skill gems

- name: Killing Palm
- dexterity_percent: 50
- intelligence_percent: 50
- gem_tags: Attack, AoE, Melee, Strike, Physical
- gem_tier: 1
- gem_description: Dash to an enemy and Strike them, Culling enemies if their life is low enough and performing additional dashing Strikes to other Cullable targets in range if your target was Culled. Each enemy killed by this strike grants a Power Charge, with higher Rarity monsters granting additional Charges. Enemies around you that can be Culled will be highlighted.
- active_skill_name: Killing Palm
- item_class_id_restriction: Warstaff
- equipment_requirement: Quarterstaff
- cast_time: 1.0
- static_cost_types: Mana
- quality_type1_stat_text: Recover (0.2-4)% of maximum Mana over four seconds on Culling an Enemy
- quality_type1_breakpoints: 5.0
- static_attack_speed_multiplier: 75
- stat_text: Culling Strike
Can't be Evaded
Dashes and Strikes additional valid targets
Normal and Magic monsters grant 1 Power Charge
Rare monsters grant 2 Power Charges
Unique monsters grant 3 Power Charges
- level1: 1
- level1_level_requirement: 0
- level1_dexterity_requirement: 0
- level1_intelligence_requirement: 0
- level1_cost_amounts: 6
- level1_damage_multiplier: 90
- level2: 2
- level2_level_requirement: 3
- level2_dexterity_requirement: 0
- level2_intelligence_requirement: 0
- level2_cost_amounts: 7
- level2_damage_multiplier: 99
- level3: 3
- level3_level_requirement: 6
- level3_dexterity_requirement: 9
- level3_intelligence_requirement: 9
- level3_cost_amounts: 8
- level3_damage_multiplier: 109
- level4: 4
- level4_level_requirement: 10
- level4_dexterity_requirement: 13
- level4_intelligence_requirement: 13
- level4_cost_amounts: 9
- level4_damage_multiplier: 119
- level5: 5
- level5_level_requirement: 14
- level5_dexterity_requirement: 17
- level5_intelligence_requirement: 17
- level5_cost_amounts: 10
- level5_damage_multiplier: 128
- level6: 6
- level6_level_requirement: 18
- level6_dexterity_requirement: 20
- level6_intelligence_requirement: 20
- level6_cost_amounts: 11
- level6_damage_multiplier: 138
- level7: 7
- level7_level_requirement: 22
- level7_dexterity_requirement: 24
- level7_intelligence_requirement: 24
- level7_cost_amounts: 13
- level7_damage_multiplier: 147
- level8: 8
- level8_level_requirement: 26
- level8_dexterity_requirement: 28
- level8_intelligence_requirement: 28
- level8_cost_amounts: 14
- level8_damage_multiplier: 156
- level9: 9
- level9_level_requirement: 31
- level9_dexterity_requirement: 32
- level9_intelligence_requirement: 32
- level9_cost_amounts: 16
- level9_damage_multiplier: 164
- level10: 10
- level10_level_requirement: 36
- level10_dexterity_requirement: 37
- level10_intelligence_requirement: 37
- level10_cost_amounts: 17
- level10_damage_multiplier: 172
- level11: 11
- level11_level_requirement: 41
- level11_dexterity_requirement: 41
- level11_intelligence_requirement: 41
- level11_cost_amounts: 19
- level11_damage_multiplier: 181
- level12: 12
- level12_level_requirement: 46
- level12_dexterity_requirement: 46
- level12_intelligence_requirement: 46
- level12_cost_amounts: 21
- level12_damage_multiplier: 190
- level13: 13
- level13_level_requirement: 52
- level13_dexterity_requirement: 51
- level13_intelligence_requirement: 51
- level13_cost_amounts: 23
- level13_damage_multiplier: 199
- level14: 14
- level14_level_requirement: 58
- level14_dexterity_requirement: 57
- level14_intelligence_requirement: 57
- level14_cost_amounts: 25
- level14_damage_multiplier: 209
- level15: 15
- level15_level_requirement: 64
- level15_dexterity_requirement: 62
- level15_intelligence_requirement: 62
- level15_cost_amounts: 28
- level15_damage_multiplier: 220
- level16: 16
- level16_level_requirement: 66
- level16_dexterity_requirement: 64
- level16_intelligence_requirement: 64
- level16_cost_amounts: 30
- level16_damage_multiplier: 231
- level17: 17
- level17_level_requirement: 72
- level17_dexterity_requirement: 70
- level17_intelligence_requirement: 70
- level17_cost_amounts: 33
- level17_damage_multiplier: 242
- level18: 18
- level18_level_requirement: 78
- level18_dexterity_requirement: 75
- level18_intelligence_requirement: 75
- level18_cost_amounts: 36
- level18_damage_multiplier: 255
- level19: 19
- level19_level_requirement: 84
- level19_dexterity_requirement: 80
- level19_intelligence_requirement: 80
- level19_cost_amounts: 38
- level19_damage_multiplier: 267
- level20: 20
- level20_level_requirement: 90
- level20_dexterity_requirement: 86
- level20_intelligence_requirement: 86
- level20_cost_amounts: 42
- level20_damage_multiplier: 281
- release_version: 0.1.0

Killing Palm is an quarterstaff strike skill. The users dashes towards the target enemy and strikes them with their palm, dealing physical damage with Culling Strike. When this skill culls an enemy, it grants power charges based on the enemy's rarity. The skill will also chain to hit nearby cullable enemies.

## Version history

- 1.0.0: Now has Dashes and Strikes 2-4 additional valid targets at gem levels 1-20.; Previously this unintentionally had no limit resulting in scenarios where additional dashes would uncontrollably hit a large number of enemies.

- 0.4.0c: Killing Palm and Staggering Palm secondary targeting now picks a random valid target in range instead of the closest valid target.

- 0.4.0: Killing Palm: Now grants a power charge if a cullable enemy dies while you are dashing to them. Now also quickly Dashes and Strikes additional valid targets.

- 0.3.0: Killing Palm, Staggering Palm, Shattering Palm, Hand of Chayula, and Frozen Locus now deal damage based on your equipped quarterstaff. They no longer have flat added damage or additional critical strike chance. Palm skills can no longer be used without a quarterstaff equipped by default.; Killing Palm: Now grants 1 Power Charge when Culling a Normal or Magic monster, 2 when Culling a Rare monster, and 3 when Culling a Unique monster.

- 0.2.0: The player's base attack speed while Unarmed is now 1.4 attacks per second (previously 1.2). Killing Palm, Shattering Palm, Staggering Palm and Hand of Chayula now have 25% less Attack Speed to compensate for this change (previously 10%).; Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.; The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.

- 0.1.0: Introduced to the game.
