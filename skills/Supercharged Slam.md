# Supercharged Slam
source: https://www.poe2wiki.net/wiki/Supercharged_Slam
last_edit: 2026-12-09T13:31:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Channelling skill gems, Item tables without results, Melee skill gems, Pages with broken item links, Slam skill gems, Staged skill gems, Strength skill gems

- name: Supercharged Slam
- strength_percent: 100
- gem_tags: Attack, AoE, Melee, Slam, Channelling, Staged
- gem_tier: 11
- gem_description: Channel to charge up a heavy swing, drawing earth from the ground to enlarge your mace. Release to Slam the ground, dealing damage in an area around the impact, followed by Aftershocks dealing damage in a larger area. This Skill has its own Attack time, which is not affected by your weapon's attack speed and cannot be modified.
- active_skill_name: Supercharged Slam
- item_class_id_restriction: Two Hand Mace
- equipment_requirement: Two Hand Mace
- cast_time: 1.0
- static_cost_types: ManaPerMinute
- quality_type1_stat_text: +(0.05-1) maximum Stages
- quality_type1_breakpoints: 20.0
- static_attack_speed_multiplier: 100
- static_attack_time: 0.85
- stat_text: Impact radius is 1.6 metres
40% more Damage with Hits for each stage
Maximum 3 Stages
Channelling ends 1 second after reaching maximum Stages
Releases 1 Aftershock per Stage
- level1: True
- level1_level_requirement: 0
- level1_strength_requirement: 0
- level1_cost_amounts: 474
- level1_damage_multiplier: 70
- level2: True
- level2_level_requirement: 3
- level2_strength_requirement: 9
- level2_cost_amounts: 548
- level2_damage_multiplier: 77
- level3: True
- level3_level_requirement: 6
- level3_strength_requirement: 14
- level3_cost_amounts: 628
- level3_damage_multiplier: 85
- level4: True
- level4_level_requirement: 10
- level4_strength_requirement: 21
- level4_cost_amounts: 713
- level4_damage_multiplier: 93
- level5: True
- level5_level_requirement: 14
- level5_strength_requirement: 28
- level5_cost_amounts: 805
- level5_damage_multiplier: 100
- level6: True
- level6_level_requirement: 18
- level6_strength_requirement: 35
- level6_cost_amounts: 903
- level6_damage_multiplier: 108
- level7: True
- level7_level_requirement: 22
- level7_strength_requirement: 41
- level7_cost_amounts: 1008
- level7_damage_multiplier: 116
- level8: True
- level8_level_requirement: 26
- level8_strength_requirement: 48
- level8_cost_amounts: 1120
- level8_damage_multiplier: 124
- level9: True
- level9_level_requirement: 31
- level9_strength_requirement: 57
- level9_cost_amounts: 1239
- level9_damage_multiplier: 131
- level10: True
- level10_level_requirement: 36
- level10_strength_requirement: 65
- level10_cost_amounts: 1367
- level10_damage_multiplier: 138
- level11: True
- level11_level_requirement: 41
- level11_strength_requirement: 74
- level11_cost_amounts: 1503
- level11_damage_multiplier: 146
- level12: True
- level12_level_requirement: 46
- level12_strength_requirement: 82
- level12_cost_amounts: 1648
- level12_damage_multiplier: 155
- level13: True
- level13_level_requirement: 52
- level13_strength_requirement: 92
- level13_cost_amounts: 1803
- level13_damage_multiplier: 164
- level14: True
- level14_level_requirement: 58
- level14_strength_requirement: 103
- level14_cost_amounts: 1968
- level14_damage_multiplier: 174
- level15: True
- level15_level_requirement: 64
- level15_strength_requirement: 113
- level15_cost_amounts: 2143
- level15_damage_multiplier: 185
- level16: True
- level16_level_requirement: 66
- level16_strength_requirement: 116
- level16_cost_amounts: 2330
- level16_damage_multiplier: 197
- level17: True
- level17_level_requirement: 72
- level17_strength_requirement: 126
- level17_cost_amounts: 2529
- level17_damage_multiplier: 209
- level18: True
- level18_level_requirement: 78
- level18_strength_requirement: 137
- level18_cost_amounts: 2740
- level18_damage_multiplier: 223
- level19: True
- level19_level_requirement: 84
- level19_strength_requirement: 147
- level19_cost_amounts: 2964
- level19_damage_multiplier: 238
- level20: True
- level20_level_requirement: 90
- level20_strength_requirement: 157
- level20_cost_amounts: 3203
- level20_damage_multiplier: 254
- release_version: 0.1.0

Supercharged Slam is a mace skill. The user channels to charge up a powerful slam that when released creates multiple aftershocks at the point of impact over a larger area.

## Skill functions and interactions
Each aftershock gains increased area of effect than the last.

The startup of Supercharged Slam has a set attack time that cannot be modified with attack speed modifiers. This startup animation, however, is affected by skill speed.

## Trivia
Supercharged Slam was the target of the first ever nerf in Path of Exile 2 history when its damage was reduced during early access.

## Version history

- 1.0.0: Can now be charged while moving.

- 0.5.0: Now more clearly states that it has a fixed attack time that cannot be modified. This is purely a description change.

- 0.4.0: Supercharged Slam: Now has an attack time override of 0.85 seconds (previously 1 second).

- 0.3.0: Supercharged Slam: Attack Damage is now 146-254% at Gem levels 11-20 (previously 101-156%), and now has 40% more Damage with Hits for each stage (previously 60%). Quality now provides +0-1 to Maximum Stages (previously +0-2).

- 0.2.0: Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.; The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.; Added Staged tag.

- 0.1.1: Supercharged Slam now has "Each successive aftershock gains +0.5 metres to radius, up to 3 metres (previously uncapped).

- 0.1.0e: Supercharged Slam now builds up stages slower but gains 40% more Damage per Stage now (from 20%). This may display as 20% still incorrectly until a later patch.

- 0.1.0: Introduced to the game.; (Hotfix 6) Reduced the Damage of Supercharged Slam by approximately 60% overall (at maximum stages). This skill was unfortunately dealing far too much damage than intended given the short channel window required to hit maximum stages. The damage display text of this skill will be incorrect until we later do a client patch.
