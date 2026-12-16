# Remnant
source: https://www.poe2wiki.net/wiki/Remnant
last_edit: 2026-06-26T01:00:58Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags, Pages with broken skill links

{{about|the skill mechanic and associated gem tag|the encounter type|Verisium Remnant}}
{{Keyword infobox|Remnant}}
Remnant is a gem tag for skills which create Remnants, objects which can be picked up by moving near them.

## Mechanics and Interactions
Stats worded as "when you collect a Remnant" do not give you the benefits of these stats when an Ally shares the effects of a Remnant with you.

## Related skills
The following skills have the Remnant gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Remnant")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Remnant")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Remnant")
}}

## Related augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND (augments.stat_text LIKE "%remnant%" OR augments.stat_text_bonded LIKE "%remnant%")
|large=1
|drop_level=1
|augment_stats=1
|augment_stats_bonded=1
|augment_limit=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%remnant%"
  OR items.name = "Spiteful Floret"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to remnants:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%remnant%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to remnants:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%remnant%"
  OR passive_skills.name = "Waking Dream"
}}

### Keystones
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%remnant%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Stats worded as "when you collect a Remnant" no longer give you the benefits of these stats when an Ally shares the effects of a Remnant with you.
}}
{{Version history table row|0.3.1|
* The base pickup radius for all Remnants has been increased by approximately 50%.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
