# Combo
source: https://www.poe2wiki.net/wiki/Combo
last_edit: 2026-12-10T01:40:43Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results

{{Keyword infobox|Combo}}
Combo is a counter that tracks the number of melee strikes done by the character in the last 6 seconds. It is used for certain skills and support effects.

## Mechanics
Combo count is tracked and consumed separately for each skill which requires or benefits from it. Upon gaining Combo, the Combo counter will increment for each skill that utilizes Combo in some way. Skills which consume combo can still contribute combo count to other combo skills.

Combo is lost on weapon swap, but only if the actual weapon is switched. However, Combo cannot be built for skills not assigned to the currently used weapon set. Therefore, to be able to retain Combo between weapon sets, you must lock your weapon to both weapon sets and have the skill enabled on both weapon sets.

Combo can only be gained by melee strike hits once per strike - additional combo cannot be gained by hitting multiple enemies with a strike or from additional Ancestral Boost targets.

Martial Master allows projectile and area of effect hits to build combo, but still only once per attack. Chaining or sustained attack hits will not generate additional combo. It also allows skills that consume combo to generate combo for itself.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%combo%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%combo%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%combo%")
}}

## Related passive skills
The following passive skills are related to combo:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%combo%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to combo:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%combo%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Combo falloff now always occurs after 6 seconds, rather than being set individually by Skill and Support gems.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
