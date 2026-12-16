# Staged
source: https://www.poe2wiki.net/wiki/Staged
last_edit: 2025-11-11T15:17:54Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags

{{Keyword infobox|GainsStages}}
Staged is a gem tag for skills which gain stages.

## Related skills
The following skills have the Staged gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Staged")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Staged")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Staged")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%staged%"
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

{{Navbox Skills}}
