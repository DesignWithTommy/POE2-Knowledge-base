# Shockchain Arrow
source: https://www.poe2wiki.net/wiki/Shockchain_Arrow
last_edit: 2026-07-04T04:09:52Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Chaining skill gems, Dexterity skill gems, Item tables without results, Lightning skill gems, Payoff skill gems, Projectile skill gems, Repeatable skill gems

- name: Shockchain Arrow
- dexterity_percent: 100
- gem_tags: Attack, AoE, Projectile, Lightning, Chaining, Payoff, Repeatable
- gem_tier: 11
- gem_description: Fire a Lightning-charged arrow that homes in on enemies afflicted by Lightning Ailments. Hitting such an enemy will cause your arrow to release a damaging shockwave and Chain towards nearby targets, with those Chaining Hits also releasing a shockwave. After the final Chain, the arrow lodges into the ground as a Lightning Rod. Consumes Shock from enemies it Hits, but not Electrocution.
- active_skill_name: Shockchain Arrow
- item_class_id_restriction: Bow
- equipment_requirement: Bow
- cast_time: 1.0
- static_cost_types: Mana
- quality_type1_stat_text: (1-20)% more Lightning Damage
- static_attack_speed_multiplier: 70
- static_duration: 20
- stat_text: Projectile
Converts 80% of Physical damage to Lightning damage
Projectile Chains 3 additional times on first hitting a Shocked or Electrocuted enemy, releasing a Shockwave on each Hit
Arrow duration is 20 seconds
Arrow disappears after being Chained to 8 times
Maximum 10 active Arrows
Cannot Shock

Shockwave
Attack Damage: (140-507)% of base
Converts 100% of Physical Damage to Lightning Damage
Shockwave radious is 2.5 meters
- level1: True
- level1_level_requirement: 0
- level1_dexterity_requirement: 0
- level1_cost_amounts: 10
- level1_damage_multiplier: 70
- level2: True
- level2_level_requirement: 3
- level2_dexterity_requirement: 9
- level2_cost_amounts: 11
- level2_damage_multiplier: 77
- level3: True
- level3_level_requirement: 6
- level3_dexterity_requirement: 14
- level3_cost_amounts: 13
- level3_damage_multiplier: 85
- level4: True
- level4_level_requirement: 10
- level4_dexterity_requirement: 21
- level4_cost_amounts: 15
- level4_damage_multiplier: 92
- level5: True
- level5_level_requirement: 14
- level5_dexterity_requirement: 28
- level5_cost_amounts: 17
- level5_damage_multiplier: 100
- level6: True
- level6_level_requirement: 18
- level6_dexterity_requirement: 35
- level6_cost_amounts: 19
- level6_damage_multiplier: 107
- level7: True
- level7_level_requirement: 22
- level7_dexterity_requirement: 41
- level7_cost_amounts: 21
- level7_damage_multiplier: 115
- level8: True
- level8_level_requirement: 26
- level8_dexterity_requirement: 48
- level8_cost_amounts: 23
- level8_damage_multiplier: 122
- level9: True
- level9_level_requirement: 31
- level9_dexterity_requirement: 57
- level9_cost_amounts: 26
- level9_damage_multiplier: 128
- level10: True
- level10_level_requirement: 36
- level10_dexterity_requirement: 65
- level10_cost_amounts: 29
- level10_damage_multiplier: 134
- level11: True
- level11_level_requirement: 41
- level11_dexterity_requirement: 74
- level11_cost_amounts: 32
- level11_damage_multiplier: 141
- level12: True
- level12_level_requirement: 46
- level12_dexterity_requirement: 82
- level12_cost_amounts: 35
- level12_damage_multiplier: 148
- level13: True
- level13_level_requirement: 52
- level13_dexterity_requirement: 92
- level13_cost_amounts: 38
- level13_damage_multiplier: 155
- level14: True
- level14_level_requirement: 58
- level14_dexterity_requirement: 103
- level14_cost_amounts: 42
- level14_damage_multiplier: 163
- level15: True
- level15_level_requirement: 64
- level15_dexterity_requirement: 113
- level15_cost_amounts: 45
- level15_damage_multiplier: 171
- level16: True
- level16_level_requirement: 66
- level16_dexterity_requirement: 116
- level16_cost_amounts: 49
- level16_damage_multiplier: 180
- level17: True
- level17_level_requirement: 72
- level17_dexterity_requirement: 126
- level17_cost_amounts: 54
- level17_damage_multiplier: 189
- level18: True
- level18_level_requirement: 78
- level18_dexterity_requirement: 137
- level18_cost_amounts: 58
- level18_damage_multiplier: 198
- level19: True
- level19_level_requirement: 84
- level19_dexterity_requirement: 147
- level19_cost_amounts: 63
- level19_damage_multiplier: 208
- level20: True
- level20_level_requirement: 90
- level20_dexterity_requirement: 157
- level20_cost_amounts: 68
- level20_damage_multiplier: 218
- release_version: 0.1.0

Shockchain Arrow is a bow lightning attack skill.

## Version history

- 0.5.4b: Fixed a bug where Lightning Arrow could not chain to Lightning Rods created by Shockchain Arrow.

- 0.4.0: Shockchain Arrow: Projectile now converts 80% of Physical damage to Lightning damage (previously 20%). Shockchain Arrow no longer releases secondary beams that continue to split. Instead, the initial projectile now consumes Shock to create a Chaining secondary projectile, which creates a Lightning Rod in the ground near its last target after its final chain. This secondary projectile does not consume Shock on targets hit. Shockwave now deals 293-507% of Attack damage at Gem levels 11-20 (previously 306-572%).

- 0.2.1: Added "Barrageable" gem tag.

- 0.2.0: Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.; The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.; Shockchain Arrows can now chain up to 8 metres away (previously 4). Shockwaves now also hit the monster from which the Shockwave originated.

- 0.1.0e: Shockchain Arrow's Shockwaves now deal 100% more Damage.

- 0.1.0: Introduced to the game.
