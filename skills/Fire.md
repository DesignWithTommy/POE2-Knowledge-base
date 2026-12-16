# Fire
source: https://www.poe2wiki.net/wiki/Fire
last_edit: 2026-06-28T06:13:39Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Damage types, Gem tags, Pages with broken skill links

{{Keyword infobox|Fire}}
Fire damage is one of the five damage types, and one of the three types of elemental damage. It can be mitigated by fire resistance.

Fire damage over time is usually inflicted by ignite, and fire damage applies Flammability based on the amount of fire damage dealt, which affects the chance for fire damage to apply ignite, based on its total magnitude.

__TOC__

## Mechanics
Fire damage modifiers usually deal the highest average damage compared to cold or lightning damage. It is also only one of the three elemental damage types to have an inherent damaging ailment. However, it also lacks any inherent crowd control effects.

Several fire skills are also Detonator skills, which can ignite Oil and cause flammable gas to explode, dealing fire damage.

## Gems
A list of gems with the gem tag: Category:Fire (gem tag)

### Skill gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "fire"
   AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Spirit gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "fire"
   AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Support gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "fire"
   AND items.class_id LIKE "Support Skill Gem"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Base items
The following base items are related to fire damage:
{{Drop enabled base item table
|where=items.stat_text LIKE "%fire damage%"
    AND items.class_id NOT IN ("Active Skill Gem", "Support Skill Gem")
|large=1
|level=1
|stat=1
}}

## Unique items
The following unique items are related to fire damage:
{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    items.stat_text LIKE "%fire damage%"
|stat=1
|large=1
}}

## Passive skills
### Base passive skills
The following passive skills are related to fire damage:
{{Query base passive skills
|where=
  passive_skills.stat_text_raw LIKE "%fire damage%"
}}

### Keystone passive skills
The following keystone passive skills are related to fire damage:
{{Query keystone passive skills
|where=passive_skills.stat_text_raw LIKE "%fire damage%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to fire damage:
{{Query ascendancy passive skills
|where=
  passive_skills.stat_text_raw LIKE "%fire damage%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Fire Damage no longer inherently has a chance to Ignite. Instead it inflicts Flammability on the enemy based on the damage dealt. Flammability is a debuff that lasts for 8 seconds on Monsters and grants all Fire Damage against the enemy (including the hit that applied Flammability) a chance to Ignite that enemy equal to their Flammability magnitude. Flammability lasts for 4 seconds on Players.
* Multiple hits can stack up Flammability independently, meaning that a target being hit frequently and/or hard enough will consistently have 100% chance to be ignited.
* Effects which don't Hit but Ignite targets as though they did (such as from Incinerate or Ignited Ground) also inflict Flammability, but are not able to ignite targets until the target has 100% Flammability.
* Anything that removes, consumes or grants immunity to Ignite does the same for Flammability.
* These changes do not affect how ignite itself functions or is calculated once it has been applied.
}}
{{Version history table row|0.2.0|
* Many Fire Skills now visually burn grass in areas.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{Navbox Skills}}
{{sister|poewiki=Fire damage}}
