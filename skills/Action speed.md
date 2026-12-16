# Action speed
source: https://www.poe2wiki.net/wiki/Action_speed
last_edit: 2025-12-30T11:06:35Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Pages with broken skill links, Stubs

{{Stub}}
{{Distinguish|Skill speed|Movement speed}}

Action speed is a stat that affects the total time it takes for an entity to complete an animation.

__TOC__

## Mechanics
Action speed is an overall multiplier affecting all animations including:

* Non-instant movement
* Skills with a use time
* Creating a portal
* Interacting with certain interactables like levers
* Recovering from heavy stun animations

Non-specific slow effects affect action speed, and are always multiplicative with each other. This includes:

* Chill
* Temporal Chains
* Zarokh's hourglass skill

When action speed is set to 0, no non-instant actions can be performed.

Conversely, reversed action speed (e.g. reverse chill with Sierran Inheritance) acts as a more multiplier to action speed.

### Slow effect penalties
The effect of slow is innately diminished based on enemy rarity:

* 15% less Slow effect on Magic monsters
* 30% less Slow effect on Rare monsters
* 50% less Slow effect on Unique monsters

Additionally, Slows have 10% less effect on all monsters for each player in the area beyond the first, up to 50% less with a party of six.

## Related unique items
{{Drop enabled unique item table
|where= (items.stat_text LIKE "%action speed%"
OR items.stat_text LIKE "%slow%"
OR items.stat_text LIKE "%effect of chill%"
OR items.stat_text LIKE "%chill%magnitude%"
) AND items.name NOT LIKE "The Three Dragons"
AND items.stat_text NOT LIKE "%slower start of%Recharge%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
* Pathfinder's Relentless Pursuit

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
