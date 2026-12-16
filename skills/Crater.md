# Crater
source: https://www.poe2wiki.net/wiki/Crater
last_edit: 2026-12-09T16:12:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Duration support gems, Fire support gems, Melee support gems, Strength support gems, Trigger support gems

- name: Crater
- strength_percent: 100
- gem_tags: Support, Attack, AoE, Melee, Trigger, Fire, Duration
- gem_tier: 2
- additional_skill_ids: TriggeredCraterPlayer
- support_gem_category: Crater
- gem_description: Supports Melee Skills that leap into the air, causing them to create Fissures when you land. Cannot Support Totem Skills, and does not modify Skills used by Minions.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Supported Skills create 3 Fissures on landing

Fissures
Creates multiple Fissures when landing with Supported Skill.
Converts 80% of Physical Damage to Fire Damage
Attack Damage of this skill is 35% of Default Attack Damage
Fissure length is 1.5 metres
Fissure duration is 6 seconds
Limit 9 Fissures allowed
- level1: True
- release_version: 0.3.0

Crater is a support gem.

__TOC__

## Version history

- 1.0.0: The Triggered Skill no longer has Attack Damage of this skill is 35% of Default Attack Damage, instead now scaling with the level of the Supported Skill, dealing 50-109% Weapon Damage at level 20.; Fissures now last for 10 seconds (previously 6).; Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.3.0: Introduced to the game.
