# Elemental damage
source: https://www.poe2wiki.net/wiki/Elemental_damage
last_edit: 2025-10-10T09:59:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Damage types, Pages with broken skill links

{{Keyword infobox|ElementalDamage}}
Elemental damage collectively refers to the damage type of Fire, Cold or Lightning. Any bonus to elemental damage affects all three of these damage types.

## Base items
The following base items are related to elemental damage:
{{Drop enabled base item table
|where=items.stat_text LIKE "%elemental damage%"
    AND items.class_id NOT IN ("Active Skill Gem", "Support Skill Gem")
|large=1
|level=1
|stat=1
}}

## Unique items
The following unique items are related to elemental damage:
{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    items.stat_text LIKE "%elemental damage%"
|stat=1
|large=1
}}

## Passive skills
### Base passive skills
The following passive skills are related to elemental damage:
{{Query base passive skills
|where=
  passive_skills.stat_text = "%elemental damage%"
}}

### Keystone passive skills
The following keystone passive skills are related to elemental damage:
{{Query keystone passive skills
|where=passive_skills.stat_text LIKE "%elemental damage%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
