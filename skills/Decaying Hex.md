# Decaying Hex
source: https://www.poe2wiki.net/wiki/Decaying_Hex
last_edit: 2026-12-09T16:33:38Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Base items, Chaos support gems, Curse support gems, Duration support gems, Intelligence support gems, Trigger support gems

- name: Decaying Hex
- intelligence_percent: 100
- gem_tags: Support, Trigger, Chaos, Duration, Curse
- gem_tier: 3
- support_gem_category: Decaying Hex
- gem_description: Supports Curse skills. Supported skill Trigger Profane Decay on each target they curse to inflict a damaging Debuff.
- static_cost_multiplier: 130
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Support
Supported Skills trigger Profane Decay on each target Cursed

Profane Decay
Level: (1-20)
This Skill will copy the Level of the Gem it is Socketed in
Cost: 0 Mana
Cast Time: 1.00 sec
Inflicts Decay on the target, dealing Chaos Damage over time
Decay deals (5.9-287) Chaos damage per second
Decay duration is 8 seconds
- level1: True
- release_version: 0.1.0

Decaying Hex is a support gem.

__TOC__

## Skill functions and interactions
Decay is a damaging debuff that deals chaos damage over time. It is not a skill or ailment, and it is not a skill effect for the purpose of modifiers to Skill Effect Duration.

Decaying Hex scales with modifiers related to chaos damage and curse modifiers, but does not currently reflect this in the tooltip. It does not currently scale with curse duration.

Curses socketed in the Blasphemy meta gem that are supported by Decaying Hex do not apply the Decay debuff.

## Version history

- 1.0.0: Profane Decay now instead applies a non-damaging Debuff that inflicts Decay over Time (previously dealt Chaos Damage over Time).; Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.5.0: Decaying Hex: No longer causes the supported Curse to inflict Decay, instead it triggers a skill which inflicts Decay, scaled by the level of the gem it is socketed into.

- 0.2.0: The Decay debuff from Decaying Hex Support now uses a more appropriate visual effect and displays below the enemy's life bar.; Decaying Hex now causes Supported Skills to inflict Decay, dealing 100% of Intelligence as Chaos damage per second for 8 seconds (previously 60%).

- 0.1.0e: The Decaying Hex Support now deals 60% of Intelligence as Chaos Damage per Second (from 30%).

- 0.1.0: Introduced to the game.
