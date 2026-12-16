# Damage redirection
source: https://www.poe2wiki.net/wiki/Damage_redirection
last_edit: 2026-09-08T05:14:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Damage

Damage redirection occurs when one entity (typically the player character or the wearer of a related item) would take damage, but an effect causes a different entity to take a portion of the damage instead.

__TOC__

## Mechanics
{{main|Receiving damage}}

Each unique effect is multiplicative, though identical sources of the same stat (e.g. multiple copies of Loyalty) stack additively. Damage redirection occurs after most layers of damage avoidance and mitigation on the original entity taking damage.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%taken from%before you%")
OR items.name = "Bone Offering"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%taken from%before you%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%taken from%before you%")
}}

## Unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%taken from%before you%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to damage redirection:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%takes_%_damage_before_you%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to damage redirection:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%taken from%before you%"
OR passive_skills.id LIKE "AscendancyHuntress2Notable9"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
