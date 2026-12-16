# Offering
source: https://www.poe2wiki.net/wiki/Offering
last_edit: 2026-10-01T19:18:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Allies, Keywords

{{Keyword infobox|Offering}}
Offering skills are minion skills that kills one of your skeleton minion to summon a bone spike that provide its allies with a buff. The bone spike itself counts as a minion.

## Skill Gems
### Active skill gems
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Active Skill Gem" AND (items.name LIKE "%offering%")
}}

### Support skill gems
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Support Skill Gem" AND (items.stat_text LIKE "%offering%")
}}

## Related passive skills
The following passive skills are related to offering:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%offering%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to offering:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%offering%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.1c|
* Improved targeting behaviour for Offering skills when using a controller.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
