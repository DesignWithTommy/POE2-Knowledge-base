# Blink
source: https://www.poe2wiki.net/wiki/Blink
last_edit: 2026-12-08T15:05:23Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff skill gems, Intelligence skill gems, Item tables without results, Persistent skill gems, Spell skill gems, Travel skill gems

- name: Blink
- intelligence_percent: 100
- gem_tags: Buff, Spell, Persistent, Travel
- gem_tier: 8
- additional_skill_ids: BlinkPlayer
- gem_description: While active, replaces your dodge roll with a short-cooldown Spell that allows you to tunnel through space, instantly reappearing a medium distance away.
- active_skill_name: Blink
- cast_time: 1.0
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- static_spirit_reservation_flat: 60
- stat_text: Must be active in both Weapon Sets

Blink
Mana Cost: 0
Cooldown Time: (4.50-3.50)s
Cast Time: 0.70s
Teleports (4–4.9) metres
- level1: True
- level1_level_requirement: 0
- level1_intelligence_requirement: 0
- level2: True
- level2_level_requirement: 3
- level2_intelligence_requirement: 9
- level3: True
- level3_level_requirement: 6
- level3_intelligence_requirement: 14
- level4: True
- level4_level_requirement: 10
- level4_intelligence_requirement: 21
- level5: True
- level5_level_requirement: 14
- level5_intelligence_requirement: 28
- level6: True
- level6_level_requirement: 18
- level6_intelligence_requirement: 35
- level7: True
- level7_level_requirement: 22
- level7_intelligence_requirement: 41
- level8: True
- level8_level_requirement: 26
- level8_intelligence_requirement: 48
- level9: True
- level9_level_requirement: 31
- level9_intelligence_requirement: 57
- level10: True
- level10_level_requirement: 36
- level10_intelligence_requirement: 65
- level11: True
- level11_level_requirement: 41
- level11_intelligence_requirement: 74
- level12: True
- level12_level_requirement: 46
- level12_intelligence_requirement: 82
- level13: True
- level13_level_requirement: 52
- level13_intelligence_requirement: 92
- level14: True
- level14_level_requirement: 58
- level14_intelligence_requirement: 103
- level15: True
- level15_level_requirement: 64
- level15_intelligence_requirement: 113
- level16: True
- level16_level_requirement: 66
- level16_intelligence_requirement: 116
- level17: True
- level17_level_requirement: 72
- level17_intelligence_requirement: 126
- level18: True
- level18_level_requirement: 78
- level18_intelligence_requirement: 137
- level19: True
- level19_level_requirement: 84
- level19_intelligence_requirement: 147
- level20: True
- level20_level_requirement: 90
- level20_intelligence_requirement: 157
- release_version: 0.1.0

Blink is a persistent buff skill. While off cooldown, your dodge roll gets replaced with a short-range teleport.

## Skill functions and interactions
Using Blink's teleport does not count as a dodge roll and will not activate effects that trigger from dodge rolling, such as Cast on Dodge.

Blink must be usable with both weapon sets in order to be activated.

Blink cannot be used if dodge roll has been disabled.

## Version history

- 0.5.0: Fixed a bug where Blink, Parry and Raise Shield were not counted as Skill uses.

- 0.3.1: Persistent buff skills that must be active in all weapon sets now describe this requirement.

- 0.3.0: Blink, Convalescence and Sacrifice can no longer be activated in specific weapon sets. They are now required to be active in both weapon sets, and will fail to activate if this is not possible.; Blink: Using Blink no longer counts as dodge rolling. Now has a minimum Gem level of 8 (previously 14).

- 0.2.0: Blink is now a Travel Skill.

- 0.1.1: Fixed a bug where Blink allowed travel to the past in the Ziggurat Encampment without traversing through the Time Portal.

- 0.1.0: Introduced to the game.
