# Penetration
source: https://www.poe2wiki.net/wiki/Penetration
last_edit: 2025-12-22T15:10:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with unconfirmed statements, Combat mechanics, Item tables without results, Pages with broken skill links

{{distinguish|Penetrate}}
{{Keyword infobox|Penetration}}
Resistance Penetration is the ability for hits to treat the target's resistance as if it was lowered by the specified amount.

## Mechanics
Penetration causes the specified amount to be subtracted from the target's corresponding resistance when determining the damage they take from a hit, to a minimum of 0% resistance by default.

Penetration is calculated after accounting for other modifiers that raise or lower the target's resistances and their maximum capped resistances.{{confirm}}

## Related gems
{{Drop enabled gem table
|where= (items.stat_text LIKE "%penetrat%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%penetrat%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to penetration:

### Fire penetration
{{Query base passive skills
|where=
  (passive_skill_stats.id LIKE "%penetra%" OR passive_skill_stats.id LIKE "%base_reduce%resistance%")
  AND passive_skill_stats.id LIKE "%fire%"
}}

### Cold penetration
{{Query base passive skills
|where=
  (passive_skill_stats.id LIKE "%penetra%" OR passive_skill_stats.id LIKE "%base_reduce%resistance%")
  AND passive_skill_stats.id LIKE "%cold%"
}}

### Lightning penetration
{{Query base passive skills
|where=
  (passive_skill_stats.id LIKE "%penetra%" OR passive_skill_stats.id LIKE "%base_reduce%resistance%")
  AND passive_skill_stats.id LIKE "%lightning%"
}}

### Elemental penetration
{{Query base passive skills
|where=
  (passive_skill_stats.id LIKE "%penetra%" OR passive_skill_stats.id LIKE "%base_reduce%resistance%")
  AND passive_skill_stats.id LIKE "%elemental%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skill_stats.id LIKE "%penetra%" OR passive_skill_stats.id LIKE "%base_reduce%resistance%")
|large=1
|stat_text=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki=Resistance penetration}}
