# Glory
source: https://www.poe2wiki.net/wiki/Glory
last_edit: 2026-09-14T20:49:34Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Resources

{{Keyword infobox|Glory}}
Glory is a conditional resource required to use for certain skills. Each skill that use Glory generates Glory in different ways. Glory is tracked individually for each skill, and Glory is lost over time after not gaining any for a certain amount of time.

## Mechanics
Skills cannot gain Glory while it is active, except for Banner skills. The skill must also be enabled in your current weapon set in order for it to gain Glory.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%Glory%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%Glory%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%Glory%")
}}

## Related augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND (augments.stat_text LIKE "%glory%" OR augments.stat_text_bonded LIKE "%glory%")
|large=1
|drop_level=1
|augment_stats=1
|augment_stats_bonded=1
|augment_limit=1
}}

## Related passive skills
The following passive skills are related to Glory:
### Generic Glory
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%Glory%" AND passive_skill_stats.id NOT LIKE "%banner%"
}}

### Banner Glory
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%Glory%" AND passive_skill_stats.id LIKE "%banner%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%glory%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to Glory:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%Glory%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0c|
* Glory generation now has a 0.5 second cooldown per enemy (previously 2 seconds).
}}
{{Version history table row|0.3.0|
* Glory is now a general resource used by certain skills and is no longer specific to Heavy Stun.{{undocumented}}
* Glory now decays if you haven't gained any for 15 seconds (previously 30 seconds).
* Banners no longer gain Valour (or have any other Valour related stats), but instead generate Glory when you attack enemies. They all require 200 Glory to place. Unlike other Glory-based skills, Banners can gain Glory while the Banner is placed. All sources of Banner Valour Gained have been replaced with Banner Glory Generated.
}}
{{Version history table row|0.2.0e|
* Glory (used by Hammer of the Gods and Spear of Solaris) is now no longer consumed if you are interrupted while using the skill.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist}}
