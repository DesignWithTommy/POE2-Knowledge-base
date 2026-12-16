# Corpse
source: https://www.poe2wiki.net/wiki/Corpse
last_edit: 2025-12-19T14:56:10Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Stubs

{{stub}}

A corpse is left behind whenever a monster is killed. Some skills may consume or target corpses. Certain effects like Shatter will prevent corpses from being generated on death.

Corpses are not items and cannot be picked up. An effect which causes an enemy to explode on death will not leave a corpse behind.

## Unique items
The following unique items are related to Corpses:
{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    items.stat_text LIKE "%corpse%"
|stat=1
|large=1
}}

## Related passive skills
The following passive skills are related to corpses:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%corpse%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to corpse:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%corpse%"
}}

{{sister|poewiki}}
