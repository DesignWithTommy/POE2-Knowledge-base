# Plant
source: https://www.poe2wiki.net/wiki/Plant
last_edit: 2026-12-08T20:18:37Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags

{{Keyword infobox|Plant}}
Plant is a gem tag for skills that create plants. Certain water-based skills can cause certain Plants to Overgrow, gaining enhanced effects.

## Related skills
The following skills have the Plant gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Plant")
}}

The following skills interact with Plant skills:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND NOT (skill_gems.gem_tags HOLDS "Plant") AND (skill_gems.gem_description LIKE "%overgrow%")
OR items.name = "Navira's Oasis"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Plant")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Plant")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%plant%" OR  items.stat_text LIKE "%overgrow%"
|large=1
|level=1
|stat=1
|inherent_skills=1
}}

## Related passive skills
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%plant%" OR passive_skills.stat_text LIKE "%overgrow%"
}}

### Keystones
{{Query keystone passive skills
|where=
   passive_skills.stat_text LIKE "%plant%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
