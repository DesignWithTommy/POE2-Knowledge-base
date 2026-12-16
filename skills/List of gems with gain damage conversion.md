# List of gems with gain damage conversion
source: https://www.poe2wiki.net/wiki/List_of_gems_with_gain_damage_conversion
last_edit: 2026-05-15T19:00:39Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Skill lists

List of gems that have inherent gain damage conversion.

__TOC__

## List
### Skills
{{Skill table
|tables=skill_stats_per_level, skill
|join=skill_gems._pageID=skill_stats_per_level._pageID, skill_gems._pageID=skill._pageID
|where=items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND skill.stat_text LIKE "%gain% of%" AND skill.stat_text LIKE "%damage% as%"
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
  AND skill.stat_text LIKE "%gain% of%" AND skill.stat_text LIKE "%damage% as%"
|level=yes
|int=yes
|dex=yes
|str=yes
|q_orderBy=items.class_id,items.name
}}

{{sister|poewiki=List of skill gems adding a percentage of base damage}}
