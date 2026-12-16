# Surpassing chance
source: https://www.poe2wiki.net/wiki/Surpassing_chance
last_edit: 2026-05-28T23:18:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Item tables without results

{{keyword infobox|SurpassChance}}
Surpassing chance is a mechanic which allows certain chance based effects to occur multiple times if the base chance exceeds 100%.

Instead of the chance capping at 100%, there is no upper limit to the chance stat. If it does go above 100% it will trigger once plus have a chance of an additional trigger equal to the excess chance. This repeats every 100% chance.

For example, a 240% chance would give two guaranteed occurrences and a 40% chance of a third.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%surpassing%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%surpassing%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%surpassing%")
}}

## Modifiers
{{Query spawnable modifiers
|where=
  mods.stat_text LIKE "%surpassing%"
  AND mods.domain = 1
  AND mod_spawn_weights.value > 0
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* "Overcap Chance" renamed to "Surpassing Chance".{{Undocumented}}
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}
