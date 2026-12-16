# Empowered skill
source: https://www.poe2wiki.net/wiki/Empowered_skill
last_edit: 2026-12-11T20:03:13Z
categories: Articles with missing files, Combat mechanics

{{Keyword infobox|Empowered}}
An Empowered Skill refers to a skill which has gained special properties, or "empowered", by the effects of another skill, such as a warcry, or modifier.

## Mechanics
Empower does not inherently grant any bonuses, but sources of empower can grant specific bonuses to empowered skills. Multiple empower effects can apply to a single skill.

## Related effects
* Ancestral Boost
* Lunaris Boost
* Vampiric Boost

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%Empower%" OR skill_gems.gem_description LIKE "%Empower%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%Empower%" OR skill_gems.gem_description LIKE "%Empower%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%Empower%" OR skill_gems.gem_description LIKE "%Empower%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Empower%" AND items.stat_text NOT LIKE "%Empowers%boss%"
|large=1
|level=1
|stat=1
}}

## Passives
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%Empower%"
AND passive_skills.id NOT LIKE "%Atlas%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Fixed some cases where two effects Empowering one skill use would not stack as expected.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
