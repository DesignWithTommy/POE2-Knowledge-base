# Pierce
source: https://www.poe2wiki.net/wiki/Pierce
last_edit: 2025-12-18T16:20:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results

{{Keyword infobox|Pierce}}
Pierce is a property that projectiles can have, allowing them to hit further targets after a first one.

## Mechanics
Projectiles that Pierce can pass through a target while still damaging them. This counts as having hit the target. Piercing does not change the movement of the projectile, such as its direction or speed.

#% chance to Pierce an Enemy: This stat allows a projectile to pierce one enemy for every 100% chance of this stat. For example, 250% chance to pierce would cause a single projectile to always pierce two enemies, and a 50% chance to pierce a third enemy. Other stats that only say "Pierce an Enemy", such as Pierce I or Pierce the Heart notable additively adds one enemy to the pierce limit.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%pierc%" OR skill_gems.gem_description LIKE "%pierc%")
  AND items.stat_text NOT LIKE "%cannot pierc%"
  AND items.name != "Lightning Spear"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%pierc%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%pierc%" OR skill_gems.gem_description LIKE "%pierc%")
}}

## Unique Items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Pierce%"
  OR items.name = "Cadiro's Gambit"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to pierce:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%pierc%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist}}

{{sister|poewiki}}
