# Parried
source: https://www.poe2wiki.net/wiki/Parried
last_edit: 2026-12-15T19:22:43Z
categories: Debuffs, Item tables without results

{{status
| name                   = Parried
| type                   = Debuff
| icon                   = Parried status icon.png
| description            = Takes substantially more Attack damage and cannot Evade.
| bonuses                = 
}}
{{Keyword infobox|ParriedDebuff}}
Parried is a debuff that causes afflicted targets to take more damage from attacks and prevents them from evading attacks. It has a base duration of 2 seconds. It is most commonly applied by the Parry skill.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%parried%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%parried%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%parried%")
}}

## Related passive skills
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%parried%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0e|
* Parried enemies can no longer evade your attacks.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
* Blocking a hit by raising your shield or parrying now gives you a chance to avoid accumulating heavy stun buildup equal to the chance you would otherwise have had to evade the hit.
}}
{{Version history table end}}
