# Slow
source: https://www.poe2wiki.net/wiki/Slow
last_edit: 2026-06-19T03:34:24Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Item tables without results, Pages with broken skill links

{{Keyword infobox|Slow}}
Slows are a debuff effect that cause actions to take longer. Slows can apply to a specific stat, such as movement speed; if otherwise unspecified, it affects action speed (animations). Slow effects are always multiplicative with each other.

__TOC__

## Mechanics
Slows are always multiplicative with each other.

{{Keyword infobox|SlowMagnitudeModifier}}
The effect of slow is innately diminished based on enemy rarity:

* 15% less Slow effect on Magic monsters
* 30% less Slow effect on Rare monsters
* 50% less Slow effect on Unique monsters

Monsters cannot be slowed below 25% of their base speed.

Additionally, Slows have 10% less effect on all monsters for each player in the area beyond the first, up to 50% less with a party of six.

Pathfinder's Relentless Pursuit Ascendancy Notable provides unaffected by action speed slows.

## Related effects
* Chill
** Chilled ground
* Maim
* Hinder
* Covered in Oil
** Oil ground
* Jagged ground
* Whirlwind
* Temporal Chains
* Temporal Bubble
* Gruelling Madness

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%slow%" AND items.stat_text NOT LIKE "%slower%" AND items.stat_text NOT LIKE "%slowly%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%slow%" AND items.stat_text NOT LIKE "%slower%" AND items.stat_text NOT LIKE "%slowly%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%slow%" AND items.stat_text NOT LIKE "%slower%" AND items.stat_text NOT LIKE "%slowly%")
}}

## Related unique items
The table below lists unique items that are related to slow:

{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%slow%" AND items.stat_text NOT LIKE "%slower start of Energy Shield Recharge%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to slow:

### Slow magnitude
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%slow_magnitude_+%"
}}

### Slowing potency of debuffs on you
{{Query base passive skills
|where=passive_skill_stats.id = "base_slow_potency_+%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to slow:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%slow%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0d|
* Updated the Slow keyword to state monsters cannot be slowed below 25% of their base speed.
}}
{{Version history table row|0.3.0|
* Monsters cannot be slowed below 75% of their base speed. {{Undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
