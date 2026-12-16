# Knockback
source: https://www.poe2wiki.net/wiki/Knockback
last_edit: 2025-12-20T20:31:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Combat mechanics, Pages with broken skill links

{{Keyword infobox|Knockback}}
A skill having Knockback will cause it to push enemies away from you when that skill hits them.

## Expected knockback
{{Keyword infobox|ExpectedKnockback}}
Effects which depend on the Knockback distance often use Expected Knockback distance, which is the distance the target would be knocked back if not blocked by obstacles.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%knock%" OR skill_gems.gem_description LIKE "%knock%")
}}

## Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%knock%" OR skill_gems.gem_description LIKE "%knock%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%knock%" OR skill_gems.gem_description LIKE "%knock%")
}}

## Related unique Items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%knock%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to knockback:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%knockback%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
