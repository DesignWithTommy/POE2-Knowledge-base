# Attack
source: https://www.poe2wiki.net/wiki/Attack
last_edit: 2025-12-22T15:02:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Combat mechanics, Gem tags

{{Keyword infobox|Attack}}
Attacks are skills that directly use your equipped weapon to damage enemies. Spells are not attacks.

The base damage, attack speed and critical hit chance of an attack are determined using your weapon's stats unless a skill says otherwise.

Attacks do not necessarily deal physical damage, they can deal any damage type.

## Gems
A list of gems with the Attack gem tag:

### Skill gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Attack"
   AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Spirit gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Attack"
   AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Support gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Attack"
   AND items.class_id LIKE "Support Skill Gem"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Related passive skills
### Attack damage
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "attack_damage%"
 OR passive_skill_stats.id LIKE "%attack_skills%damage%"
 OR passive_skill_stats.id IN ("physical_attack_damage_+%", "cold_attack_damage_+%", "fire_attack_damage_+%", "lightning_attack_damage_+%", "elemental_damage_with_attack_skills_+%")
}}

### Attack speed
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "attack_speed%"
  OR passive_skill_stats.id LIKE "attack_and_cast_speed%"
}}

### Attack area damage
{{Query base passive skills
|where=
  passive_skill_stats.id = "attack_area_damage_+%"
}}

### Attack area of effect
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%attack_area_of_effect_+%"
}}

### Attack critical hit chance
{{Query base passive skills
|where=
  passive_skill_stats.id = "attack_critical_strike_chance_+%"
}}

### Attack critical damage bonus
{{Query base passive skills
|where=
  passive_skill_stats.id = "attack_critical_strike_multiplier_+"
}}

### Miscellany
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%attack%"
  AND passive_skill_stats.id NOT IN ("physical_attack_damage_+%", "elemental_damage_with_attack_skills_+%", "attack_speed_+%", "attack_area_damage_+%", "attack_area_of_effect_+%", "attack_critical_strike_chance_+%", "attack_critical_strike_multiplier_+")
  AND passive_skill_stats.id NOT LIKE "%attack_damage%"
  AND passive_skill_stats.id NOT LIKE "%attack_skills%damage%"
  AND passive_skill_stats.id NOT LIKE "%attack_speed%"
  AND passive_skill_stats.id NOT LIKE "%attack_and_cast_speed%"
  AND passive_skill_stats.id NOT LIKE "%bow%"
  AND passive_skill_stats.id NOT LIKE "%empower%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skills.stat_text LIKE "%attack%"
  AND passive_skills.stat_text NOT LIKE "%totem%attack%"
  AND passive_skills.stat_text NOT LIKE "%minion%attack%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to attacks:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%attack%"
  AND passive_skill_stats.id NOT LIKE "totem_skill_attack%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
