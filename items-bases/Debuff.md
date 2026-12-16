# Debuff
source: https://www.poe2wiki.net/wiki/Debuff
last_edit: 2025-12-19T17:55:11Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Debuffs, Item tables without results

{{Keyword infobox|Debuff}}
Debuffs are negative effects that deal damage or penalise an entity's stats, either for a set duration or when a condition is met. Unless otherwise stated, debuffs of the same type do not stack - only the copy with the strongest effect applies.

## Unaffected
{{Keyword infobox|Unaffected}}
If you are unaffected by a debuff, it can still be applied to you but does not apply its effect to you. This can be useful in combination with Unique items which give a benefit for having a specific debuff on you.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%debuff%" OR skill_gems.gem_description LIKE "%debuff%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%debuff%" OR skill_gems.gem_description LIKE "%debuff%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%debuff%" OR skill_gems.gem_description LIKE "%debuff%")
}}

## Related unique items
The table below lists unique items that are related to debuffs in general:

{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%debuff%" AND items.description NOT LIKE "%parried%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to debuffs:

{{Query base passive skills
|where=passive_skill_stats.id IN ("debuff_time_passed_+%", "base_debuff_slow_magnitude_+%", "base_slow_potency_+%")
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to debuffs:
{{Query ascendancy passive skills
|where=passive_skill_stats.id IN ("debuff_time_passed_+%", "base_debuff_slow_magnitude_+%", "base_slow_potency_+%")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Buff

{{sister|poewiki}}
