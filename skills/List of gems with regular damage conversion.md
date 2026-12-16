# List of gems with regular damage conversion
source: https://www.poe2wiki.net/wiki/List_of_gems_with_regular_damage_conversion
last_edit: 2026-05-15T18:55:18Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Skill lists

List of gems that have inherent regular damage conversion.

__TOC__

## List
### Skills
{{Skill table
|tables=skill_stats_per_level, skill
|join=skill_gems._pageID=skill_stats_per_level._pageID, skill_gems._pageID=skill._pageID
|where=items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND skill.stat_text LIKE "%convert% damage%"
|level=yes
|int=yes
|dex=yes
|str=yes
|q_orderBy=items.class_id,items.name
}}

### Support gems
{{Skill gem table
|tables=skill_stats_per_level, skill
|join=skill_gems._pageID=skill_stats_per_level._pageID, skill_gems._pageID=skill._pageID
|where=items.class_id IN ("Support Skill Gem") 
  AND skill.stat_text LIKE "%convert% damage%"
|level=yes
|int=yes
|dex=yes
|str=yes
|q_orderBy=items.class_id,items.name
}}

{{sister|poewiki=List of skill gems converting damage}}
