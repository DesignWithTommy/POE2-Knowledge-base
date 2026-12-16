# Split
source: https://www.poe2wiki.net/wiki/Split
last_edit: 2026-10-16T02:33:39Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results

{{Keyword infobox|Split}}
Split is a property that projectiles and some beams can have, allowing them to split into multiple projectiles or beams towards nearby targets after a first one.

## Mechanics
Projectiles that Split will separate into the specified number of projectiles after they hit an enemy. Splits that have no valid target fire in a random direction. Split takes priority over any other projectile behaviour.

Additional projectiles created by splits are considered continuations of the original projectile, sharing the maximum travel distance and are unable to hit a previously hit target unless otherwise stated.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%split%" OR skill_gems.gem_description LIKE "%split%")
  AND items.stat_text NOT LIKE "%cannot split%"
  AND items.name != "Lightning Spear"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%split%")
}}

## Related support gems
As of version 0.5.5e, no support gems directly grant the Split projectile behaviour.

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%split%"
  OR items.name = "Cadiro's Gambit"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to split:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%split%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0e|
* Fixed a bug where the Split keyword popup stated Projectiles that Split fired at a number of targets within 4 metres, when the actual radius is 6 metres.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
