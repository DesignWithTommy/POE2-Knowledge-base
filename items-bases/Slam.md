# Slam
source: https://www.poe2wiki.net/wiki/Slam
last_edit: 2025-12-19T15:37:09Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags, Item tables without results

{{Keyword infobox|Slam}}
Slam is a gem tag and a subset of melee and attack skills, and are mutually exclusive with the Strike tag. Slams always have the AoE gem tag.

## Related mechanics
### Aftershock
{{main|Aftershock}}
Certain slam skills create Aftershocks that deal further area damage. Unless other specified, it deals the same amount of damage in the same area as the initial slam.

## Related skills
The following skills have the Slam gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Slam")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Slam")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Slam")
}}

## Related unique items
The following unique items are related to Slam skills:

{{Drop enabled unique item table
|where=items.stat_text LIKE "%Slam%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to slam skills:
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%Slam%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to slam skills:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%slam%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
