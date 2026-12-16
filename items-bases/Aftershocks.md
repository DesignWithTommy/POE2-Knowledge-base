# Aftershocks
source: https://www.poe2wiki.net/wiki/Aftershocks
last_edit: 2026-12-11T13:26:36Z
categories: Combat mechanics, Item tables without results, Stubs

{{redirect|Aftershock|the support gem|Aftershock I|the related passive notable|Aftershocks (passive skill)}}
{{Keyword infobox|Aftershock}}
{{stub}}
Aftershocks are bursts of area damage that occur after the initial impact of the slam skill causing them. If not otherwise specified, the Aftershock will deal the same damage as the initial impact, in the same area.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%aftershock%" OR skill_gems.gem_description LIKE "%aftershock%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%aftershock%" OR skill_gems.gem_description LIKE "%aftershock%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%aftershock%" OR skill_gems.gem_description LIKE "%aftershock%")
}}

## Unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%aftershock%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to aftershocks:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%aftershock%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%aftershock%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to aftershocks:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%aftershock%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* All sources of Slam Aftershock chance are now Surpassing, and the amount of these stats available has been increased.
}}
{{Version history table row|0.2.0|
* Fixed a bug where Aftershocks caused by Slam Skills you use with Maces through the Split the Earth Notable Passive Skill were not scaling with area modifiers.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
