# Overflow
source: https://www.poe2wiki.net/wiki/Overflow
last_edit: 2026-01-27T03:25:58Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Resources

{{Keyword infobox|Overflow}}
Overflow is a keyword which allows you to recover life, mana, or energy shield past its maximum, up to 150% of the maximum. 

## Mechanics
Overflowed resources cannot be recovered through any other means other than the source of overflow. It does not affect your maximum resource values.

## Related skills
{{Skill table
|where = skill_gems.gem_description LIKE "%overflow%"
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%overflow%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
### Ascendancy passive skills
The following Ascendancy passive skills are related to overflow:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%overflow%"
  OR passive_skills.name = "Sanguimancy"
  OR passive_skills.name = "Faith is a Choice"
}}

### Timeless Jewel keystone passive skills
The following Timeless Jewel keystones are related to overflow:
{{Passive skill table
|q_where = passive_skills.id LIKE "%keystone%" AND
 (passive_skills.id LIKE "%kalguur%" 
  OR passive_skills.id LIKE "%abyss%") AND
  passive_skills.is_atlas_passive = false AND
passive_skills.stat_text LIKE "%overflow%"
|stat_text=1
|large=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Overflow effects on Life, Mana and Energy Shield can now Overflow the maximum by up to 1.5 times (from 2 times).
}}
{{Version history table row|0.1.0f|
* Fixed a bug where if a player changed their maximum life, energy shield or mana (such as through equipping and unequipping items) their current life, energy shield, mana, overcapped mana, or overcapped energy shield would also increase.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
