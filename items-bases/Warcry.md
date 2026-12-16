# Warcry
source: https://www.poe2wiki.net/wiki/Warcry
last_edit: 2026-09-23T17:23:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags, Item tables without results

{{Keyword infobox|Warcry}}
A Warcry (plural Warcries) is a skill that represents a shouting action, granting the player a buff based on the Warcry cast and the number and power of nearby enemies.

## Mechanics
All Warcries have a use time and a cooldown. The Warbringer's Warcaller's Bellow ascendancy passive skill allows the use of warcry skills even while they are on cooldown.

The use time of Warcries can only be modified by Warcry Speed or Skill Speed. Warcries which empower a specified number of attacks, rather than a duration, have a fixed 15-second timer before expiring. This timer cannot be impacted by Duration or Skill Speed.

Most warcries can have their cooldowns bypassed by consuming an endurance charge.

## Related skills
The following skills have the Warcry gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Warcry")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Warcry")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Warcry")
}}

## Unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Warcry%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to warcries:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%warcry%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to warcries:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%warcry%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
