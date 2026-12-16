# Frenzy charge
source: https://www.poe2wiki.net/wiki/Frenzy_charge
last_edit: 2025-12-26T14:46:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Charges, Pages with broken skill links

Frenzy charges are a resource that players can gain and generate in various ways. Charges do not inherently grant bonuses to the character or monsters; they are used to empower skills by being consumed by them.

Frenzy charges, like other charges, have a default duration of 15 seconds and a maximum of 3.

## Related skills
### Consumers
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND ((items.stat_text LIKE "%frenzy charge%" OR skill_gems.gem_description LIKE "%frenzy charge%") AND (skill_gems.gem_description LIKE "%consume% Frenzy Charge%" OR skill_gems.gem_description LIKE "%consume% Frenzy Charge%" OR skill_gems.gem_description LIKE "%expend% Frenzy Charge%") AND skill_gems.gem_description NOT LIKE "%grant% Frenzy Charge%")
}}

### Producers
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND ((items.stat_text LIKE "%frenzy charge%" OR skill_gems.gem_description LIKE "%frenzy charge%") AND NOT (skill_gems.gem_description LIKE "%consume% Frenzy Charge%" OR skill_gems.gem_description LIKE "%consume% Frenzy Charge%" OR skill_gems.gem_description LIKE "%expend% Frenzy Charge%") OR skill_gems.gem_description LIKE "%grant% Frenzy Charge%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%frenzy charge%" OR skill_gems.gem_description LIKE "%frenzy charge%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%frenzy charge%" OR skill_gems.gem_description LIKE "%frenzy charge%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Frenzy Charge%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to frenzy charges:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%frenzy_charge%" OR passive_skills.stat_text LIKE "%frenzy charge%"
  OR passive_skills.stat_text LIKE "%frenzy%charge%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%frenzy_charge%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to frenzy charges:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%frenzy%"
  OR passive_skills.name = "Advanced Thaumaturgy"
}}

### Keystones
The following Keystones are related to frenzy charges:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%frenzy charge%"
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
* Power charge

{{Sister|poewiki}}
