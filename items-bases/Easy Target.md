# Easy Target
source: https://www.poe2wiki.net/wiki/Easy_Target
last_edit: 2025-10-10T13:44:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Item tables without results

{{Keyword infobox|EasyTargetDebuff}}
Easy Target is a Debuff which causes the next Projectile Attack Hit against the affected target to deal increased Damage, at which point the Debuff is consumed.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%Easy Target%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%Easy Target%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%Easy Target%"
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Easy Target%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}
