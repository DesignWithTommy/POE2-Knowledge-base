# Wind
source: https://www.poe2wiki.net/wiki/Wind
last_edit: 2026-12-09T15:52:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags, Item tables without results

{{Keyword infobox|Wind}}
Wind is a gem tag.

## Related skills
The following skills have the Wind gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Wind")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Wind")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND ((skill_gems.gem_tags HOLDS "Wind")
  OR (skill_gems.gem_description LIKE "%Wind%" AND skill_gems.gem_description NOT LIKE "%window%"))
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* All Wind skills which can gain benefits from Elemental Ground Surfaces can now gain benefits from all three Elements at once.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
