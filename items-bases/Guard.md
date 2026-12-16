# Guard
source: https://www.poe2wiki.net/wiki/Guard
last_edit: 2026-01-02T09:40:08Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results

{{Keyword infobox|Guard}}
Guard is a temporary buff that redirects a specified amount of damage from hits.

__TOC__

## Mechanics
Guard absorbs all damage from hits until it is depleted, at which point the buff is removed. Guard's damage redirection occurs after damage mitigation.

Maximum Guard is capped at 200% of maximum life. This means that with {{psl|Chaos Inoculation}} allocated, maximum Guard is 2.

Guard can be granted through certain modifiers. Guard is granted when the charm or flask that grants it is used, and lasts for the duration of that charm or flask expires or is used again. Guard does not stack; if the Guard gained is greater than the current Guard value, it will overwrite the current value and duration. If the Guard gained is lower, it instead extends the buff of the current Guard buff proportional to the ratio of gained Guard against current Guard.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%guard%" OR skill_gems.gem_description LIKE "%guard%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%guard%" OR skill_gems.gem_description LIKE "%guard%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%guard%" OR skill_gems.gem_description LIKE "%guard%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Guard%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to guard:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%guard%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to guard:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%guard%"
  OR passive_skills.name = "Jade Heritage"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Gaining Guard while you already have Guard no longer replaces the existing Guard buff if the new amount of Guard you would gain would be lower that what you already had. Instead the duration of the existing Guard buff is extended proportional to the amount of Guard in the new buff compared to the old buff.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
