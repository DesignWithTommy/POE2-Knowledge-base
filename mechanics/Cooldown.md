# Cooldown
source: https://www.poe2wiki.net/wiki/Cooldown
last_edit: 2026-12-09T15:36:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Game mechanics

{{Keyword infobox|CooldownRecovery}}
Some skills have a cooldown. This is a timer which prevents the skill from being immediately reactivated. If a skill has a 5 second cooldown, then after it is used, it cannot be used again for 5 seconds afterwards.

The length of cooldowns can be altered, usually by the cooldown recovery rate stat. This stat effectively divides the length of a cooldown, so an increase in recovery rate will make the cooldown smaller. Cooldowns can be bypassed with certain effects, ignoring the skill's current cooldown timer, but also resetting it.

By default, cooldowns begin from when the skill goes off (when the skill effect happens). However, some skills will specify that the cooldown does not begin until some condition is met, such as the skill's duration expiring.

## Skills that affect cooldowns
* {{sl|Shard Scavenger}}
* {{sl|Time Snap}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%cooldown%" AND items.stat_text NOT LIKE "%cooldown%time:%")
  OR items.name = "Khatal's Rejuvenation"
}}

## Related unique items
The following unique items are related to Cooldown skills:

{{Drop enabled unique item table
|where=items.stat_text LIKE "%Cooldown%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to cooldown:
### Generic
{{Query base passive skills
|where=passive_skill_stats.id = "base_cooldown_speed_+%"
}}

### Minions
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%minion%cooldown%"
}}

### Warcries
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%warcry%cooldown%"
}}

### Grenades
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%grenade%cooldown%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%cooldown%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to cooldown:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%cooldown%"
OR passive_skills.name IN ("Unbound Encore")
}}

## See also
*Concentration

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Player Skill cooldowns have had their functionality adjusted:
* Most skills with cooldowns are now put on cooldown when their effect begins, rather than immediately when you begin to use the skill. This means being interrupted no longer puts a skill on cooldown.
* Bypassing a skill's cooldown now also restarts its cooldown.
* Improved and standardised some stat descriptions relating to cooldowns.
}}
{{Version history table end}}

{{sister|poewiki}}
