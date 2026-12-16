# Crushed
source: https://www.poe2wiki.net/wiki/Crushed
last_edit: 2025-10-10T15:05:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Item tables without results, Pages with broken skill links

{{keyword infobox|Crushed}}
Crushed is a debuff applied on hit which lowers Physical damage reduction by 15%.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%crush%"
  AND items.stat_text NOT LIKE "%crushing blow%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%crush%"
  AND items.stat_text NOT LIKE "%crushing blow%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%crush%"
  AND items.stat_text NOT LIKE "%crushing blow%"
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%crush%" AND items.stat_text NOT LIKE "%crushing blow%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%crush%" AND items.stat_text NOT LIKE "%crushing blow%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}
