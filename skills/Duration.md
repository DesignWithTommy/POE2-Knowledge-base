# Duration
source: https://www.poe2wiki.net/wiki/Duration
last_edit: 2025-12-24T16:42:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Game mechanics, Gem tags, Pages with broken skill links

{{Keyword infobox|DurationSkill}}
Duration refers to the length of time of an effect. Duration encompasses multiple effects, such as the time a skill persists, the length of time a buff or debuff lasts, and the interval in which an effect occurs.

## Skill effect duration
Changes to the stat skill effect duration will only affect the duration of skills with the duration tag. Many other duration stats can be found on the passive skill tree, usually referring to the duration of a single type of effect.

Duration can be reduced up to 99% which causes durations to expire almost immediately; duration effects will not occur if reduced by 100% or higher.

Some skill effects benefit more from having more skill duration, while other benefit from having less, and sometimes both. For example, decreasing the skill duration on Shard Scavenger will allow you to gain an instant reload and grenade cooldown uses from the skill more frequently, but it will decrease the amount of time the buff that grants unlimited ammo lasts.

## Other durations
* Buff/Debuff/Ailment/Curse/Mark duration: Affects the length of time the corresponding effect lasts on a target
* Charge duration: Affects the length of time charges last before all charges gets removed
* Minion/Totem duration: Affect the length of time before a temporary minion or totem expires and dies
* Flask/Charm effect duration: Affects the length of time a flask or charm provides its effect
* Grenade detonation time: Affects the length of time before a grenade explodes
* Hazard duration: Affects the length of time hazards left behind by a skill lasts

## Gems
A list of gems with the Duration gem tag:

## Related skills
The following skills have the Duration gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Duration")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Duration")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Duration")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%skill effect duration%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
### Skill effect duration
The following passive skills are related to skill effect duration:
{{Query base passive skills
|where=
  passive_skill_stats.id = "skill_effect_duration_+%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%skill_effect_duration%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to skill effect duration:
{{Query ascendancy passive skills
|where=passive_skill_stats.id = "skill_effect_duration_+%"
}}

### Keystones
The following Keystones are related to skill effect duration:
{{Query keystone passive skills
|where=passive_skill_stats.id = "keystone_wildsurge_incantation"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
