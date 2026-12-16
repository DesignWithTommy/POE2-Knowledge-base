# Mark
source: https://www.poe2wiki.net/wiki/Mark
last_edit: 2026-08-27T20:49:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags, Pages with broken skill links

{{Keyword infobox|Mark}}
Mark is a gem tag for skills which place a specific type of debuff on an enemy. You can place the same mark on multiple enemies, but each enemy can only have one Mark on them at a time by default. Marks have a conditional effect that causes them to activate, triggering that effect and then consuming the mark from that target.

## Related skills
The following skills have the Mark gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Mark")
}}

The following skills interact with marks:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND NOT (skill_gems.gem_tags HOLDS "Mark")
  AND (skill_gems.gem_description LIKE "%socketed%mark%" OR skill_gems.gem_description LIKE "%activate%mark%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Mark" OR skill_gems.gem_description LIKE "%mark%skill%" OR skill_gems.gem_description LIKE "%socketed%mark%" OR skill_gems.gem_description LIKE "%activate%mark%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Mark" OR items.stat_text LIKE "%mark%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%mark%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND (augments.stat_text LIKE "%Mark%" OR augments.stat_text_bonded LIKE "%Mark%")
  AND augments.stat_text NOT LIKE "%Marksman%"
|large=1
|drop_level=1
|augment_stats=1
|augment_stats_bonded=1
|augment_limit=1
}}

## Related passive skills
The following passive skills are related to marks:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%mark%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to marks:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%mark%"
  OR passive_skills.name = "Called Shots"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Mark Skills are no longer Spells.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
