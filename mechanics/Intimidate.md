# Intimidate
source: https://www.poe2wiki.net/wiki/Intimidate
last_edit: 2025-12-16T16:15:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs

{{status
| name                   = Intimidated
| type                   = Debuff
| icon                   = Intimidate status icon.png
| description            = You are Intimidated, increasing Damage taken and reducing Damage dealt
}}
{{Keyword infobox|Intimidate}}
Intimidate (or Intimidated) is a debuff that causes the affected target to take 10% increased damage and deal 10% reduced damage.

## Mechanics
## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%intimidate%"
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=item_stats._pageID=items._pageID
|where=items.stat_text LIKE "%intimidate%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
These passive skills are related to Intimidate:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%intimidate%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{sister|poewiki=Blinded}}
