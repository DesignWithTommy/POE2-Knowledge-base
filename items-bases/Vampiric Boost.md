# Vampiric Boost
source: https://www.poe2wiki.net/wiki/Vampiric_Boost
last_edit: 2026-12-11T20:42:47Z
categories: Combat mechanics, Item tables without results, Pages with broken keywords, Pages with script errors

{{Keyword infobox|VampiricBoost}}

Vampiric Boost empowers one use of a skill that can hit. The skill will deal 30% more physical damage and leech 30% of physical damage dealt as life.

## Mechanics
## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text like "%vampiric%boost%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text like "%vampiric%boost%"
}}

## Related passive skills
The following passive skills are related to vampiric boost:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%vampiric%boost%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Introduced to the game.
}}
{{Version history table end}}
