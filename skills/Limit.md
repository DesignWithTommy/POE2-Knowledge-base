# Limit
source: https://www.poe2wiki.net/wiki/Limit
last_edit: 2026-12-09T17:03:43Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Keywords, Pages with broken skill links

{{Keyword infobox|Limit}}
Certain skills have limits on the number of effects active at once. If a new effect is created while at the maximum number of effects, the oldest effect will disappear.

## Skill Gems
### Active skill gems
The following skill gems have a limit:
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Active Skill Gem" AND (items.stat_text LIKE "%limit%")
}}

### Support skill gems
The following support gems are related to limit:
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Support Skill Gem" AND (items.stat_text LIKE "%limit%")
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%limit%" AND items.stat_text NOT LIKE "%curse limit%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to limit:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%limit%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%limit%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to limit:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%limit%"
}}

### Keystones
The following Keystones are related to limit:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%limit%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Using a Limit skill when the number of active objects from that skill is over the skill's limit now only removes objects equal to the number of new objects created, rather than removing objects until the skill's Limit has been reached. This makes using multiple different skills with different values of a shared Limit more forgiving. Totem Limit is unaffected by this change, as Totems already behaved this way.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
