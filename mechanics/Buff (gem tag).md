# Buff (gem tag)
source: https://www.poe2wiki.net/wiki/Buff_%28gem_tag%29
last_edit: 2025-12-23T18:21:18Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Buffs, Gem tags

Buff is a gem tag. Skills with the Buff gem tag grant a beneficial effect to the user. Buff skill can be temporary (with a duration) or persistent; persistent buffs can be toggled in the skills panel. Skills with this gem tag may provide the user with a buff status effect, but not necessarily.

## Related skills
The following skills have the Buff gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Buff")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Buff")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Buff")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
