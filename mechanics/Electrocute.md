# Electrocute
source: https://www.poe2wiki.net/wiki/Electrocute
last_edit: 2026-12-09T14:31:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Articles with missing files

{{Keyword infobox|Electrocute}}
Electrocute is a non-damaging ailment that sets action speed to 0, immobilising a target. Electrocute is usually inflicted by lightning damage, but lightning damage cannot inflict electrocute by default.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%electrocut%" OR skill_gems.gem_description LIKE "%electrocut%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%electrocut%" OR skill_gems.gem_description LIKE "%electrocut%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%electrocut%" OR skill_gems.gem_description LIKE "%electrocut%")
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%electrocute%" OR items.stat_text LIKE "%electrocution%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to electrocution:
{{Query base passive skills
|where= passive_skills.stat_text LIKE "%electroc%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer has Supported Skills cannot inflict Shock.
}}
{{Version history table row|0.2.0e|
* Fixed a bug where Electrocute was not counting towards "per Elemental Ailment on the Enemy".
}}
{{Version history table row|0.2.0|
* Electrocute now builds up roughly 44% slower on non-players.
* Magic enemies are now Primed for Electrocution when they have at least 50% Electrocution buildup, Rare at 60%, and Unique at 70% (previously 60%, 70%, and 80% respectively).
}}
{{Version history table row|0.1.0e|
* Electrocute is now 25% harder to Buildup. (But the Damage Penalty has been removed from the Support Gem)
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
