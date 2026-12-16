# Ghost Dance
source: https://www.poe2wiki.net/wiki/Ghost_Dance
last_edit: 2026-06-24T02:49:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Base items, Buff skill gems, Item tables without results, Persistent skill gems, Spirit gems

- name: Ghost Dance
- dexterity_percent: 50
- intelligence_percent: 50
- gem_tags: Buff, Persistent
- gem_tier: 4
- gem_description: While active, causes you to periodically gain Ghost Shrouds. If you are Hit while you have a Ghost Shroud, it is immediately consumed to recover Energy Shield based on your Evasion.
- active_skill_name: Ghost Dance
- cast_time: 0.0
- quality_type1_stat_text: (1-20)% increased Reservation Efficiency
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- static_spirit_reservation_flat: 30
- stat_text: Gain a Ghost Shroud every (12-10.1) seconds
Modifiers to Cooldown Recovery Rate also apply to
Ghost Shroud gain frequency
Maximum 3 Ghost Shrouds
When Hit, lose a Ghost Shroud 
Regenerate Energy Shield equal to 2% of your Evasion Rating per second if you have lost a Ghost Shroud Recently
- level1: 1
- level1_level_requirement: 0
- level1_dexterity_requirement: 0
- level1_intelligence_requirement: 0
- level1_stat_text: Gain a Ghost Shroud every 12 seconds
- level1_stat1_value: 12000
- level2: 2
- level2_level_requirement: 3
- level2_dexterity_requirement: 0
- level2_intelligence_requirement: 0
- level2_stat_text: Gain a Ghost Shroud every 11.9 seconds
- level2_stat1_value: 11900
- level3: 3
- level3_level_requirement: 6
- level3_dexterity_requirement: 9
- level3_intelligence_requirement: 9
- level3_stat_text: Gain a Ghost Shroud every 11.8 seconds
- level3_stat1_value: 11800
- level4: 4
- level4_level_requirement: 10
- level4_dexterity_requirement: 13
- level4_intelligence_requirement: 13
- level4_stat_text: Gain a Ghost Shroud every 11.7 seconds
- level4_stat1_value: 11700
- level5: 5
- level5_level_requirement: 14
- level5_dexterity_requirement: 17
- level5_intelligence_requirement: 17
- level5_stat_text: Gain a Ghost Shroud every 11.6 seconds
- level5_stat1_value: 11600
- level6: 6
- level6_level_requirement: 18
- level6_dexterity_requirement: 20
- level6_intelligence_requirement: 20
- level6_stat_text: Gain a Ghost Shroud every 11.5 seconds
- level6_stat1_value: 11500
- level7: 7
- level7_level_requirement: 22
- level7_dexterity_requirement: 24
- level7_intelligence_requirement: 24
- level7_stat_text: Gain a Ghost Shroud every 11.4 seconds
- level7_stat1_value: 11400
- level8: 8
- level8_level_requirement: 26
- level8_dexterity_requirement: 28
- level8_intelligence_requirement: 28
- level8_stat_text: Gain a Ghost Shroud every 11.3 seconds
- level8_stat1_value: 11300
- level9: 9
- level9_level_requirement: 31
- level9_dexterity_requirement: 32
- level9_intelligence_requirement: 32
- level9_stat_text: Gain a Ghost Shroud every 11.2 seconds
- level9_stat1_value: 11200
- level10: 10
- level10_level_requirement: 36
- level10_dexterity_requirement: 37
- level10_intelligence_requirement: 37
- level10_stat_text: Gain a Ghost Shroud every 11.1 seconds
- level10_stat1_value: 11100
- level11: 11
- level11_level_requirement: 41
- level11_dexterity_requirement: 41
- level11_intelligence_requirement: 41
- level11_stat_text: Gain a Ghost Shroud every 11 seconds
- level11_stat1_value: 11000
- level12: 12
- level12_level_requirement: 46
- level12_dexterity_requirement: 46
- level12_intelligence_requirement: 46
- level12_stat_text: Gain a Ghost Shroud every 10.9 seconds
- level12_stat1_value: 10900
- level13: 13
- level13_level_requirement: 52
- level13_dexterity_requirement: 51
- level13_intelligence_requirement: 51
- level13_stat_text: Gain a Ghost Shroud every 10.8 seconds
- level13_stat1_value: 10800
- level14: 14
- level14_level_requirement: 58
- level14_dexterity_requirement: 57
- level14_intelligence_requirement: 57
- level14_stat_text: Gain a Ghost Shroud every 10.7 seconds
- level14_stat1_value: 10700
- level15: 15
- level15_level_requirement: 64
- level15_dexterity_requirement: 62
- level15_intelligence_requirement: 62
- level15_stat_text: Gain a Ghost Shroud every 10.6 seconds
- level15_stat1_value: 10600
- level16: 16
- level16_level_requirement: 66
- level16_dexterity_requirement: 64
- level16_intelligence_requirement: 64
- level16_stat_text: Gain a Ghost Shroud every 10.5 seconds
- level16_stat1_value: 10500
- level17: 17
- level17_level_requirement: 72
- level17_dexterity_requirement: 70
- level17_intelligence_requirement: 70
- level17_stat_text: Gain a Ghost Shroud every 10.4 seconds
- level17_stat1_value: 10400
- level18: 18
- level18_level_requirement: 78
- level18_dexterity_requirement: 75
- level18_intelligence_requirement: 75
- level18_stat_text: Gain a Ghost Shroud every 10.3 seconds
- level18_stat1_value: 10300
- level19: 19
- level19_level_requirement: 84
- level19_dexterity_requirement: 80
- level19_intelligence_requirement: 80
- level19_stat_text: Gain a Ghost Shroud every 10.2 seconds
- level19_stat1_value: 10200
- level20: 20
- level20_level_requirement: 90
- level20_dexterity_requirement: 86
- level20_intelligence_requirement: 86
- level20_stat_text: Gain a Ghost Shroud every 10.1 seconds
- level20_stat1_value: 10100
- release_version: 0.1.0

