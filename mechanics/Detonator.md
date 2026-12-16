# Detonator
source: https://www.poe2wiki.net/wiki/Detonator
last_edit: 2025-12-19T15:31:29Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags

{{keyword infobox|Detonator}}
Detonator is a gem tag for skills that create an explosion when used on certain skill effects, such as flammable gas and oil.

## Detonation Time
{{keyword infobox|DetonationTime}}
Skills with a Detonation Time Detonate once this time has elapsed. This time is not affected by duration modifiers.

## Related skills
### Detonator skills
The following skills have the Detonator gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Detonator")
}}

### Detonate effect
These skills can interact with Detonator skills:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND (items.stat_text LIKE "%detonat%" OR skill_gems.gem_description LIKE "%detonat%")
  AND NOT (skill_gems.gem_tags HOLDS "Detonator")
  AND items.name != "Hexblast"
  OR items.name = "Explosive Spear"
  OR items.name = "Explosive Grenade"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Detonator")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%detonat%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to detonators:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%detonator%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
