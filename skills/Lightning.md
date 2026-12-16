# Lightning
source: https://www.poe2wiki.net/wiki/Lightning
last_edit: 2026-06-28T06:12:22Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Damage types, Gem tags, Pages with broken skill links

{{Keyword infobox|Lightning}}
Lightning damage is one of the five damage types, and one of the three types of elemental damage. It can be mitigated by lightning resistance. Lightning damage can inflict shock and can be made to inflict electrocute buildup.

Lightning is not usually associated with damage over time.

__TOC__

## Mechanics
Lightning damage modifiers usually have an extreme range, with the minimum damage often in the one or two-digit range, but the maximum damage significantly higher than all other damage types. This makes it use the lucky mechanic most effectively.

Lightning damage inherently can inflict shock, which increases damage taken, and can also be made to inflict electrocute buildup, a crowd control effect.

## Gems
A list of gems with the gem tag: Category:Lightning (gem tag)

### Skill gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Lightning"
   AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Spirit gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Lightning"
   AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Support gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Lightning"
   AND items.class_id LIKE "Support Skill Gem"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Base items
The following base items are related to lightning damage:
{{Drop enabled base item table
|where=items.stat_text LIKE "%lightning damage%"
    AND items.class_id NOT IN ("Active Skill Gem", "Support Skill Gem")
|large=1
|level=1
|stat=1
}}

## Unique items
The following unique items are related to lightning damage:
{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    items.stat_text LIKE "%lightning damage%"
|stat=1
|large=1
}}

## Passive skills
### Base passive skills
The following passive skills are related to lightning damage:
{{Query base passive skills
|where=
  passive_skills.stat_text_raw LIKE "%lightning damage%"
}}

### Keystone passive skills
The following keystone passive skills are related to lightning damage:
{{Query keystone passive skills
|where=
  passive_skills.stat_text_raw LIKE "%lightning damage%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to lightning damage:
{{Query ascendancy passive skills
|where=
  passive_skills.stat_text_raw LIKE "%lightning damage%"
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
{{sister|poewiki=Lightning damage}}