Ghost Dance is a persistent buff skill. It periodically grants a stack of Ghost Shroud. Upon taking a hit, a stack of Ghost Shroud is consumed to recover energy shield based on your Evasion Rating.

## Skill functions and interactions
The character must be hit to lose a Ghost Shroud and to recover energy shield. Defensive mechanics that prevent a hit from occurring such as evasion also prevents the loss of Ghost Shrouds.

Block also prevents loss of Ghost Shrouds. Taking damage from blocked hits (e.g. through Glancing Blows) does not change this.

Self-hits will cause a Ghost Shroud to be lost normally. 

Unlike its Path of Exile counterpart, and contrary to the skill's description and stats (which are identical to POE1), the energy shield recovery does not occur after taking damage. Currently, the recovery applies inconsistently:
* If at full energy shield, a Ghost Shroud will be consumed, but no recovery will occur and the character takes the expected damage from the hit.
* If not at full energy shield, a Ghost Shroud is consumed and the recovery occurs immediately before taking damage, but both are considered simultaneous for loss calculations. It is not considered a mitigation/damage reduction effect. This means that even if no energy shield loss is visible or energy shield is higher after the hit (e.g. the recovery exceeds damage taken), it can still result in being inflicted with ailments from the damage taken, but will not cause recharge to be interrupted due to energy shield loss never actually occurring (i.e. going from a higher ES value to a lower ES value).

## Version history

- 0.5.0: The interval between gaining Ghost Shrouds is no longer a duration. It now has "Modifiers to Cooldown Recovery Rate also apply to Ghost Shroud gain frequency". It also now has "When Hit, lose a Ghost Shroud", and "Regenerate Energy Shield equal to 2% of your Evasion Rating per second if you have lost a Ghost Shroud Recently". Now Gains a Ghost Shroud every 11.7-10.1 seconds at Gem levels 4-20 (previously 7.6-6.1)

- 0.4.0: Ghost Dance: Now has Maximum 3 Ghost Shrouds at all gem levels (previously 3-5 at gem levels 1-20). Duration between gaining Ghost Shrouds is now 7.6-6.1 seconds (previously 3.85-3.05) at Gem levels 4-20. Quality now instead provides 0-20% increased Reservation Efficiency.

- 0.2.0: Fixed an issue where Ghost Dance Quality was incorrect.; Fixed a bug where Ghost Dance did not display the maximum number of Ghost Shrouds you could have on the gem.

- 0.1.1e: Fixed a bug with the Ghost Dance Skill not losing stacks on hit and not gaining stacks after weapon swapping in some cases.; ; This appears to have introduced a new undocumented change/bug that affected the functionality of Ghost Dance. See Mechanics.

- 0.1.0: Introduced to the game.
