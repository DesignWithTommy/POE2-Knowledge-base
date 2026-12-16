# Fork
source: https://www.poe2wiki.net/wiki/Fork
last_edit: 2025-12-21T16:18:52Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics

{{about|the  projectile  behaviour|the support gem|Fork (support gem)}}
{{Keyword infobox|Fork}}
Fork is a property that projectiles can have, allowing them to hit further targets after a first one.

## Mechanics
Projectiles that Fork split into two the first time they hit an enemy without piercing it.

Additional projectiles created by forks are considered continuations of the original projectile, sharing the maximum travel distance and are unable to hit a previously hit target unless otherwise stated.

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%fork%" OR skill_gems.gem_description LIKE "%fork%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%fork%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to fork:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%fork%"
}}

### Timeless Jewel keystone passive skills
The following Timeless Jewel keystones are related to fork:
{{Passive skill table
|q_where = passive_skills.id LIKE "%keystone%" AND
 (passive_skills.id LIKE "%kalguur%" 
  OR passive_skills.id LIKE "%abyss%") AND
  passive_skills.is_atlas_passive = false AND
passive_skills.stat_text LIKE "%fork%"
|stat_text=1
|large=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
