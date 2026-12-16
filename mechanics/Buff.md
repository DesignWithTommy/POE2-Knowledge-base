# Buff
source: https://www.poe2wiki.net/wiki/Buff
last_edit: 2026-05-22T01:17:41Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Buffs

{{for|a list of skills with the Buff gem tag|Buff (gem tag)}}
{{Keyword infobox|Buff}}
{{Keyword infobox|BuffEffect}}
A buff is a status effect that applies a beneficial bonus on the entity. This could be produced by a skill or by interacting with certain mechanics such as shrines. Buffs can be temporary (with a duration) or persistent; persistent buffs can be toggled in the skills panel. Most buffs will have a green border around their icons, though status effects with a green border are not necessarily buffs.

Unless otherwise stated, buffs of the same type do not stack - only the copy with the strongest effect applies.

## Buff Expiry Rate
Sources of "Buffs on you expire slower" such as the Prolonged Assault, Lasting Boons notables or Debuff Expiry Rate (ascendancy passive skill) appear to be additive with one another. There is, however, a cap of 75% slower, making all buffs on you last 4 times as long.

## Related effects
* All green border effects from Shrines

* Arcane Surge
* Archon
* Onslaught
* Tailwind
* Unholy Might

* Surges
* Infusions
* Purple Flame of Chayula

## Skills
{{main|Buff (gem tag)}}
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%buff%" AND items.stat_text NOT LIKE "%debuff%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%buff%" AND items.stat_text NOT LIKE "%debuff%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%buff%" AND items.stat_text NOT LIKE "%debuff%")
}}

## Related unique items
The table below lists unique items that are related to buffs:

{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=item_stats.id LIKE "%buff%" AND item_stats.id NOT LIKE "%debuff%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to buffs:

{{Query base passive skills
|where=passive_skill_stats.id IN ("buff_time_passed_+%_only_buff_category")
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to buff:
{{Query ascendancy passive skills
|where=passive_skill_stats.id IN ("buff_time_passed_+%_only_buff_category")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0d|
* Added buff names to the buff hover information on enemies.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Debuff

{{sister|poewiki}}
