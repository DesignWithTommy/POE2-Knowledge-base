# Caustic ground
source: https://www.poe2wiki.net/wiki/Caustic_ground
last_edit: 2025-04-16T19:39:35Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ground effects, Item tables without results

{{status
| name                   = Caustic Ground
| type                   = Debuff
| description            = You are taking Chaos Damage from standing in Caustic Ground.
}}
{{status
| name                   = Caustic Ground
| type                   = Debuff
| icon = Caustic Ground (Purple Spores) status icon.png
| description            = You are taking Chaos Damage from standing in Caustic Ground.
}}

Caustic ground is a detrimental ground effect that deals chaos damage over time. The amount of damage per second inflicted by caustic ground depends on its source.

## Mechanics
## Related gems
### Skill gems
The following skill gems are related to Caustic Ground:
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=(items.class_id="Active Skill Gem" OR items.class_id="Meta Skill Gem") AND (items.stat_text LIKE "%Caustic Ground%" OR skill_gems.gem_description LIKE "%Caustic Ground%")
}}

### Support gems
The following support gems are related to Caustic Ground:
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Support Skill Gem" AND (items.stat_text LIKE "%Caustic Ground%" OR skill_gems.gem_description LIKE "%Caustic Ground%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Caustic Ground%"
|large=1
|level=1
|stat=1
}}

## Passives
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%Caustic ground%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
