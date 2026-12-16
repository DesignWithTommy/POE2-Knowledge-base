# Skill speed
source: https://www.poe2wiki.net/wiki/Skill_speed
last_edit: 2026-06-14T02:21:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Pages with broken skill links

{{Keyword infobox|SkillSpeed}}
{{distinguish|Action speed|Movement speed}}
Skill speed is the generic form of stats affecting the time to use various skills, which affects the animations or delays of the skill.

__TOC__

## Mechanics
Skill speed is a separate multiplier from action speed, which is affected by slows.

### Variants of skill speed
More specific variants of skill speed only applicable to specific types of skills stack additively with skill speed. Examples include:

* Attack speed for attacks and crossbow reload speed
* Cast speed for spells
* Throw speed for traps
* Totem placement speed for totems
* Warcry speed for warcries
* Reload speed for crossbows (also directly scaled by local attack speed)

### Use time penalties
Certain skills (e.g. Whirling Assault) have an inherent penalty to use time (e.g. +# seconds to Total Attack Time). This value is added after other modifiers to skill speed are calculated; therefore, this penalty cannot be modified by skill speed modifiers.

### Calculations
The final use time of a skill can be determined by converting a skill's use time into uses per second, then applying modifiers to skill speed or variants thereof.

For example, a skill that has a base use time of 0.8 seconds has a use speed of 1.25 per second. If the player has 40% increased total skill speed, the use speed is now 1.25 * (1 + 0.4) = 1.75. The final use time of the skill is 1/1.75 = 0.57 seconds.

Alternatively, it can be calculated as

{{math
|display=block
|indent=1
|formula= usetime_{Final} = (\frac{usetime_{Base} }{(1 + (skill speed\%/100))}) + usetime_{Penalty}
}}

### Skill use per second limit
Non-channelling actions can be performed once per server frame, which is 33 milliseconds. This means you can perform up to 30.3 actions per second. Reducing a skill attack/cast time to go below 0.033 seconds can you to lose DPS due to missed frames, despite the fact the tooltip will calculate the DPS as if this actions per server tick limitation did not exist.

## Related passive skills
### Skill speed
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "skill_speed%"
}}

### Attack speed
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%attack_speed%"
  OR passive_skill_stats.id LIKE "attack_and_cast_speed%"
}}

### Cast speed
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "cast_speed%"
  OR passive_skill_stats.id LIKE "attack_and_cast_speed%"
}}

### Totem placement speed
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "summon_totem_cast_speed_+%"
}}

### Warcry speed
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "warcry_speed%"
}}

### Reload speed
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "reload_speed%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
 AND (passive_skill_stats.id LIKE "%skill_speed%"
  OR passive_skill_stats.id LIKE "%attack_speed%"
  OR passive_skill_stats.id LIKE "%cast_speed%"
  OR passive_skill_stats.id LIKE "%summon_totem_cast_speed%"
  OR passive_skill_stats.id LIKE "%warcry_speed%"
  OR passive_skill_stats.id LIKE "%reload_speed%")
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to skill speed:
{{Query ascendancy passive skills
|where= passive_skill_stats.id LIKE "%skill_speed%"
  OR passive_skill_stats.id LIKE "%attack_speed%"
  OR passive_skill_stats.id LIKE "%cast_speed%"
  OR passive_skill_stats.id LIKE "%summon_totem_cast_speed%"
  OR passive_skill_stats.id LIKE "%warcry_speed%"
  OR passive_skill_stats.id LIKE "%reload_speed%"
}}

### Keystones
The following Keystones are related to skill speed:
{{Query keystone passive skills
|where= passive_skills.stat_text LIKE "%speed%"
  AND passive_skills.stat_text NOT LIKE "%movement speed%"
  AND passive_skills.stat_text NOT LIKE "%projectile%speed%"
}}

## Related unique items
### Items with notable Skill Speed
{{Drop enabled unique item table
|where= items.stat_text LIKE "%skill speed%" 
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Items with notable Cast Speed
{{Drop enabled unique item table
|where= items.stat_text LIKE "%cast speed%" 
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
