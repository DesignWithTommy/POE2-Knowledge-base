# Ignite
source: https://www.poe2wiki.net/wiki/Ignite
last_edit: 2026-12-08T16:25:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Pages with broken skill links

Ignite

Ignite is a damaging ailment that deals fire damage over time. Skills that deal fire damage over time deal ignite damage. Fire damage hits have chance to apply ignite based on the magnitude of Flammability on the target.

__TOC__

## Mechanics
Ignite deals 20% of a hit's fire damage dealt (before mitigation and damage taken modifiers) as fire damage over time per second, lasting 5 seconds. This percentage is affected multiplicatively by ailment effect/magnitude.

Because the damage ignites deal is not modified by player damage, and instead only modified by ignite magnitude and enemy resistances, ignites mostly depend upon the source which created the ignite to determine the ignite's damage output. The damage an ignite deals can still be indirectly modified by increasing the original source of damage which contributed to the ignite.

Ignite does not stack; each instance of ignite has an independent duration and only the highest damage instance of ignite will deal damage.

Ignite does not double-dip on enemy resistance. Ignite is applied before resistance is calculated for the igniting hit, then resistance is applied to both the hit and the ignite separately.

### Flammability

The chance for hits to apply ignite depends on the total magnitude of all Flammability debuff stacks on the target, which itself is dependent on the amount of pre-mitigation fire damage dealt relative to the monster's ailment threshold. Each 1% Flammability magnitude grants 1% chance to Ignite per 5% of ailment threshold a hit deals, up to 100% Flammability magnitude. This can include other damage types if they can contribute to Ignite magnitude. Each stack of Flammability has an independent additive magnitude.

Effects which do not hit but ignite enemies as though they did (e.g. Flame Wall or Ignited Ground) also inflict Flammability but cannot ignite targets until the target reaches at least 50% Flammability magnitude. Non-ignite fire damage over time does not inflict Flammability.

Any stats which remove, consume, or grant immunity to ignite have the same effect for Flammability.

### Igniting aura effects
Igniting aura-like effects, such as Ignited ground or ignite proliferation, does not re-apply an ignite until the effect re-applies flammability after a fixed interval after the previous ignite expires (approximately 0.25 seconds). This prevents ignites from being re-applied continuously without downtime.

### Compounding ignite
CompoundIgnite
Certain skills (e.g. Incinerate, Flame Breath) causes ignite inflicted by the skill to compound. If the skill ignites an enemy already ignited by the same skill, the old instance of ignite is removed and the magnitude of the newly applied ignite gets multiplied by the number of times the ignite has been compounded.

## Related passive skills
The following passive skills are related to ignite:

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:

### Ascendancy passive skills
The following Ascendancy passive skills are related to ignite:

### Keystones
The following keystones are related to ignite:

## Version history

- 1.0.0: The base duration of Ignite is now 5 seconds (previously 4 seconds).; Ignites inflicted by skills supported by Wildfire, and other similar effects, now spread every 0.5 seconds (from 1 second).

- 0.4.0: Igniting aura effects, including Ignited Ground, no longer apply infinite ignites. Instead they apply regular ignites with standard duration, and will reapply them after they expire the next time the aura applies flammability to that target (the same as if Ignite had been removed from the target).

- 0.3.0: Fire Damage no longer inherently has a chance to Ignite. Instead it inflicts Flammability on the enemy based on the damage dealt. Flammability is a debuff that lasts for 8 seconds on Monsters and grants all Fire Damage against the enemy (including the hit that applied Flammability) a chance to Ignite that enemy equal to their Flammability magnitude. Flammability lasts for 4 seconds on Players.; Multiple hits can stack up Flammability independently, meaning that a target being hit frequently and/or hard enough will consistently have 100% chance to be ignited.; Effects which don't Hit but Ignite targets as though they did (such as from Incinerate or Ignited Ground) also inflict Flammability, but are not able to ignite targets until the target has 50% Flammability.; Anything that removes, consumes or grants immunity to Ignite does the same for Flammability.; These changes do not affect how ignite itself functions or is calculated once it has been applied.; These changes also apply to any other non-fire damage that becomes capable of igniting, and to enemies. Some enemies deal non-ignite fire damage over time, which is not affected by these changes.

- 0.2.0e: Spreading ignites, such as from Wildfire Support or the Cracklecreep Unique Ring, now occurs after a 1 second delay (previously 2 seconds).

- 0.1.0: Introduced to the game.
