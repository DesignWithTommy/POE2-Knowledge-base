# Ally
source: https://www.poe2wiki.net/wiki/Ally
last_edit: 2025-12-22T14:54:22Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Allies

{{Keyword infobox|Allies}}
An Ally is any character that is on the player's side. This includes party members, minions and totems.

## Related passive skills
The following passive skills are related to allies:
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%allies%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skill_stats.id LIKE "%ally%" OR passive_skill_stats.id LIKE "%allies%")
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to allies:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%allies%"
}}

### Keystones
The following Keystones are related to allies:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%allies%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
