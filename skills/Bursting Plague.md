# Bursting Plague
source: https://www.poe2wiki.net/wiki/Bursting_Plague
last_edit: 2026-12-09T16:32:24Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Chaos support gems, Dexterity support gems, Physical support gems, Trigger support gems

- name: Bursting Plague
- dexterity_percent: 100
- gem_tags: Support, AoE, Trigger, Physical, Chaos
- gem_tier: 2
- additional_skill_ids: PlagueBurstPlayer
- support_gem_category: Bursting Plague
- gem_description: Supports skills that can Poison enemies, causing Poisoned enemies to gain Plague over time and explode in a Plague Burst on death. Cannot support the skills of Minions.
- static_cost_multiplier: 120
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Support
Poison from Supported Skills also adds 100% of Damage per Second to Enemy as Plague, up to a maximum of 20% of Enemy's maximum Life

Plague Burst
Cooldown Time: 0.10s
Triggered when an enemy Poisoned by a supported skill dies, dealing Physical damage around them based on the built-up Plague.
+5% to Critical Hit Chance
Deals Physical Damage equal to 100% of Plague on Triggering Enemy
Has up to 100% more Area of Effect at maximum Plague
Burst radius is 1.8 metres
- level1: True
- release_version: 0.1.0

Bursting Plague is a support gem.

__TOC__

## Version history

- 1.0.0: Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.4.0: Plague Burst, from Bursting Plague, is now supportable by cooldown supports.

- 0.3.0: Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.

- 0.2.0g: Bursting Plague now adds 100% of damage per second from Poison as Plague (previously 200%). It now stores up to a maximum of 20% of the Enemy's maximum Life as Plague (previously 10%).

- 0.2.0: Bursting Plague's Triggered Plague Burst now has a base Critical Chance of 5%.

- 0.1.0: Introduced to the game.
