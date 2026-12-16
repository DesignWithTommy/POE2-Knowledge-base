# Herald
source: https://www.poe2wiki.net/wiki/Herald
last_edit: 2025-12-19T15:33:36Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags

{{Keyword infobox|Herald}}
Herald is a gem tag for persistent buff skills which grant an effect on killing enemies.

## Related skills
The following skills have the Herald gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Herald")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Herald")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%herald%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to heralds:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%herald%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* The on-kill effects of Herald skills can no longer trigger from kills caused by Herald skills.
}}
{{Version history table row|0.1.0d|
* Fixed Infusion Support Gems on Herald skills applying the gain damage as extra elemental damage to all attacks instead of just the damage from the Herald skill
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
