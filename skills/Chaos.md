# Chaos
source: https://www.poe2wiki.net/wiki/Chaos
last_edit: 2025-11-11T14:44:42Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Damage types, Gem tags, Pages with broken skill links

{{Keyword infobox|Chaos}}

Chaos damage is one of the five damage types. It can be mitigated by chaos resistance. Chaos damage has the effect of removing twice as much energy shield when dealing damage.

Chaos damage over time is usually inflicted by poison or other debuffs.

__TOC__

## Mechanics
Chaos damage is somewhat rarer than the other damage types, and is more often seen as damage over time rather than hit damage. It is stronger against energy shield, but a character with Chaos Inoculation is completely immune to chaos damage.

Chaos damage is usually used alongside Withered, a stacking debuff that increases chaos damage taken.

## Gems
A list of gems with the gem tag: Category:Chaos (gem tag)

### Skill gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Chaos"
   AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Spirit gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Chaos"
   AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Support gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Chaos"
   AND items.class_id LIKE "Support Skill Gem"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Base items
The following base items are related to chaos damage:
{{Drop enabled base item table
|where=items.stat_text LIKE "%chaos damage%"
    AND items.class_id NOT IN ("Active Skill Gem", "Support Skill Gem")
|large=1
|level=1
|stat=1
}}

## Unique items
The following unique items are related to chaos damage:
{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    items.stat_text LIKE "%chaos damage%"
|stat=1
|large=1
}}

## Passive skills
### Base passive skills
The following passive skills are related to chaos damage:
{{Query base passive skills
|where=
  passive_skills.stat_text = "%chaos damage%"
}}

### Keystone passive skills
The following keystone passive skills are related to chaos damage:
{{Query keystone passive skills
|where=passive_skills.stat_text LIKE "%chaos damage%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to chaos damage:
{{Query ascendancy passive skills
|where=
  passive_skills.stat_text = "%chaos damage%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0e|
* Monsters' Chaos Damage now scales less aggressively over the Endgame.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Chaos damage}}
