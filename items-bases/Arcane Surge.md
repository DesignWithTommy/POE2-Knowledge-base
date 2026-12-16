# Arcane Surge
source: https://www.poe2wiki.net/wiki/Arcane_Surge
last_edit: 2026-12-09T22:05:19Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Buffs, Item tables without results

{{about|the buff|the support gem|Arcane Surge (support gem)}}

{{Keyword infobox|ArcaneSurge}}

Arcane Surge is a buff that grants 15% increased cast speed and 20% more mana regeneration rate. 

The Arcane Surge buff has a base duration of 8 seconds and is not affected by Skill effect Duration.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%arcane surge%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%arcane surge%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%arcane surge%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%arcane surge%" 
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to arcane surge:
{{Query base passive skills
|where= passive_skills.stat_text LIKE "%arcane surge%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to arcane surge:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%arcane_surge%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Arcane Surge Buff now lasts for 8 seconds (previously 4).
}}
{{Version history table row|0.3.0|
* The Arcane Surge Buff now grants 15% increased Cast Speed instead of 10% more Cast Speed.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
