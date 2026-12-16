# Withered
source: https://www.poe2wiki.net/wiki/Withered
last_edit: 2026-12-08T14:59:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs

{{status
| name                   = Withered
| type                   = 
| icon                   = Withered status icon.png
| description            ={{c|normal|}}
}}
{{Keyword infobox|Withered}}
Withered is a non-damaging Debuff that causes the target to take increased damage over time.

__TOC__

## Mechanics
Withered is a debuff with the effect 5% increased Damage over Time taken and can stack up to 10 times. Each stack of Withered has its own duration.

Since each stack applies its effect individually, increased/decreased effect of Withered only takes effect in 20% increments.

The Withering Disintegration keystone causes Withered to also increase chaos damage taken, but prevents the user from dealing damage over time.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%wither%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%wither%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%wither%")
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%wither%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to withered:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%wither%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Withered debuff now inflicts 5% increased Damage over time Taken, and can be inflicted up to 10 times (Previously inflicted 5% increased Chaos Damage Taken).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
