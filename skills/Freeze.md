# Freeze
source: https://www.poe2wiki.net/wiki/Freeze
last_edit: 2026-12-09T22:34:40Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Articles with missing files, Pages with broken skill links

{{Keyword infobox|Freeze}}
{{Keyword infobox|Frozen}}
Freeze or frozen is a non-damaging cold ailment that causes targets to be unable to act by fully slowing their action speed and immobilising them. Monsters killed while frozen will shatter, leaving behind no corpse.

__TOC__

## Mechanics
Freeze reduces action speed to 0, preventing movement and usage of skills. The duration of freeze depends on the damage taken by the enemy after mitigation relative to the enemy's ailment threshold. 

If a hit that can freeze fails to do so due to not reaching the minimum ailment threshold, it will instead add to a counter called Freeze Buildup. When freeze buildup reaches or exceeds 100%, it will apply a fixed duration freeze to the target, then reset the counter to 0%.

Each time a boss monster is frozen either directly or by accumulating freeze buildup, its ailment threshold against freeze increases. This value decreases over time to its base value.

Freeze can be consumed on enemies multiple times before the immobilisation is removed. By default, Normal and Magic Enemies can have their Freeze consumed a single time, Rare enemies can have their Freeze consumed twice, and Unique monsters three times. Enemies with a Debuff consumed this way will not become immune until the effect has been consumed enough times to fully remove it.

Blocking a hit does not prevent it from applying freeze buildup.

## Related Skill gems
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%freez%" OR skill_gems.gem_description LIKE "%freez%")
}}

### Related Spirit and Meta Gems
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%freez%" OR skill_gems.gem_description LIKE "%freez%")
}}

## Related Support Gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%freez%" OR skill_gems.gem_description LIKE "%freez%")
}}

## Related base items
{{Drop enabled base item table
|where= ((items.stat_text LIKE "%freez%") OR (items.stat_text LIKE "%froz%")) AND (items.class_id NOT LIKE "%Gem%") AND items.stat_text NOT LIKE "%Freezing Shards%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Unique Items
{{Drop enabled unique item table
|where= (items.stat_text LIKE "%freez%") OR (items.stat_text LIKE "%froz%")
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to freeze:
### Freeze buildup
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%freeze_multiplier_+%"
}}

### Freeze duration
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%freeze_%duration_+%"
}}

### Freeze mitigation
{{Query base passive skills
|where=
  passive_skill_stats.id = "freeze_threshold_+%" OR passive_skill_stats.id = "base_self_freeze_duration_-%"
}}

### Miscellany
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%freeze%"
  AND passive_skill_stats.id NOT IN ("freeze_threshold_+%", "base_self_freeze_duration_-%")
  AND passive_skill_stats.id NOT LIKE "%freeze_multiplier_+%"
  AND passive_skill_stats.id NOT LIKE "%freeze_%duration_+%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to freeze:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%freeze%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Freeze and Pin can now be Consumed on enemies multiple times before the immobilisation is removed. By default, Normal and Magic Enemies can have their Freeze or Pin Consumed a single time, Rare enemies can have their Freeze or Pin Consumed twice, and Unique monsters three times. Enemies with a Debuff consumed this way will not become immune until the effect has been Consumed enough times to fully remove it. There are also methods available for increasing the number of times you can consume these effects.
}}
{{Version history table row|0.2.0|
* Freeze now builds up roughly 48% slower on enemies.
}}
{{Version history table row|0.1.0e|
* It is now more difficult to chain-freeze enemies, by reducing the amount of Freeze Buildup applied after a Freeze has been applied.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
