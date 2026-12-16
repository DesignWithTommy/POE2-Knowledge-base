# Elemental Storm
source: https://www.poe2wiki.net/wiki/Elemental_Storm
last_edit: 2026-06-17T03:06:12Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Ascendancy active skills, Base items, Cold skill gems, Duration skill gems, Fire skill gems, Lightning skill gems, Orb skill gems, Spell skill gems, Trigger skill gems

- name: Elemental Storm
- gem_tags: Spell, AoE, Trigger, Lightning, Cold, Fire, Duration, Orb
- gem_tier: 0
- gem_description: Create a stationary Fire, Cold or Lightning storm at a target location for a duration, based on the highest Elemental Damage type for the Hit that Triggered the storm. Hits which do not deal Elemental Damage will not Trigger the storm.
- active_skill_name: Elemental Storm
- cast_time: 0.0
- static_cost_types: Mana
- quality_type1_stat_text: (0.5-10)% increased Cooldown Recovery Rate
- quality_type1_breakpoints: 2.0
- static_stored_uses: 1
- static_cooldown: 3
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- static_duration: 5
- stat_text: Cannot deal Critical Hits
Storm radius is 1.8 metres
Storm duration is 5 seconds
Enemies inside the storm are Hindered
Deals Damage every 0.25 seconds

Fire
Deals (2–55) to (3–82) Fire Damage

Lightning
Deals (1–16) to (3–89) Lightning Damage

Cold
Deals (1–42) to (2–63) Cold Damage
- level1: True
- level1_level_requirement: 0
- level1_cost_amounts: 8
- level2: True
- level2_level_requirement: 3
- level2_cost_amounts: 9
- level3: True
- level3_level_requirement: 6
- level3_cost_amounts: 10
- level4: True
- level4_level_requirement: 10
- level4_cost_amounts: 12
- level5: True
- level5_level_requirement: 14
- level5_cost_amounts: 13
- level6: True
- level6_level_requirement: 18
- level6_cost_amounts: 15
- level7: True
- level7_level_requirement: 22
- level7_cost_amounts: 17
- level8: True
- level8_level_requirement: 26
- level8_cost_amounts: 19
- level9: True
- level9_level_requirement: 31
- level9_cost_amounts: 21
- level10: True
- level10_level_requirement: 36
- level10_cost_amounts: 23
- level11: True
- level11_level_requirement: 41
- level11_cost_amounts: 26
- level12: True
- level12_level_requirement: 46
- level12_cost_amounts: 28
- level13: True
- level13_level_requirement: 52
- level13_cost_amounts: 31
- level14: True
- level14_level_requirement: 58
- level14_cost_amounts: 34
- level15: True
- level15_level_requirement: 64
- level15_cost_amounts: 37
- level16: True
- level16_level_requirement: 66
- level16_cost_amounts: 40
- level17: True
- level17_level_requirement: 72
- level17_cost_amounts: 43
- level18: True
- level18_level_requirement: 78
- level18_cost_amounts: 47
- level19: True
- level19_level_requirement: 84
- level19_cost_amounts: 51
- level20: True
- level20_level_requirement: 90
- level20_cost_amounts: 55
- drop_enabled: false
- drop_text: Granted by the Stormweaver ascendancy notable Tempest Caller.
- release_version: 0.1.0

Elemental Storm is a triggered spell granted by the Stormweaver ascendancy notable passive Tempest Caller.

## Skill functions and interactions
Elemental Storm can only be triggered by a spell crit that deals elemental damage. The resulting storm will deal either fire, cold, or lightning storm based on the highest damaging element in the preceding hit. The storm itself cannot crit, but can inflict elemental ailments.

The spell gains no benefit from Stormweaver's Multiplying Squalls since it has no limit. Instead, the total number of storms that can be active is based on the spell's cooldown and duration. Rapidly hitting spells that can crit multiple times per cast make the most of the short cooldown. The spell deals damage upon triggering and every 250ms thereafter.

In addition to dealing damage, the spell hinders enemies in its area.

Like all skills granted by passives, Elemental Storm gains its fifth support gem socket at player level 90.

Elemental Storm is considered an orb and not a storm.

## Version history

- 0.3.0: The base damage scaling of all player spell and secondary damage skills has been tweaked to scale better in the late game. Generally speaking, spells that do not have damage number changes called out below will have near-identical base damage at low levels, roughly 5% more damage at gem level 20, and roughly 20% more damage at gem level 30.; The Elemental Storm Skill granted by the Tempest Caller Notable Passive Skill has had its cooldown lowered to 3 seconds at all levels (previously 5).

- 0.2.0: Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.

- 0.1.1: Fixed a bug where the "Elemental Storm" Gem had the Physical Tag.

- 0.1.0d: Fixed a bug where the Elemental Storm skill granted by the Stormweaver's Tempest Caller Ascendancy Passive Skill could sometimes place the storm underneath you.

- 0.1.0: Introduced to the game.
