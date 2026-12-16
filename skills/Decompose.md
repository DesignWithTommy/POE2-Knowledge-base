# Decompose
source: https://www.poe2wiki.net/wiki/Decompose
last_edit: 2026-12-09T16:16:26Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Base items, Chaos skill gems, Duration skill gems, Fire skill gems, Intelligence skill gems, Item granted skills, Spell skill gems

- name: Decompose
- intelligence_percent: 100
- gem_tags: Spell, AoE, Fire, Chaos, Duration
- gem_tier: 0
- gem_description: Consume a Corpse to create a cloud of flammable Poisonous gas. Any Burning effects or Detonator skills will explode the gas cloud, creating a fiery explosion.
- active_skill_name: Decompose
- cast_time: 0.8
- static_cost_types: Mana
- quality_type1_stat_text: +(0.05-1) seconds to Cloud duration
- static_cost_amounts: 0
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Poison Cloud
Limit 6 Poison Clouds
Poisons enemies as though dealing Chaos damage equal to 10% of Corpse's maximum Life
Gains +20% more Radius per second, up to a maximum of +80%
Cloud radius is 1.6 metres
Cloud duration is 4 seconds

Explosion
Critical Hit Chance: 8.00%
Cloud radius is 1.6 metres
Cloud duration is 4 seconds
Deals (11–352) to (17–529) Fire Damage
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
- drop_enabled: false
- drop_text: Granted as an inherent skill from Acrid Wand and Corpsewade.
- release_version: 0.1.0

Decompose is a spell skill granted as the inherent weapon skill of an Acrid Wand, as well as by the unique item Corpsewade which triggers it on each step. This skill causes nearby corpses to release an expanding poison gas cloud that deals damage based on the corpse's maximum life. The gas clouds can be detonated with burning damage to create a fiery explosion.

## Skill functions and interactions
* Gas clouds are considered to be a ground effect.
* Has a limit of 6 Poison Clouds, this however can be bypassed with the Persistent Ground support gem.
* The skill applies Poisons through Fake Hits.

## Version history

- 1.0.0: Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.3.0: The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game.; The following skills found as inherent skills on Wands and Staves now deal approximately 12% more Damage from skill level 11 onwards: Bone Blast, Chaos Bolt, Decompose, Firebolt, Freezing Shards, Lightning Bolt, Power Siphon, and Solar Orb.

- 0.2.0: Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.; Decompose, the Skill granted by the Corpsewade Unique Boots, now causes the Poison Cloud to poison enemies as though dealing Chaos damage equal up to 10% of Corpse's Maximum Life at Gem levels 1-20 (previously 30-39.5%).; Gas Arrow, Gas Grenades and Decompose now have a limit of 6 Poison Clouds.; Skills with Expanding ground effects were unintentionally scaling radius over time instead of area of effect. They still scale the radius, though we have updated the descriptions and lowered the values on many of the affected skills:; ; The Poison Cloud on Gas Arrow, Gas Grenade and Decompose now gain 20% more Radius per second, up to a maximum of 80% (all previously 50%, up to a maximum of 200%).

- 0.1.0: Introduced to the game.
