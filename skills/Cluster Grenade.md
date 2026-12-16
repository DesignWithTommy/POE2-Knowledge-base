# Cluster Grenade
source: https://www.poe2wiki.net/wiki/Cluster_Grenade
last_edit: 2026-12-09T13:19:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Fire skill gems, Grenade skill gems, Item tables without results, Projectile skill gems

- name: Cluster Grenade
- strength_percent: 50
- dexterity_percent: 50
- gem_tags: Attack, AoE, Projectile, Grenade, Fire
- gem_tier: 13
- gem_description: Fire a bouncing Grenade that explodes when its fuse expires, throwing out a ring of mini Grenades that explode when they come to a stop.
- active_skill_name: Cluster Grenade
- item_class_id_restriction: Crossbow
- equipment_requirement: Crossbow
- cast_time: 1.0
- static_cost_types: Mana
- quality_type1_stat_text: (1-20)% increased Cooldown Recovery Rate
- static_stored_uses: 1
- static_cooldown: 10
- static_attack_speed_multiplier: 75
- stat_text: Primary Grenade
Detonation Time is 2 seconds
Converts 20% of Physical damage to Fire damage
Consumes 15 Heat if possible to
Gain 50% of damage as Fire damage
Explosion radius is 2.5 metres

Mini Grenades
Attack Damage: (70-286)%
Detonation Time is 3 seconds
Supported Skills fire Projectiles in a circle
Converts 40% of Physical Damage to Fire Damage
Fires 18 Projectiles
Consumes 15 Heat if possible to Gain 50% of damage as Fire damage
Explosion radius is 1.4 metres
- level1: True
- level1_level_requirement: 0
- level1_strength_requirement: 0
- level1_dexterity_requirement: 0
- level1_cost_amounts: 14
- level1_damage_multiplier: 120
- level2: True
- level2_level_requirement: 3
- level2_strength_requirement: 0
- level2_dexterity_requirement: 0
- level2_cost_amounts: 17
- level2_damage_multiplier: 132
- level3: True
- level3_level_requirement: 6
- level3_strength_requirement: 9
- level3_dexterity_requirement: 9
- level3_cost_amounts: 19
- level3_damage_multiplier: 146
- level4: True
- level4_level_requirement: 10
- level4_strength_requirement: 13
- level4_dexterity_requirement: 13
- level4_cost_amounts: 22
- level4_damage_multiplier: 160
- level5: True
- level5_level_requirement: 14
- level5_strength_requirement: 17
- level5_dexterity_requirement: 17
- level5_cost_amounts: 25
- level5_damage_multiplier: 174
- level6: True
- level6_level_requirement: 18
- level6_strength_requirement: 20
- level6_dexterity_requirement: 20
- level6_cost_amounts: 28
- level6_damage_multiplier: 189
- level7: True
- level7_level_requirement: 22
- level7_strength_requirement: 24
- level7_dexterity_requirement: 24
- level7_cost_amounts: 31
- level7_damage_multiplier: 204
- level8: True
- level8_level_requirement: 26
- level8_strength_requirement: 28
- level8_dexterity_requirement: 28
- level8_cost_amounts: 34
- level8_damage_multiplier: 218
- level9: True
- level9_level_requirement: 31
- level9_strength_requirement: 32
- level9_dexterity_requirement: 32
- level9_cost_amounts: 38
- level9_damage_multiplier: 232
- level10: True
- level10_level_requirement: 36
- level10_strength_requirement: 37
- level10_dexterity_requirement: 37
- level10_cost_amounts: 42
- level10_damage_multiplier: 246
- level11: True
- level11_level_requirement: 41
- level11_strength_requirement: 41
- level11_dexterity_requirement: 41
- level11_cost_amounts: 46
- level11_damage_multiplier: 262
- level12: True
- level12_level_requirement: 46
- level12_strength_requirement: 46
- level12_dexterity_requirement: 46
- level12_cost_amounts: 51
- level12_damage_multiplier: 280
- level13: True
- level13_level_requirement: 52
- level13_strength_requirement: 51
- level13_dexterity_requirement: 51
- level13_cost_amounts: 56
- level13_damage_multiplier: 299
- level14: True
- level14_level_requirement: 58
- level14_strength_requirement: 57
- level14_dexterity_requirement: 57
- level14_cost_amounts: 61
- level14_damage_multiplier: 319
- level15: True
- level15_level_requirement: 64
- level15_strength_requirement: 62
- level15_dexterity_requirement: 62
- level15_cost_amounts: 66
- level15_damage_multiplier: 342
- level16: True
- level16_level_requirement: 66
- level16_strength_requirement: 64
- level16_dexterity_requirement: 64
- level16_cost_amounts: 72
- level16_damage_multiplier: 367
- level17: True
- level17_level_requirement: 72
- level17_strength_requirement: 70
- level17_dexterity_requirement: 70
- level17_cost_amounts: 78
- level17_damage_multiplier: 393
- level18: True
- level18_level_requirement: 78
- level18_strength_requirement: 75
- level18_dexterity_requirement: 75
- level18_cost_amounts: 85
- level18_damage_multiplier: 423
- level19: True
- level19_level_requirement: 84
- level19_strength_requirement: 80
- level19_dexterity_requirement: 80
- level19_cost_amounts: 92
- level19_damage_multiplier: 455
- level20: True
- level20_level_requirement: 90
- level20_strength_requirement: 86
- level20_dexterity_requirement: 86
- level20_cost_amounts: 99
- level20_damage_multiplier: 490
- release_version: 0.1.0

Cluster Grenade is a crossbow fire attack skill that fires a grenade that explodes and deals damage. The initial explosion sends out a cluster of mini-grenades that create more explosions. This skill can consume Heat to deal extra fire damage.

## Version history

- 1.0.0: Now consumes 5 heat (previously 15).

- 0.5.2: (Hotfix 1) Reverted the following unintentional changes introduced in 0.5.2 for additional Qualities from the Advanced Thaumaturgy Ascendancy passive:; ; Cluster Grenade's quality granting Gain 20% of damage as Fire damage (previously 40% reduced Detonation Time).; ; These are now back to their previous values, however the client will still display them incorrectly until a future client patch.

- 0.3.0: Primary Grenade Attack Damage is now 299-490% at Gem levels 13-20 (previously 199-327%). Mini Grenade Attack Damage is now 174-286% (from 137-225%). Now Fires exactly 18 Mini Grenades in a nova (previously 14), and Mini grenades are fired over a ~17% increased radius.; Cluster Grenade consumes 15 Heat to gain 50% of damage as fire damage.; Fixed a bug where Cluster Grenade's mini grenades could not generate Energy for Meta Gems.

- 0.2.0: Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.; The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.; Cluster Grenade's Mini Grenades Explosion Radius is now 1.4 metres (previously 1.2 metres).

- 0.1.0: Introduced to the game.
