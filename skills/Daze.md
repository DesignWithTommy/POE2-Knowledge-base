# Daze
source: https://www.poe2wiki.net/wiki/Daze
last_edit: 2026-12-11T13:30:15Z
categories: Debuffs, Item tables without results, Pages with broken skill links

{{Keyword infobox|Daze}}
Daze is a debuff which causes afflicted targets to receive 50% more Stun buildup.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%daze%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%daze%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%daze%"
}}

## Unique Items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%daze%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to daze:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%daze%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Removed sources of Armour Break, Blind, Daze and Impale from the Passive Skill Tree. These debuffs were all trivially obtainable, causing them to feel more like checkboxes than rewarding scaling vectors, and making them harder to inflict allows them to be more powerful and have more interesting interactions for builds that invest in them.
}}
{{Version history table row|0.3.0|
* (Passive tree) sources of Daze Buildup have been replaced with chance to Daze on Hit, with adjusted values.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
