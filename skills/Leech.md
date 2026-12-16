# Leech
source: https://www.poe2wiki.net/wiki/Leech
last_edit: 2026-06-03T20:00:15Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Item tables without results, Pages with broken skill links, Resources

Leech
LifeLeech
ManaLeech
EnergyShieldLeech

Leech recovers an amount of life, mana, or energy shield over time based on hit damage taken by an enemy. 

__TOC__

## Mechanics
Leech is calculated as a percentage of damage matching the leech damage type the enemy takes from a hit, which is then recovered at that rate over time. Leech stacks last for 1 second by default. There is no limit to the number of leech instances that can be on the user at a time, but only the instance with the highest recovery rate will be active at a time.

All leech stacks for a given resource are removed early when the unreserved resource is filled. For example, life leech is removed at 100% of maximum life by default, 150% with Couture of Crimson (max overflowed life), or 75% of life if 25% is reserved (e.g. via Beidat's Gaze). Note that it is not necessarily when it reaches "full life" (or other resource equivalents).

If a hit would deal more than 40,000 total damage, the leech instance will treat it as if only 40,000 damage was dealt for purposes of Leech calculation. At this point, further increases to damage will stop contributing towards leech recovery. The values of each damage type in the hit are scaled down evenly to reach this limit.

### Leech resistance
Leech resistance is a hidden stat found on monsters approaching late game that reduces recovery from leech. Leech resistance is based on the monster level of a monster and scales linearly. 

### Instant leech
Certain effects that causes a portion or all of leech to be instant will recover that percentage of the amount leeched, then the rest of the leech will provide recovery over the remaining duration (For example, if you recover 1000 life from leech and 20% of your life leech instant, you will instantly recover 200 life then the remaining 800 will be recovered over 0.8 seconds).

## Passive skills
The following passive skills are related to leech:

### Ascendancy passive skills
The following Ascendancy passive skills are related to leech:

### Keystones
The following Keystones are related to leech:

## Version history

- 0.5.0: Only a single Leech instance per resource (Life, Mana, or Energy Shield) can apply at a time. When multiple Leech instances are active, only the one with the highest recovery rate will recover you until it expires, after which the next-highest recovery rate instance will apply.; There is now a limit on the maximum amount of damage a hit can be considered to deal for Leech. Hits that deal less than 40,000 total damage are unaffected, but if a hit would deal more than 40,000 total damage, it is treated as dealing only 40,000 damage for purposes of Leech calculation. The values of each damage type in the hit are scaled down evenly to reach this limit. This means that extremely high-damage hits stop improving Leech past a certain point, but increasing your leech percentage will always increase the amount of the resource you are gaining.; Monster Leech resistance now starts at a later level, and values are lower at every level. All monster rarities now have the same amount of Leech resistance.

- 0.1.0d: Leech has been buffed.

- 0.1.0: Introduced to the game.
