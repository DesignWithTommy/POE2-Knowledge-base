# Companion
source: https://www.poe2wiki.net/wiki/Companion
last_edit: 2026-12-10T15:16:40Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Allies, Gem tags, Item tables without results

{{Keyword infobox|Companion}}
Companion is a gem tag used for certain minion skills. Players can only have a limited number of companions summoned at a time.

__TOC__

## Mechanics
Companions are a special type of permanent minions. Only one companion minion can be summoned at a time by default. Certain companions skills will summon multiple minions that collectively counts as one companion.

Companions have a longer revive timer, having a base revive time of 15 seconds.

Players can have up to two different companions via the Trusted Kinship keystone or Yriel's Fostering, while Sylvan's Effigy allows you to have any number of companions of different types.

## Related skills
A list of gems with the Companion gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_tags HOLDS "Companion"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_tags HOLDS "Companion"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND skill_gems.gem_tags HOLDS "Companion"
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%companion%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to companions:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%companion%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%companion%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to companions:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%companion%"
  OR passive_skills.name = "Loyal Hellhound"
  OR passive_skills.name = "Living Weapon"
}}

### Keystones
{{Query keystone passive skills
|where=
   passive_skills.stat_text LIKE "%companion%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Companions now have a separate Revival Timer, reviving after 15 seconds. Non-Companion Minions will continue to revive after 7.5 seconds.
}}
{{Version history table row|0.2.0|
* Introduced as a gem tag.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
