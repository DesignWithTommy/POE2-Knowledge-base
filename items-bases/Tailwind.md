# Tailwind
source: https://www.poe2wiki.net/wiki/Tailwind
last_edit: 2026-12-15T13:56:05Z
categories: Buffs, Item tables without results

{{Keyword infobox|Tailwind}}
Tailwind is a stackable buff that grants increased movement speed, skill speed, evasion rating, and deflection damage reduction. All stacks of Tailwind are lost upon taking a hit.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%tailwind%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%tailwind%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%tailwind%" 
|large=1
|level=1
|stat=1
}}

## Related passive skills
### Ascendancy passive skills
The following Ascendancy passive skills are related to tailwind:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%tailwind%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Black Insignia Unique Helmet and the Gathering Winds Ascendancy Passive Skill no longer mentions that you lose all Tailwind when Hit. This is purely a descriptional change, as this is the default behaviour of Tailwind.
}}
{{Version history table row|0.4.0|
* Tailwind now grants 1% increased movement speed, 2% increased Skill Speed (previously 3%), 10% increased Evasion Rating (previously 15%) and prevent 1% of Damage from Deflected Hits per stack.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
