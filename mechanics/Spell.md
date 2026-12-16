# Spell
source: https://www.poe2wiki.net/wiki/Spell
last_edit: 2026-05-17T14:17:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags

{{Keyword infobox|Spell}}
Spells are skills that are cast or triggered by the user which can deal damage to an enemy or apply positive or negative effects to the caster, allies, or enemies. It is one of the two major categories for skills, the other being attacks. Unlike attacks, spells are not affected by accuracy or evasion. 

## Gems
A list of gems with the Spell gem tag:

### Skill gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Spell"
   AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
|cast_time=yes
}}

### Spirit gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Spell"
   AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Support gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Spell"
   AND items.class_id LIKE "Support Skill Gem"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Related passive skills
The following passive skills are related to spells:

### Spell damage
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%spell_damage_+%"
}}

### Cast speed
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%cast_speed_+%"
}}

### Spell area damage
{{Query base passive skills
|where=passive_skill_stats.id = "spell_area_damage_+%"
}}

### Spell area of effect
{{Query base passive skills
|where=passive_skill_stats.id = "spell_area_of_effect_+%"
}}

### Spell critical hit chance
{{Query base passive skills
|where=passive_skill_stats.id = "spell_critical_strike_chance_+%"
}}

### Spell critical damage bonus
{{Query base passive skills
|where=passive_skill_stats.id = "base_spell_critical_strike_multiplier_+"
}}

### Miscellany
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%spell%"
  AND passive_skill_stats.id NOT IN ("spell_critical_strike_chance_+%", "base_spell_critical_strike_multiplier_+", "spell_area_damage_+%", "spell_area_of_effect_+%")
  AND passive_skill_stats.id NOT LIKE "%spell_damage_+%"
  AND passive_skill_stats.id NOT LIKE "%cast_speed_+%"
  AND passive_skill_stats.id NOT LIKE "%offering%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skill_stats.id LIKE "%spell%" OR passive_skill_stats.id LIKE "%cast%")
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to spells:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%spell%"
}}

### Keystones
The following Keystones are related to spells:
{{Query keystone passive skills
|where=
   passive_skills.stat_text LIKE "%spell%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
