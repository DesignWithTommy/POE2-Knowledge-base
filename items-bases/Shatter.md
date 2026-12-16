# Shatter
source: https://www.poe2wiki.net/wiki/Shatter
last_edit: 2025-12-17T16:24:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Item tables without results

{{Keyword infobox|Shatter}}
Monsters who are killed while frozen shatter, leaving no corpse behind. Unique bosses cannot shatter.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%enem%shatter%" AND items.stat_text NOT LIKE "%bolts%shatter%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%enem%shatter%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%enem%shatter%")
}}

## Unique Items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%shatter%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0c|
* Fixed a bug where Monsters Shattered in a Blood Circle Ultimatum Encounter were not contributing blood.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
