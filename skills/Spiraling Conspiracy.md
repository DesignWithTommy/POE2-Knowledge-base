# Spiraling Conspiracy
source: https://www.poe2wiki.net/wiki/Spiraling_Conspiracy
last_edit: 2026-12-11T23:14:38Z
categories: AoE skill gems, Base items, Chaos skill gems, Duration skill gems, Intelligence skill gems, Minion skill gems, Pages with broken item links, Persistent skill gems, Physical skill gems

- name: Spiraling Conspiracy
- intelligence_percent: 100
- gem_tags: Minion, Persistent, AoE, Physical, Chaos, Duration
- gem_tier: 0
- gem_description: A flock of mist ravens circle you, dealing damage over time in an area. Their numbers are bolstered by slain foes, or in the Presence of dangerous enemies, but the flock as a whole is considered a single minion. You can Command some of them to take flight, leaving the flock to assail your enemies.
- active_skill_name: Spiraling Conspiracy
- cast_time: 1
- static_cost_types: Mana
- quality_type1_stat_text: Raven Flock's Skills have (0-20)% increased Area of Effect
- static_cost_amounts: 0
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 75
- stat_text: A Raven joins the Flock every (1.05-2) seconds while a Rare or Unique enemy is in your Presence
A Raven joins the Flock for every 1 total Power of enemies slain by you or your Minions
- level1: True
- level1_level_requirement: 0
- drop_enabled: false
- drop_text: Granted as an inherent weapon skill from The Raven's Flock.
- release_version: 0.5.0

Spiraling Conspiracy is a minion skill granted by equipping The Raven's Flock. It creates a flock of ravens that continuously deal chaos and physical damage over time.

## Skill functions and interactions
Raven Flock (internally known as "Raven Conspiracy") is considered a single persistent minion, though it can have a variable number of actual Ravens up to a maximum of 30, trackable via a buff counter. Each additional Raven also grants the Flock 5% more damage and 5% more area of effect. 

Ravens join the flock after the user or their minions kill an enemy (based on enemy Power), or periodically when a rare or unique enemy is in the user's presence.

The damage over time itself is considered a minion's aura, and deals approximately 4x as much chaos DoT as physical DoT (datamined as 3364.6 chaos DoT and 841.2 physical DoT per second). It has a base radius of 2 metres. This aura does not hit.

This skill also has a Command skill, Mad Flight, which departs 10 Ravens and creates two mirrors with a base width of 2.2m and a distance apart of 7m. Ravens will then fly between the two mirrors, hitting enemies every 0.12 seconds within this rectangular area for a base duration of 5 seconds. The hit rate does not scale with skill speed. Raven hits are considered minion area attack damage, and inherently deals 450% more attack damage with 70% of physical damage converted to chaos damage. It has a cooldown of 10 seconds.

## Version history

- 1.0.0: The Raven's Flock Unique Staff now describes the number of Ravens that can join your Flock.

- 0.5.0: Introduced to the game.
