# Shocked ground
source: https://www.poe2wiki.net/wiki/Shocked_ground
last_edit: 2025-12-15T15:11:29Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Articles with missing files, Ground effects, Item tables without results

{{Keyword infobox|ShockedGround}}
Shocked ground is an ground effect that activates on an area, applying the Shock ailment to all entities on that area.

## Mechanics
Shocked ground shocks those standing in it, and lasts 6 seconds by default.

## Related skills
The following skills have effects related to shocked ground:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%shocked ground%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%shocked ground%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%shocked ground%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Shocked Ground%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to shocked ground:
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%shocked ground%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
