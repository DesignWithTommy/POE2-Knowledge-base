# Withering ground
source: https://www.poe2wiki.net/wiki/Withering_ground
last_edit: 2025-12-15T15:19:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Ground effects, Item tables without results

{{Keyword infobox|WitheringGround}}
Withering Ground is a detrimental ground effect that applies the {{stl|Withered}} debuff every second while standing on it.

## Related skills
The following skills have effects related to withering ground:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%withering ground%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%withering ground%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%withering ground%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Withering Ground%"
|large=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}
