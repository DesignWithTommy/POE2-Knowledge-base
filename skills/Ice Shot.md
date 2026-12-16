# Ice Shot
source: https://www.poe2wiki.net/wiki/Ice_Shot
last_edit: 2026-12-09T13:09:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack skill gems, Base items, Cold skill gems, Dexterity skill gems, Item tables without results, Pages with broken item links, Projectile skill gems, Repeatable skill gems

- name: Ice Shot
- dexterity_percent: 100
- gem_tags: Attack, Projectile, Cold, Repeatable
- gem_tier: 9
- gem_description: Fire an icy arrow that sprays a cone of ice shards when it hits a target.
- active_skill_name: Ice Shot
- item_class_id_restriction: Bow
- equipment_requirement: Bow
- cast_time: 1.0
- static_cost_types: Mana
- quality_type1_stat_text: (1.5-30)% more Magnitude of Chill inflicted
- static_attack_speed_multiplier: 90
- stat_text: Converts 80% of Physical damage to Cold damage
50% more Magnitude of Chill inflicted
25% more Freeze Buildup
- level1: True
- level1_level_requirement: 0
- level1_dexterity_requirement: 0
- level1_cost_amounts: 6
- level1_damage_multiplier: 95
- level2: True
- level2_level_requirement: 3
- level2_dexterity_requirement: 9
- level2_cost_amounts: 6
- level2_damage_multiplier: 105
- level3: True
- level3_level_requirement: 6
- level3_dexterity_requirement: 14
- level3_cost_amounts: 7
- level3_damage_multiplier: 115
- level4: True
- level4_level_requirement: 10
- level4_dexterity_requirement: 21
- level4_cost_amounts: 9
- level4_damage_multiplier: 126
- level5: True
- level5_level_requirement: 14
- level5_dexterity_requirement: 28
- level5_cost_amounts: 10
- level5_damage_multiplier: 136
- level6: True
- level6_level_requirement: 18
- level6_dexterity_requirement: 35
- level6_cost_amounts: 11
- level6_damage_multiplier: 147
- level7: True
- level7_level_requirement: 22
- level7_dexterity_requirement: 41
- level7_cost_amounts: 12
- level7_damage_multiplier: 158
- level8: True
- level8_level_requirement: 26
- level8_dexterity_requirement: 48
- level8_cost_amounts: 14
- level8_damage_multiplier: 168
- level9: True
- level9_level_requirement: 31
- level9_dexterity_requirement: 57
- level9_cost_amounts: 15
- level9_damage_multiplier: 178
- level10: True
- level10_level_requirement: 36
- level10_dexterity_requirement: 65
- level10_cost_amounts: 17
- level10_damage_multiplier: 188
- level11: True
- level11_level_requirement: 41
- level11_dexterity_requirement: 74
- level11_cost_amounts: 19
- level11_damage_multiplier: 199
- level12: True
- level12_level_requirement: 46
- level12_dexterity_requirement: 82
- level12_cost_amounts: 20
- level12_damage_multiplier: 210
- level13: True
- level13_level_requirement: 52
- level13_dexterity_requirement: 92
- level13_cost_amounts: 22
- level13_damage_multiplier: 223
- level14: True
- level14_level_requirement: 58
- level14_dexterity_requirement: 103
- level14_cost_amounts: 24
- level14_damage_multiplier: 237
- level15: True
- level15_level_requirement: 64
- level15_dexterity_requirement: 113
- level15_cost_amounts: 27
- level15_damage_multiplier: 251
- level16: True
- level16_level_requirement: 66
- level16_dexterity_requirement: 116
- level16_cost_amounts: 29
- level16_damage_multiplier: 267
- level17: True
- level17_level_requirement: 72
- level17_dexterity_requirement: 126
- level17_cost_amounts: 31
- level17_damage_multiplier: 284
- level18: True
- level18_level_requirement: 78
- level18_dexterity_requirement: 137
- level18_cost_amounts: 34
- level18_damage_multiplier: 303
- level19: True
- level19_level_requirement: 84
- level19_dexterity_requirement: 147
- level19_cost_amounts: 37
- level19_damage_multiplier: 323
- level20: True
- level20_level_requirement: 90
- level20_dexterity_requirement: 157
- level20_cost_amounts: 40
- level20_damage_multiplier: 344
- release_version: 0.1.0

Ice Shot is a bow attack skill that fires an icy arrow which sprays ice shards behind the target on hit.
## Skill functions and interactions
Quality grants more magnitude of chill inflicted, additive with the stat on the primary arrow.
### Primary Arrow
The primary arrow of Ice Shot travels slower than comparable lightning bow skills. A majority of physical damage is converted to cold. The primary arrow has more chill magnitude and more freeze buildup. Sources of additional projectiles will apply to the primary arrow only.

### Secondary Shard Projectiles
All shard physical damage is converted to cold. Modifiers to projectile speed affect distance traveled by the secondary shard projectiles. The shards spray towards other targets within a roughly 135 degree cone behind the primary target. Shards last 200ms, so total distance traveled is based on projectile speed. When using Ice Shot with split, pierce, fork, or chain, targets behind the first may be hit by both a shard and an arrow. The number of shards is affected by gem level.

## Version history

- 1.0.0: Now offered as a Tier 5 Skill Gem.; The Shards Projectile count is no longer able to be modified.; Shards now fire 7 Projectiles at all levels (previously 8-11 at gem levels 9-20).

- 0.5.0: Ice Shards no longer have 25% more Freeze Buildup.

- 0.4.0: Ice Shot: Now converts 80% of Physical damage to Cold damage (previously 70%). Cone Angle increased by approximately 50%. Now has 25% more Freeze buildup. Now deals 178-344% of Attack Damage at Gem levels 9-20 (previously 173-296%). Quality now grants 0-30% more Magnitude of Chill inflicted (previously 0-20% more Attack Damage). Shards now has fires 9-11 Projectiles (previously 6-8). Shards now deals 178-344% of Attack Damage at Gem levels 9-20 (previously 137-234%).

- 0.2.1: Added "Barrageable" gem tag.

- 0.1.0e: Ice Shot Shards (Secondary) now gains additional Projectiles as it Levels up; Ice Shot Shards now targets within 90 Degree Cone; Ice Shot Shards now travel further base (200ms, from 100ms), to be tested & iterated.; Ice Shot Arrow & Projectiles are now smaller and are the same size as other arrows.

- 0.1.0: Introduced to the game.
