# Salvo
source: https://www.poe2wiki.net/wiki/Salvo
last_edit: 2026-06-26T02:36:44Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Dexterity support gems, Projectile support gems

- name: Salvo
- dexterity_percent: 100
- gem_tags: Support, Attack, Projectile
- gem_tier: 3
- support_gem_category: Additional Projectiles, Seal
- gem_description: Supports Attack Skills you use yourself which fire Projectiles, Sealing them over time. The Seals are broken when used, causing additional Projectiles to be fired. Projectiles from Supported Skills are fired in random directions. Cannot Support Skills which require Combo, have a Cooldown or which already gain Seals.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Supported Skills have a maximum of 6 Seals
Supported Skills gain a Seal every 1 second
Projectiles from Supported Skills are
fired in random directions
Supported Skills fire 1 additional Projectile per Seal broken
- level1: 1
- release_version: 0.2.0

Salvo is a support gem.

__TOC__

## Skill functions and interactions
For most ground-targeted area of effect skills, firing close to the player's own location will typically cause more area overlaps. This is most notable with projectiles that have a very short minimum distance, such as Gas Arrow or Explosive Shot.

## Version history

- 0.5.0: Unleash, Expand, Salvo, and Freezing Salvo Supports all now use the same concept of Seals, instead of each having their own version. This means standardised rules for Seals that will be consistent for all cases, resulting in some behaviour changes. Supports granting Seals now consistently all have the Seal category.; Freezing Salvo and Salvo Support previously had an extra restriction that the relevant skill could not gain Seals while you were performing that skill. This is no longer the case, bringing them into consistency with the other Seal mechanics.; Salvo Support Previously gave a Seal every 2 seconds, up to a maximum of 3, and provided 2 projectiles per Seal. It now gains a Seal every 1 second, up to a maximum of 6, providing one projectile per Seal.

- 0.2.0: Introduced to the game.
