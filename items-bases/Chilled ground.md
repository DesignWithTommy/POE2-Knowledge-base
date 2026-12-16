# Chilled ground
source: https://www.poe2wiki.net/wiki/Chilled_ground
last_edit: 2025-12-15T15:10:52Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Ground effects, Item tables without results

{{Keyword infobox|ChilledGround}}
Chilled ground is a detrimental ground effect that applies chill to enemies standing on it.

## Mechanics
Chilled ground lasts 6 seconds by default. The default chill magnitude and slow effect is 20%.

## Related skills
The following skills have effects related to chilled ground:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%chilled ground%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%chilled ground%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%chilled ground%")
}}

## Related passive skills
The following passive skills are related to chilled ground:
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%chilled ground%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
