# Dual wielding
source: https://www.poe2wiki.net/wiki/Dual_wielding
last_edit: 2026-12-09T18:40:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics

{{keyword infobox|DualWield}}
Dual wielding refers to the state of wielding a martial weapon in each hand.

__TOC__

## Mechanics
Dual wielding refers to having martial weapons equipped in both hand slots. Caster weapons, spears, and flails cannot be dual wielded. In addition, both weapons must be the same item class. This limits dual wielding to maces, swords, axes, and daggers. Being unarmed with both weapon slots empty does not count as dual wielding.

Dual-wielding does not provide any inherent stat bonuses.

Dual-wielding one-handed swords grants access to the {{sl|Parry}} skill. Parry will only be granted if you have a one-handed sword in the off-hand.

If both weapons can be used by a skill, the hand used may alternate, or both hands may be used for a combined single damage hit. The specific interaction will be determined by the skill itself. In the case that both hands are used simultaneously, each hand will perform its own separate hit. Skills which use both weapons simultaneously will use the average attack speed of both weapons.

Triggered skills that trigger off of a weapon hit will use the weapon that triggered the hit, or alternate between hands if they aren't triggered by a weapon hit. 

If one of the equipped weapons is incompatible with the skill's requirements, only the compatible weapon will be used.

It is possible to dual wield two-handed axes, maces, and swords with {{psl|Giant's Blood}} or The Bringer of Rain. They can also be dual wielded with their one-handed counterparts.

## Related passive skills
The following passive skills are related to dual wielding:

{{Query base passive skills
|where= passive_skill_stats.id LIKE "%dual_wield%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* While dual wielding, attacks that hit with both weapons in a single use will always use the average attack speed of both weapons. This was previously inconsistent between skills. Skills that alternate weapons between uses still take the attack speed of the individual weapon being used.
* When dual wielding, triggered attacks that are triggered by a weapon hit now consistently use that weapon's damage, and other triggered attacks now consistently alternate weapons.
* Clarified dual wielding behaviour wording in various places to explicitly state that the default behaviour for skills while dual wielding is to alternate weapons on each attack, and that skills which instead hit with both weapons while dual wielding perform two separate hits, not a single combined hit.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
