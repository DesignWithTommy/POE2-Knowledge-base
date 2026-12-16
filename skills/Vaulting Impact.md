# Vaulting Impact
source: https://www.poe2wiki.net/wiki/Vaulting_Impact
last_edit: 2026-12-09T17:06:29Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Duration skill gems, Item tables without results, Melee skill gems, Pages with broken item links, Payoff skill gems, Physical skill gems, Slam skill gems, Travel skill gems

- name: Vaulting Impact
- dexterity_percent: 50
- intelligence_percent: 50
- gem_tags: Attack, AoE, Melee, Slam, Physical, Duration, Travel, Payoff
- gem_tier: 5
- gem_description: Leap forward and Slam the ground, sending out a shockwave. The shockwave applies Broken Stance to Dazed enemies, causing any Hits against those enemies to deal extra damage.
- active_skill_name: Vaulting Impact
- item_class_id_restriction: Warstaff
- equipment_requirement: Quarterstaff
- cast_time: 1.0
- static_cost_types: Mana
- quality_type1_breakpoints: 10.0
- static_attack_speed_multiplier: 100
- stat_text: +1 second to Total Attack Time
Cannot inflict Daze
Impact radius is 2.4 metres
- level1: True
- level1_level_requirement: 0
- level1_dexterity_requirement: 0
- level1_intelligence_requirement: 0
- level1_cost_amounts: 12
- level1_damage_multiplier: 160
- level2: True
- level2_level_requirement: 3
- level2_dexterity_requirement: 0
- level2_intelligence_requirement: 0
- level2_cost_amounts: 14
- level2_damage_multiplier: 176
- level3: True
- level3_level_requirement: 6
- level3_dexterity_requirement: 9
- level3_intelligence_requirement: 9
- level3_cost_amounts: 16
- level3_damage_multiplier: 193
- level4: True
- level4_level_requirement: 10
- level4_dexterity_requirement: 13
- level4_intelligence_requirement: 13
- level4_cost_amounts: 18
- level4_damage_multiplier: 210
- level5: True
- level5_level_requirement: 14
- level5_dexterity_requirement: 17
- level5_intelligence_requirement: 17
- level5_cost_amounts: 20
- level5_damage_multiplier: 225
- level6: True
- level6_level_requirement: 18
- level6_dexterity_requirement: 20
- level6_intelligence_requirement: 20
- level6_cost_amounts: 23
- level6_damage_multiplier: 241
- level7: True
- level7_level_requirement: 22
- level7_dexterity_requirement: 24
- level7_intelligence_requirement: 24
- level7_cost_amounts: 26
- level7_damage_multiplier: 257
- level8: True
- level8_level_requirement: 26
- level8_dexterity_requirement: 28
- level8_intelligence_requirement: 28
- level8_cost_amounts: 29
- level8_damage_multiplier: 270
- level9: True
- level9_level_requirement: 31
- level9_dexterity_requirement: 32
- level9_intelligence_requirement: 32
- level9_cost_amounts: 32
- level9_damage_multiplier: 282
- level10: True
- level10_level_requirement: 36
- level10_dexterity_requirement: 37
- level10_intelligence_requirement: 37
- level10_cost_amounts: 35
- level10_damage_multiplier: 293
- level11: True
- level11_level_requirement: 41
- level11_dexterity_requirement: 41
- level11_intelligence_requirement: 41
- level11_cost_amounts: 39
- level11_damage_multiplier: 305
- level12: True
- level12_level_requirement: 46
- level12_dexterity_requirement: 46
- level12_intelligence_requirement: 46
- level12_cost_amounts: 42
- level12_damage_multiplier: 318
- level13: True
- level13_level_requirement: 52
- level13_dexterity_requirement: 51
- level13_intelligence_requirement: 51
- level13_cost_amounts: 46
- level13_damage_multiplier: 330
- level14: True
- level14_level_requirement: 58
- level14_dexterity_requirement: 57
- level14_intelligence_requirement: 57
- level14_cost_amounts: 51
- level14_damage_multiplier: 343
- level15: True
- level15_level_requirement: 64
- level15_dexterity_requirement: 62
- level15_intelligence_requirement: 62
- level15_cost_amounts: 55
- level15_damage_multiplier: 355
- level16: True
- level16_level_requirement: 66
- level16_dexterity_requirement: 64
- level16_intelligence_requirement: 64
- level16_cost_amounts: 60
- level16_damage_multiplier: 368
- level17: True
- level17_level_requirement: 72
- level17_dexterity_requirement: 70
- level17_intelligence_requirement: 70
- level17_cost_amounts: 65
- level17_damage_multiplier: 381
- level18: True
- level18_level_requirement: 78
- level18_dexterity_requirement: 75
- level18_intelligence_requirement: 75
- level18_cost_amounts: 71
- level18_damage_multiplier: 395
- level19: True
- level19_level_requirement: 84
- level19_dexterity_requirement: 80
- level19_intelligence_requirement: 80
- level19_cost_amounts: 77
- level19_damage_multiplier: 408
- level20: True
- level20_level_requirement: 90
- level20_dexterity_requirement: 86
- level20_intelligence_requirement: 86
- level20_cost_amounts: 83
- level20_damage_multiplier: 422
- release_version: 0.1.0

Vaulting Impact is a quarterstaff skill. The user leaps forward and slams the ground, creating a shockwave that deals damage in an area. If an enemy is Dazed, it applies a debuff that adds additional physical damage based on the damage dealt by Vaulting Impact to each hit against the target. 

## Skill functions and interactions
BrokenStance
Broken Stance: Broken Stance is a debuff which causes subsequent hits to deal an additional 10% of the pre-mitigation physical damage dealt by the hit that applied it. This value cannot be scaled. The debuff prevents Daze from being applied and is removed when Daze expires.

## Version history

- 1.0.0: Now has 1 second Added Attack Time (previously 1 second Total Attack Time).; Broken Stance now stores 20% of the hit's physical damage (previously 10%).; Broken Stance now refreshes the duration of the existing Daze on targets when applied, and inherits the duration of that Daze (previously lasted 60 seconds or until the Daze Debuff ended, and did not refresh the Daze duration).

- 0.4.0: Vaulting Impact is now offered as a Tier V Skill Gem.; Vaulting Impact: Broken Stance (applied by Vaulting Impact) now has a 60-second duration and is removed after taking 10 Hits (previously uncapped number of Hits within a shorter duration). The amount of pre-mitigated Physical Damage stored by Broken Stance is now 10% (previously 5%). Vaulting Impact's Quality stat now increases the number of Hits Broken Stance takes before being removed by 0-2 (previously increased Broken Stance's duration 0-2s).

- 0.3.0: Vaulting Impact: Now allows you to jump over enemies and small amounts of terrain. To support this, a number of changes to camera movement have been made that result in smoother camera movement during skills. Now deals 193-422% Attack Damage at Gem levels 3-20 (previously 157-405%). Now escalates Daze, causing a portion of the damage dealt by the Vaulting Impact to be taken by all sequential hits until the Daze Expires. Quality now provides Broken Stance has +0-2 second duration, or until Daze is removed (previously 0–20% chance to cause an Aftershock).

- 0.2.0: Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.; The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.; Vaulting Impact now has 54-88% more Stun build up at Gem levels 3-20 (previously 30% at all Gem levels).; The jumps performed when using Escape Shot and Toxic Growth now allow you to jump over enemies and small amounts of terrain. Vaulting Impact will also receive this change at a later date.

- 0.1.0: Introduced to the game.
