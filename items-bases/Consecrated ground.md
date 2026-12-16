# Consecrated ground
source: https://www.poe2wiki.net/wiki/Consecrated_ground
last_edit: 2026-05-30T23:49:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ground effects, Item tables without results

{{keyword infobox|ConsecratedGround}}
Consecrated ground is a beneficial ground effect that grants life regeneration to and reduces the effect of curses on you and allies while standing on it.

## Mechanics
Consecrated ground lasts # seconds by default.

## Related skills
The following skills have effects related to consecrated ground:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%consecrated ground%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%consecrated ground%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%consecrated ground%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Consecrated Ground%"
  OR items.name = "Mageblood"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to consecrated ground:
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%consecrated ground%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
