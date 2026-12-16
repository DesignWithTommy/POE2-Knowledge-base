# Stat conversion
source: https://www.poe2wiki.net/wiki/Stat_conversion
last_edit: 2026-01-12T14:37:15Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Pages with broken skill links

{{distinguish|Damage taken as}}
{{for|conversion involving damage types|damage conversion}}
{{keyword infobox|StatConversion}}
Stat conversion is a conversion mechanic that converts one base stat into another base stat. The converted stats are only affected by modifiers to their new stat, and are not scaled through their original stat.

__TOC__

## Mechanics
Conversion can exist in two forms: 
* Regular conversion: e.g. #% of [stat] Converted to [stat]
* Gain conversion: e.g. Gain #% of [stat] as Extra [stat]

The difference between these forms is the effect they have on the original stat: Regular conversion removes the converted portion of the original stat, while gain conversion leaves it intact. Both occur simultaneously.

### Regular conversion
Stat conversion is calculated after combining any sources of base stats, but before any modifiers (e.g. increased or more evasion rating).

Converted stats do not get scaled by modifiers affecting the original stat; only the final stat is used for scaling. For example, if a percentage of evasion is converted to armour, the converted portion no longer scales with #% increased Evasion.

### "Gain" conversion
Gain conversion adds a value based on the total base value of relevant stats, without modifying the base value. Like regular conversion, this process occurs before any increased or more modifiers.

## Skills
### Regular conversion
{{Skill gem table
|tables=skill_stats_per_level, skill
|join=skill_gems._pageID=skill_stats_per_level._pageID, skill_gems._pageID=skill._pageID
|where=  skill.stat_text LIKE "%convert%" AND skill.stat_text NOT LIKE "%convert%damage%"
OR items.name LIKE "Atalui's Bloodletting"
|level=yes
|int=yes
|dex=yes
|str=yes
|q_orderBy=items.class_id,items.name
}}

### Gain conversion
{{Skill gem table
|tables=skill_stats_per_level, skill
|join=skill_gems._pageID=skill_stats_per_level._pageID, skill_gems._pageID=skill._pageID
|where=  skill.stat_text LIKE "%gain% of% as%" AND skill.stat_text NOT LIKE "%of%damage as%extra%" AND skill.stat_text NOT LIKE "%of%damage as%damage%"
AND items.name NOT LIKE "Eye of Winter"
AND items.name NOT LIKE "Mantra of Destruction"
|level=yes
|int=yes
|dex=yes
|str=yes
|q_orderBy=items.class_id,items.name
}}

## Unique items
### Regular conversion
{{Drop enabled unique item table
|where= items.stat_text LIKE "%convert%" AND items.stat_text NOT LIKE "%convert%damage%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Gain conversion
{{Drop enabled unique item table
|where= items.stat_text LIKE "%gain% of% as %" AND items.stat_text NOT LIKE "%of%damage as%extra%" AND items.stat_text NOT LIKE "%of%damage as%damage%"
OR items.stat_text LIKE "%gain%cost%as%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Passive skills
### Gained as extra damage
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%extra%damage%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skills.stat_text LIKE "%extra%damage%" OR passive_skills.stat_text LIKE "%convert%")
|large=1
|stat_text=1
}}

### Ascendancy passives
{{Query ascendancy passive skills
|where=
  passive_skill_stats.id LIKE "%gain%as%"
}}

### Keystones
{{Query keystone passive skills
|where=
  passive_skills.stat_text LIKE "%convert%"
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

{{sister|poewiki=Damage conversion}}
