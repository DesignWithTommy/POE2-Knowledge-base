# Power charge
source: https://www.poe2wiki.net/wiki/Power_charge
last_edit: 2026-09-12T05:13:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Charges, Pages with broken skill links

Power charges are a resource that players can gain and generate in various ways. Charges do not inherently grant bonuses to the character or monsters; they are used to empower skills by being consumed by them.

Power charges, like other charges, have a default duration of 15 seconds and a maximum of 3.

## Related skills
### Consumers
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") 
  AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (
    items.stat_text LIKE "%power charge%" 
    OR skill_gems.gem_description LIKE "%power charge%"
  )
  AND NOT (
  (
    items.stat_text LIKE "%grant% a power charge%" 
    OR skill_gems.gem_description LIKE "%grant% a power charge%"
    OR items.stat_text LIKE "%gain% a power charge%" 
    OR skill_gems.gem_description LIKE "%gain% a power charge%"
  ) 
  AND NOT (
    items.stat_text LIKE "%granted% a power charge%" 
    OR skill_gems.gem_description LIKE "%granted% a power charge%"
  ))
}}

### Producers
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") 
  AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (
    items.stat_text LIKE "%grant% a power charge%" 
    OR skill_gems.gem_description LIKE "%grant% a power charge%"
    OR items.stat_text LIKE "%gain% a power charge%" 
    OR skill_gems.gem_description LIKE "%gain% a power charge%"
  ) 
  AND NOT (
    items.stat_text LIKE "%granted% a power charge%" 
    OR skill_gems.gem_description LIKE "%granted% a power charge%"
  )
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%power charge%" OR skill_gems.gem_description LIKE "%power charge%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%power charge%" OR skill_gems.gem_description LIKE "%power charge%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Power Charge%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to power charges:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%power_charge%" 
  OR passive_skills.stat_text LIKE "%power%charge%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%power_charge%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to power charges:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%power%charge%"
  OR passive_skills.name = "Advanced Thaumaturgy"
}}

### Keystones
The following Keystones are related to power charges:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%power charge%"
     OR passive_skills.name = "Conduit"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* The Base duration for Endurance, Frenzy and Power Charges is now 15 seconds (previously 20).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Endurance charge
* Frenzy charge

{{Sister|poewiki}}
