# Flammability
source: https://www.poe2wiki.net/wiki/Flammability
last_edit: 2026-05-06T20:05:22Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Item tables without results, Pages with broken skill links, Stubs

Flammability

Flammability is a debuff aligned with fire damage. It adds a chance for hits that deal fire damage to inflict ignite based on Flammability magnitude.

## Mechanics
The chance for hits to apply ignite depends on the total magnitude of all Flammability debuff stacks on the target, which itself is dependent on the amount of pre-mitigation fire damage dealt relative to the monster's ailment threshold. Each 1% Flammability magnitude grants 1% chance to Ignite per 5% of ailment threshold a hit deals, up to 100% Flammability magnitude. This can include other damage types if they can contribute to Ignite magnitude. Each stack of Flammability has an independent additive magnitude. Critical hits do not inherently apply ailments, but they do indirectly affect the Flammability magnitude and therefore the chance to ignite due to critical damage bonus affecting the damage dealt.

Effects which do not hit but ignite enemies as though they did (e.g. Incinerate or Ignited Ground) also inflict Flammability but cannot ignite targets until the target has at least 50% Flammability magnitude.

While Flammability is not an ailment, modifiers to ailment chance will affect Flammability magnitude.

Flammability lasts 8 seconds on enemies, and 4 seconds on players. Flammability can stack, and each instance of Flammability has its own timer.

Any stats which remove, consume, or grant immunity to ignite have the same effect for Flammability.

## Related passive skills
The following passive skills are related to flammability:

## Version history

- 0.3.0: Fire Damage no longer inherently has a chance to Ignite. Instead it inflicts Flammability on the enemy based on the damage dealt. Flammability is a debuff that lasts for 8 seconds on Monsters and grants all Fire Damage against the enemy (including the hit that applied Flammability) a chance to Ignite that enemy equal to their Flammability magnitude. Flammability lasts for 4 seconds on Players.; Multiple hits can stack up Flammability independently, meaning that a target being hit frequently and/or hard enough will consistently have 100% chance to be ignited.; Effects which don't Hit but Ignite targets as though they did (such as from Incinerate or Ignited Ground) also inflict Flammability, but are not able to ignite targets until the target has 50% Flammability.; Anything that removes, consumes or grants immunity to Ignite does the same for Flammability.
