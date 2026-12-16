# Cast on Dodge
source: https://www.poe2wiki.net/wiki/Cast_on_Dodge
last_edit: 2026-09-11T08:48:39Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff meta gems, Item tables without results, Persistent meta gems, Trigger meta gems

- name: Cast on Dodge
- dexterity_percent: 50
- intelligence_percent: 50
- gem_tags: Buff, Persistent, Trigger, Meta
- gem_tier: 14
- additional_skill_ids: SupportMetaCastOnDodgePlayer
- gem_description: While active, gains Energy when you dodge roll and triggers socketed spells on reaching maximum Energy.
- active_skill_name: Cast on Dodge
- cast_time: 0.0
- quality_type1_stat_text: (0.5-10)% increased Reservation Efficiency
- quality_type1_breakpoints: 2.0
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- static_spirit_reservation_flat: 100
- stat_text: Gain 2 Energy per metre travelled while dodge rolling
(0-57)% increased Energy gained
Triggers all Socketed Spells and loses all Energy on reaching maximum Energy
- level1: True
- level1_level_requirement: 0
- level1_dexterity_requirement: 0
- level1_intelligence_requirement: 0
- level2: True
- level2_level_requirement: 3
- level2_dexterity_requirement: 0
- level2_intelligence_requirement: 0
- level2_stat_text: 3% increased Energy gained
- level2_stat1_value: 3
- level3: True
- level3_level_requirement: 6
- level3_dexterity_requirement: 9
- level3_intelligence_requirement: 9
- level3_stat_text: 6% increased Energy gained
- level3_stat1_value: 6
- level4: True
- level4_level_requirement: 10
- level4_dexterity_requirement: 13
- level4_intelligence_requirement: 13
- level4_stat_text: 9% increased Energy gained
- level4_stat1_value: 9
- level5: True
- level5_level_requirement: 14
- level5_dexterity_requirement: 17
- level5_intelligence_requirement: 17
- level5_stat_text: 12% increased Energy gained
- level5_stat1_value: 12
- level6: True
- level6_level_requirement: 18
- level6_dexterity_requirement: 20
- level6_intelligence_requirement: 20
- level6_stat_text: 15% increased Energy gained
- level6_stat1_value: 15
- level7: True
- level7_level_requirement: 22
- level7_dexterity_requirement: 24
- level7_intelligence_requirement: 24
- level7_stat_text: 18% increased Energy gained
- level7_stat1_value: 18
- level8: True
- level8_level_requirement: 26
- level8_dexterity_requirement: 28
- level8_intelligence_requirement: 28
- level8_stat_text: 21% increased Energy gained
- level8_stat1_value: 21
- level9: True
- level9_level_requirement: 31
- level9_dexterity_requirement: 32
- level9_intelligence_requirement: 32
- level9_stat_text: 24% increased Energy gained
- level9_stat1_value: 24
- level10: True
- level10_level_requirement: 36
- level10_dexterity_requirement: 37
- level10_intelligence_requirement: 37
- level10_stat_text: 27% increased Energy gained
- level10_stat1_value: 27
- level11: True
- level11_level_requirement: 41
- level11_dexterity_requirement: 41
- level11_intelligence_requirement: 41
- level11_stat_text: 30% increased Energy gained
- level11_stat1_value: 30
- level12: True
- level12_level_requirement: 46
- level12_dexterity_requirement: 46
- level12_intelligence_requirement: 46
- level12_stat_text: 33% increased Energy gained
- level12_stat1_value: 33
- level13: True
- level13_level_requirement: 52
- level13_dexterity_requirement: 51
- level13_intelligence_requirement: 51
- level13_stat_text: 36% increased Energy gained
- level13_stat1_value: 36
- level14: True
- level14_level_requirement: 58
- level14_dexterity_requirement: 57
- level14_intelligence_requirement: 57
- level14_stat_text: 39% increased Energy gained
- level14_stat1_value: 39
- level15: True
- level15_level_requirement: 64
- level15_dexterity_requirement: 62
- level15_intelligence_requirement: 62
- level15_stat_text: 42% increased Energy gained
- level15_stat1_value: 42
- level16: True
- level16_level_requirement: 66
- level16_dexterity_requirement: 64
- level16_intelligence_requirement: 64
- level16_stat_text: 45% increased Energy gained
- level16_stat1_value: 45
- level17: True
- level17_level_requirement: 72
- level17_dexterity_requirement: 70
- level17_intelligence_requirement: 70
- level17_stat_text: 48% increased Energy gained
- level17_stat1_value: 48
- level18: True
- level18_level_requirement: 78
- level18_dexterity_requirement: 75
- level18_intelligence_requirement: 75
- level18_stat_text: 51% increased Energy gained
- level18_stat1_value: 51
- level19: True
- level19_level_requirement: 84
- level19_dexterity_requirement: 80
- level19_intelligence_requirement: 80
- level19_stat_text: 54% increased Energy gained
- level19_stat1_value: 54
- level20: True
- level20_level_requirement: 90
- level20_dexterity_requirement: 86
- level20_intelligence_requirement: 86
- level20_stat_text: 57% increased Energy gained
- level20_stat1_value: 57
- release_version: 0.1.0

Cast on Dodge is a persistent buff Meta skill. The skill gains Energy whenever the user performs a Dodge Roll. Upon reaching maximum energy, the energy is consumed to trigger the socketed spells.

## Skill functions and interactions
When multiple skill gems are linked to Cast on Dodge, the first skill gem will be used at the start of the dodge roll, and the remaining skill gems will be used at the end of the dodge roll.

* Cast on Dodge's Energy gain scaling only increments at whole number metre breakpoints.
* If a skill is triggered during the middle of a dodge roll, the remaining distance will count towards the next trigger starting from 0.

## Version history

- 0.3.0: 

- 0.1.0: Introduced to the game.
