# Blind
source: https://www.poe2wiki.net/wiki/Blind
last_edit: 2026-12-11T13:30:05Z
categories: Articles with missing files, Debuffs, Pages with broken skill links

{{status
| name                   = Blinded
| type                   = Debuff
| icon = Blind status icon.png
| description = You are significantly less accurate 
}}
{{Keyword infobox|Blind}}
{{about|the debuff|the support gem|Blind (support gem)}}

Blind (or Blinded) is a debuff that lessens the accuracy and the evasion of the affected target by 20% and lowers the light radius to the minimum value.

## Mechanics
The base duration of Blind is 4 seconds. The effects of the debuff can be scaled by Blind effect.

Blind can be also inflicted through whirlwinds and smoke clouds from the Shroud Walker monster modifier.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%blind%" OR skill_gems.gem_description LIKE "%blind%")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%blind%" OR skill_gems.gem_description LIKE "%blind%")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%blind%" OR skill_gems.gem_description LIKE "%blind%")
}}

## Related unique items
{{Drop enabled unique item table|
  tables=item_stats|
  join=item_stats._pageID=items._pageID|
  where=items.stat_text LIKE "%blind%"|
  large=1|
  level=1|
  stat=1}}

## Related passive skills
The following passive skills are related to blind:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%blind%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Removed sources of Armour Break, Blind, Daze and Impale from the Passive Skill Tree. These debuffs were all trivially obtainable, causing them to feel more like checkboxes than rewarding scaling vectors, and making them harder to inflict allows them to be more powerful and have more interesting interactions for builds that invest in them.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{sister|poewiki=Blinded}}
