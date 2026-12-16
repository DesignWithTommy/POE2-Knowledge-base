# Movement
source: https://www.poe2wiki.net/wiki/Movement
last_edit: 2026-09-19T22:44:34Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Item tables without results, Pages with broken skill links

Movement refers to a character or monster's ability to move themselves a distance. Movement speed determines how fast a unit can move. A character is considered Moving while they are using their movement, and the opposite of Moving is Stationary.

Many skills have built-in movement, with some skills such as Whirling Slash and Boneshatter being able to replace traditional movement by simply repeatedly using the skill with sufficient skill speed. Most ranged attacks and spells allow movement with a movement speed penalty during the skill animation. For some skills, the movement can be adjusted depending on where the player is targeting. Teleportation (Ex. Blink, Lightning Warp) does not count as movement.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%moving%" OR skill_gems.gem_description LIKE "%moving%")
  AND NOT (items.stat_text LIKE "%removing%" OR skill_gems.gem_description LIKE "%removing%")
  AND skill_gems.gem_description NOT LIKE "%slow-moving%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%moving%" OR skill_gems.gem_description LIKE "%moving%")
  AND NOT (items.stat_text LIKE "%removing%" OR skill_gems.gem_description LIKE "%removing%") 
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%moving%" OR skill_gems.gem_description LIKE "%moving%") 
  AND NOT (items.stat_text LIKE "%removing%" OR skill_gems.gem_description LIKE "%removing%") 
}}

## Related unique items
### Moving
{{Drop enabled unique item table
|where= items.stat_text LIKE "%moving%" AND items.stat_text NOT LIKE "%removing%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Stationary
{{Drop enabled unique item table
|where= items.stat_text LIKE "%stationary%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to movement:
### Moving
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%moving%" AND passive_skill_stats.id NOT LIKE "%removing%"
  AND passive_skill_stats.id != "movement_speed_penalty_+%_while_performing_action"
}}

### Stationary
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%stationary%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skill_stats.id LIKE "%moving%" OR passive_skill_stats.id LIKE "%stationary%")
  AND passive_skill_stats.id NOT LIKE "%removing%"
|large=1
|stat_text=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Players and monsters now only count as moving while moving, rather than for the whole length of many animations that have some movement during some part of them.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
