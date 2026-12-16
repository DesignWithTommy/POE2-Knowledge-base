# Sustained
source: https://www.poe2wiki.net/wiki/Sustained
last_edit: 2025-11-11T15:18:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags

{{Keyword infobox|Sustained}}
Sustained is a gem tag on some skills. It applies to skills that hit many times, and affects how those skills roll critical hits.

## Mechanics
Sustained skills cause a large number of hits over a period of time. They roll for critical hits independently each time they damage enemies, rather than rolling once for the entire skill as other skills do.

## Related skills
The following skills have the Sustained gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Sustained")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Sustained")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Sustained")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%sustain%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
