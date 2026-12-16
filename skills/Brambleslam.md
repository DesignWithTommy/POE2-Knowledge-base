# Brambleslam
source: https://www.poe2wiki.net/wiki/Brambleslam
last_edit: 2026-12-09T16:04:36Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Hazard support gems, Melee support gems, Physical support gems, Plant support gems, Slam support gems, Strength support gems, Trigger support gems

- name: Brambleslam
- strength_percent: 100
- gem_tags: Support, Attack, AoE, Melee, Slam, Trigger, Physical, Hazard, Plant
- gem_tier: 5
- additional_skill_ids: TriggeredBrambleslamPlayer
- support_gem_category: Brambleslam
- gem_description: Supports Slam Skills. Supported Skills create Hazardous Brambles on the ground that activate after a duration. Enemies which come in contact with these thorns take damage and are Maimed. A maximum of 20 Brambles are allowed at one time. Does not modify Skills used by Minions or Totems.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Supported Slams create 3 Brambles

Brambles
Cooldown Time: 0.15 s
Hazardous thorns damage and Maim enemies with which they come in contact.
Attack Damage of this skill is 35% of Default Attack Damage
Increases and reductions to Thorns Damage apply to Hit Damage with this skill
Maim on Hit
80% less damage if destroyed within 0.5 seconds by something other than you
Bramble radius is 1 metre
Bramble duration is 8 seconds
- level1: True
- release_version: 0.3.0

Brambleslam is a support gem.

__TOC__

## Version history

- 1.0.0: The Triggered Skill no longer has Attack Damage of this skill is 35% of Default Attack Damage, instead now scaling with the level of the Supported Skill, dealing 50-109% Weapon Damage at level 20.; Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.4.0: Brambleslam is now a Strength Support gem (previously Dexterity).; Brambles, from Brambleslam, is now supportable by cooldown supports.

- 0.3.0: Introduced to the game.
