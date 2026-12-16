# Aura
source: https://www.poe2wiki.net/wiki/Aura
last_edit: 2025-12-19T16:02:18Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags, Item tables without results

{{Keyword infobox|Aura}}
Auras are skills that apply buffs to Allies within a radius, or debuffs to enemies within your Presence radius.

## Related skills
The following skills have the Aura gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Aura")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Aura")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Aura")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%aura%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to auras:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%aura%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0d|
* Auras and Curses that affect ally or enemy resistances now display values in the Skill popout panel.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
