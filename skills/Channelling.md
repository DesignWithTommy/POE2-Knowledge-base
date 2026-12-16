# Channelling
source: https://www.poe2wiki.net/wiki/Channelling
last_edit: 2026-12-10T12:36:51Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags, Item tables without results, Pages with broken skill links

{{keyword infobox|Channelling}}
Channelling is a gem tag on some skills. It applies to skills that continue a single use of the skill for as long as you hold them, rather than an individual use with a set cast speed or attack speed.

Some channelling skills charge up but do not attack until released, while others continuously attack while the skill is held.

## Mechanics
### Perfect Timing
Channelling skills that are meant to be released will have a window of time while channelling called Perfect Timing. When this occurs, a red shine will occur around the user. Releasing the channel while within the Perfect Timing window will often provide various benefits such as more damage or additional effects.

## Related skills
The following skills have the Channelling gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Channelling")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Channelling")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Channelling")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%channel%" AND items.stat_text NOT LIKE "%non-channelling%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to channelling:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%channel%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%channel%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to channelling:
{{Query ascendancy passive skills
|where=passive_skills.name = "Against the Anvil"
  OR passive_skills.name = "Kelari's Judgment"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Channelled strike skills can now be Ancestrally Boosted. The spirit will channel the skill for as long as the player did, capped by the skill's sustain time for sustained skills.
* If a channelled skill ends or is interrupted without you releasing the input for the skill, it will now only be used again if you release and re-press the input, rather than being used again as soon as possible. Parry is an exception to this behaviour.
}}
{{Version history table row|0.5.0b|
* Fixed a bug that could cause the movement speed penalty for using a skill to not apply when quickly tapping a channelled skill.
}}
{{Version history table row|0.5.0|
* Fixed a bug where channelled skills could not be interrupted by another channelled skill.
}}
{{Version history table row|0.1.1c|
* Channelled skills which scale their costs with attack/cast speed modifiers now explicitly describe this.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Channelling skill}}
