# Kill
source: https://www.poe2wiki.net/wiki/Kill
last_edit: 2026-01-12T14:22:23Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Game mechanics, Item tables without results, Pages with broken skill links

A kill occurs when an enemy/monster's life is reduced to 0. A kill is attributed to whoever dealt the killing blow (the hit) causing death. 

__TOC__

## Mechanics
Kills from damage over time originating from non-player allies (e.g. minions), however, are always attributed to the player due to complexities with simultaneous DoT calculations.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "% kill%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "% kill%"
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "% kill%"
}}

## Related support gems
{{Gem table
|tables = skill_gems
|join = skill_gems._pageID = items._pageID
|where = items.class_id = "Support Skill Gem" AND
    items.stat_text LIKE BINARY "%Power of enemies%"
}}

## Related unique items
{{Drop enabled unique item table
|where=items.stat_text LIKE "% kill%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to on kill effects:

{{Query base passive skills
|where= passive_skill_stats.id LIKE "%on_kill%" OR passive_skill_stats.id LIKE "%killed%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
