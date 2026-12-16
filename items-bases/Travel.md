# Travel
source: https://www.poe2wiki.net/wiki/Travel
last_edit: 2025-11-11T14:26:02Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags, Item tables without results

{{Keyword infobox|Travel}}
Travel is a gem tag on some skills. It applies to skills that can move the player a long distance, and don't necessarily need to target or hit an enemy to function. Travel skills with cooldowns share their cooldowns once used.

## Related skills
The following skills have the Travel gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Travel")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Travel")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Travel")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%travel%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* If you have multiple Travel Skills with cooldowns, their cooldowns are now shared.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
