# Physical
source: https://www.poe2wiki.net/wiki/Physical
last_edit: 2025-11-11T14:33:18Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Damage types, Gem tags, Pages with broken skill links

{{Keyword infobox|Physical}}
Physical damage is one of the five damage types. Most martial weapons deal physical damage. Physical damage from hits is mitigated by armour and other sources of physical damage reduction.

Physical damage over time is usually inflicted by bleeding or Corrupted Blood. Armour has no effect on damage over time.

__TOC__

## Mechanics
Physical is the only damage type without a resistance; instead, it has a stat called physical damage reduction, to which armour contributes. Overwhelm directly ignores physical damage reduction similar to penetration, but cannot go below zero. Armour break, however, can go below zero.

Physical damage is the default damage type for attacks, and almost all martial weapons have base physical damage. Local physical damage modifiers and quality affect the physical damage of weapons.

Physical damage is 50% more likely to stun an enemy and causes 50% more Heavy Stun buildup than other damage types.

## Gems
A list of gems with the gem tag: Category:Physical (gem tag)

### Skill gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Physical"
   AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Spirit gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Physical"
   AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Support gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Physical"
   AND items.class_id LIKE "Support Skill Gem"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Base items
The following base items are related to physical damage:
{{Drop enabled base item table
|where=items.stat_text LIKE "%Physical%Damage%"
    AND items.stat_text NOT LIKE "%Physical%Damage%reduction%"
    AND items.class_id NOT IN ("Active Skill Gem", "Support Skill Gem")
|large=1
|level=1
|stat=1
}}

## Unique items
The following unique items are related to physical damage:
{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    items.stat_text LIKE "%physical%damage%"
    AND items.stat_text NOT LIKE "%Physical Damage reduction%"
|stat=1
|large=1
}}

## Passive skills
### Base passive skills
The following passive skills are related to physical damage:
{{Query base passive skills
|where=
  passive_skills.stat_text = "%physical%damage%"
}}

### Keystone passive skills
The following keystone passive skills are related to physical damage:
{{Query keystone passive skills
|where=passive_skills.stat_text LIKE "%physical%damage%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to physical damage:
{{Query ascendancy passive skills
|where=
  passive_skills.stat_text = "%physical%damage%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{Navbox Skills}}
{{sister|poewiki=Physical damage}}
