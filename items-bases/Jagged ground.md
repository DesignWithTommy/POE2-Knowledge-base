# Jagged ground
source: https://www.poe2wiki.net/wiki/Jagged_ground
last_edit: 2026-12-11T18:59:16Z
categories: Articles with missing files, Ground effects, Item tables without results

{{about|the ground effect|the support gem|Jagged Ground (support gem)}}

{{status
| name                   = Jagged Ground
| type                   = Debuff
| description            = Your movement speed is reduced while standing in Jagged Ground.
}}

Jagged Ground is a detrimental ground effect that causes enemies standing on it to have less movement speed. Jagged Ground also interacts with several skills, allowing it to erupt to deal area damage.

## Mechanics
Jagged Ground has a base duration of 4 seconds and slows the movement speed of enemies in its area by 40% by default.

## Related skills
The following skills have effects related to jagged ground:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%jagged ground%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%jagged ground%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%jagged ground%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Jagged Ground%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to Jagged ground:
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%Jagged ground%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Jagged Ground now has a base 4 second duration. Active skill descriptions have been updated to reflect this, while Support gems and other sources that have the baseline 4 second duration will now only say they create Jagged Ground with their condition.
* Jagged Ground now slows the movement speed of enemies in its area by 40% by default.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
