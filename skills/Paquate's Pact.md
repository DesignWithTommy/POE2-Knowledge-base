# Paquate's Pact
source: https://www.poe2wiki.net/wiki/Paquate%27s_Pact
last_edit: 2026-12-09T16:40:05Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Duration support gems, Lineage support gems, Physical support gems, Strength support gems, Trigger support gems, Warcry support gems

- name: Paquate's Pact
- drop_level: 65
- required_level: 65
- strength_percent: 100
- gem_tags: Support, Lineage, Warcry, Trigger, Physical, Duration
- gem_tier: 0
- support_gem_category: Corrupting Cry
- flavour_text: The water used to cool the Locus of Corruption ran red
as blood, bright as flame, and bubbled with strange heat.
"Drink," he offered. "Suffuse your flesh with power!"
- gem_description: Supports Warcries, Triggering Twisted Pact to inflict Corrupted Blood on enemies in their area of effect, at the cost of your Life.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Supported Skills Cost 10% of maximum Life for each time they have been used or Triggered Recently, up to a maximum of 30%
Supported Skills Trigger Twisted Pact for each enemy in range

Twisted Pact
Level: (1-20)
This Skill will copy the Level of the Gem it is Socketed in
Cost: 0 Mana
Covers the target in large quantities of Corrupted Blood which severely damages them.
Inflicts 5 Corrupted Blood Debuffs
Corrupted Blood deals (7-339.1) Physical damage per second
Corrupted Blood duration is 5 seconds
- level1: True
- drop_text: Drops from Anomaly bosses Ytzara, Blood Oracle and Maztli, Flesh-Shaper in Sealed Vault.
- release_version: 0.3.0

Paquate's Pact is a lineage support gem.

__TOC__

## Version history

- 1.0.0: Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.5.0: Paquate's Pact: No longer causes the supported skill to inflict Corrupted Blood, but instead it triggers a skill which inflicts Corrupted Blood, scaled by the level of the gem it is socketed into. No longer has Lose 2% of maximum Life per Corrupted Blood inflicted by Supported Skills. Instead, it now has Supported Skills Cost 10% of maximum Life for each time they've been used Recently, up to a maximum of 30%.

- 0.3.0: Introduced to the game.
