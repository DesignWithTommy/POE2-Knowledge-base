# Melee
source: https://www.poe2wiki.net/wiki/Melee
last_edit: 2026-11-03T14:06:48Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Combat mechanics, Gem tags, Terminology

{{Keyword infobox|Melee}}
Melee generally refers to one of two things:
* A playstyle defined by a set of skills (usually attacks) performed while either unarmed (meaning to have no weapon equipped), or with a martial weapon, where your character either performs an attack at a target within your strike distance, or performs a slam on the ground to hit all enemies within the slam's area of effect.
* A gem tag denoting skills that use the aforementioned melee playstyle

__TOC__
## Melee weapon types
{| class="wikitable sortable"
! Weapon class !! H !! Martial !! Dual Wield !! Off-hand !! Strength !! Dexterity !! Intelligence
|-
| Maces || 1/2 || {{yes}} || {{yes}} || Mace, Shield/Foci, Sceptre || 100% || 0% || 0% 
|-
| Axes || 1/2 || {{yes}} || {{yes}} || Axe, Shield/Foci, Sceptre || 75% || 25% || 0% 
|-
| Flails || 1 || {{yes}} || {{no}} || Shield/Foci, Sceptre || 75% || 0% || 25% 
|-
| Swords || 1/2 || {{yes}} || {{yes}} || Sword, Shield/Foci, Sceptre || 50% || 50% || 0% 
|-
| Spears || 1 || {{yes}} || {{no}} || Shield/Foci, Sceptre || 25% || 75% || 0% 
|-
| Claws || 1 || {{yes}} || {{yes}} || Claw only || 0% || 100% || 0% 
|-
| Quarterstaves || 2 || {{yes}} || {{no}} || {{n/a}} || 0% || 75% || 25%
|-
| Daggers || 1 || {{yes}} || {{yes}} || Dagger, Shield/Foci, Sceptre || 0% || 50% || 50%
|-
|}

Melee skills are limited to specific martial weapons, meaning that bows, crossbows, sceptres, staves, traps, and wands cannot be used for melee skills. Any specific melee skill will generally be limited to one weapon type- for example, Ice Strike requires the use of a quarterstaff.

## Terminology
### Strike
{{main|Strike}}
Strike refers to a subset of melee attacks, characterized by swinging your weapon at the target. Strikes either target a single enemy or all enemies within a swing.

#### Combo
{{main|Combo}}
Combo is a counter that tracks the number of melee strikes landed by the character in the last 8 seconds. Some skills can only be activated by achieving a certain combo count. Final Strike is the final hit of a combo.

### Slam
{{main|Slam}}
Slam refers to a subset of melee attacks, characterized by hitting the ground with your attack. Slams affect enemies within a radius and hence always have the AoE tag and are often good for crowd control.

## Related skills
The following skills have the Melee gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Melee")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Melee")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Melee")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Melee Attacks can now only apply Splash Damage once per damaging area. Some Attacks create multiple damaging areas during use. For example, Whirling Assault creates multiple damaging areas around you as you move.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Melee skill}}
