# Surrounded
source: https://www.poe2wiki.net/wiki/Surrounded
last_edit: 2025-12-17T17:36:08Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Keywords

{{Keyword infobox|Surrounded}}
Surrounded is a keyword. The condition for Surrounded activates when there are least 5 enemies within 3 metres of you. The number of enemies required to be considered Surrounded can be reduced, but that amount can never be reduced below 1.

## Related support gems
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Support Skill Gem" AND (items.stat_text LIKE "%surrounded%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%surrounded%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to surrounded:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%surrounded%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Modifiers to the number of enemies required to be considered Surrounded can no longer reduce the required number of enemies below 1.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}
