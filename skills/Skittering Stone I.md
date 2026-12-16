# Skittering Stone I
source: https://www.poe2wiki.net/wiki/Skittering_Stone_I
last_edit: 2026-12-09T16:36:24Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Duration support gems, Minion support gems, Physical support gems, Strength support gems, Trigger support gems

- name: Skittering Stone I
- strength_percent: 100
- gem_tags: Support, Minion, Trigger, Physical, Duration
- gem_tier: 2
- additional_skill_ids: TriggeredSkitteringStonePlayer
- support_gem_category: Skittering Stone
- gem_description: Supports Skills which create shatterable earthen objects. After killing enough Enemies in range of these objects, they will shatter, releasing skittering stone Minions.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: After 5 Enemies are killed within 4 metres of objects created by Supported Skills, they will shatter and Trigger Skittering Stones

Skittering Stones
Creates Skittering Stone Minions from shattered objects created by Supported Skill.
Minions from this skill have 1% increased Damage per 1 of your Strength
Creates 1 Skittering Stone
Level of Minions is based on Level of Triggering Skill
Minion duration is 10 seconds
Limit 8 Skittering Stones
- level1: True
- release_version: 0.3.0

Skittering Stone I is a support gem.

__TOC__

## Version history

- 1.0.0: Skittering Stone Minions now have a duration of 20 seconds (previously 10).; Each Earthen Formation created by Supported Skills now Triggers Skittering Stones when shattered (previously after killing 5 Enemies).; The Minion behaviour has been improved, allowing them to aggro onto enemies more consistently.; Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.3.0: Introduced to the game.
