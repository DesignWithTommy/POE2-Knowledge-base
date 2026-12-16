# Doedre's Undoing
source: https://www.poe2wiki.net/wiki/Doedre%27s_Undoing
last_edit: 2026-12-09T16:15:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Chaos support gems, Curse support gems, Intelligence support gems, Lineage support gems, Spell support gems, Trigger support gems

- name: Doedre's Undoing
- drop_level: 65
- required_level: 65
- intelligence_percent: 100
- gem_tags: Support, Lineage, Spell, AoE, Trigger, Chaos, Curse
- gem_tier: 0
- additional_skill_ids: TriggeredCurseZoneHazardExplosionPlayer
- support_gem_category: Cursed Ground
- flavour_text: "Let the meat show us the way. Hail the meat, praise the
meat. The meat is both debasement and divinity alike. The
meat shall lead us down the path to true enlightenment."
- gem_description: Supports Curse Skills. Supported Curse Skills create an area which Curses Enemies within it, and spawns Witchtoads in that area. Witchtoads leap at enemies that get close, and seek out Cursed enemies with higher aggression. Dark Consequences will be Triggered when they hit enemies with their leap, violently exploding the Witchtoad.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Support
Supported Skills create Cursed Ground
Enemies on the Cursed Ground from a Supported Skill are Cursed while within it
Each Cursed Ground area from Supported Skill spawns a Witchtoad every 0.25 seconds, up to a Limit of 4
Limit 2 areas of Cursed Ground

Dark Consequences
Explodes a Witchtoad to deal spell damage in an area.
Level: (1-20)
This Skill will copy the Level of the Gem it is Socketed in
 Cost: 0 Mana
Cast Time: 1.00 sec
Critical Hit Chance: 7.00%
Deals (5-186) to (10-345) Chaos Damage
Explosion radius is1.6 metres
This skill is Triggered when Witchtoads leap at enemies
- level1: True
- release_version: 0.3.0

Doedre's Undoing is a lineage support gem.

__TOC__

## Skill functions and interactions
The damage scales based on the Level of the socketed Curse Gem.
A level 20 curse skill will deal 186 - 345 Chaos damage.

By default, triggered Dark Consequences costs no mana, but mana costs can be added by effects such as Archmage, requiring those costs to be paid every time the skill triggers.

## Version history

- 1.0.0: Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.5.0: Doedre's Undoing: No longer causes Cursed Ground created by Supported Skills to become Hazards. Now causes Cursed Ground created by Supported Skills to spawn Witchtoads on an interval which seek out enemies and explode, dealing Chaos damage.

- 0.4.0: Doedre's Undoing now scales based on the Supported Curses Level, rather than Intelligence.

- 0.3.0b: Doedre's Dark Design, triggered by the Doedre's Undoing Support, now deals Spell Damage instead of Secondary Damage.; Added "Spell" gem tag.

- 0.3.0: Introduced to the game.
