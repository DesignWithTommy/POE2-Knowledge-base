# Caltrops
source: https://www.poe2wiki.net/wiki/Caltrops
last_edit: 2026-12-10T00:39:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Dexterity support gems, Duration support gems, Hazard support gems, Projectile support gems, Trigger support gems

- name: Caltrops
- dexterity_percent: 100
- gem_tags: Support, Attack, AoE, Projectile, Trigger, Duration, Hazard
- gem_tier: 3
- additional_skill_ids: TriggeredCaltropsPlayer
- support_gem_category: Caltrops
- gem_description: Supports Ranged Spear Attacks. Supported Skills create Caltrops when Projectiles they create reach the end of their flight.
- static_cost_multiplier: 120
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Support
Projectiles from Supported Skills trigger Caltrops when they reach the end of their flight

Caltrops
Attack Time: 0.00 sec
Critical Hit Chance: 5.00%
Increases and reductions to Thorns Damage apply to Hit Damage with this skill
Maim on Hit
Caltrop radius is 0.5 metres
Caltrops land within a 3 metre radius of Projectile impact
Creates 1 Caltrop
Caltrop duration is 8 seconds
Deals 60% of your Dexterity as Physical Damage on Hit
- level1: True
- release_version: 0.2.0

Caltrops is a support gem.

__TOC__

## Skill functions and interactions
Caltrops damage scales with applicable generic damage modifiers, including damage with spears.

## Version history

- 1.0.0: The Triggered Skill no longer has Attack Damage of this skill is 75% of Default Attack Damage, instead now scaling with the level of the Supported Skill, dealing 75-234% of Weapon Damage at level 20.; Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 1.0.0: Fixed a bug where Caltrops damage could not be scaled.

- 0.2.0: Introduced to the game.
