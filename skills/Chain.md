# Chain
source: https://www.poe2wiki.net/wiki/Chain
last_edit: 2025-12-21T16:19:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Gem tags, Item tables without results, Pages with broken skill links

{{Keyword infobox|Chain}}
Chain is a property that skills, often projectiles, can have, allowing it to redirect towards nearby targets. Chaining is applied last, after any piercing or forking is exhausted.

Chain can be divided into two categories, chain from enemies and chain from terrain.

## Mechanics
Because only one projectile behaviour can occur per collision, a projectile will not chain from enemies if the projectile is also able to pierce or fork. But a projectile can chain from terrain after piercing or forking an enemy.

Projectiles can only chain from terrain once unless otherwise specified. The chance to chain from terrain stacks additively.

## Related skills
The following skills have the Chaining gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Chaining")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Chaining")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Chaining")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%chain%"
  OR items.name = "Cadiro's Gambit"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to chain:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%chain%"
}}

### Timeless Jewel keystone passive skills
The following Timeless Jewel keystones are related to chain:
{{Passive skill table
|q_where = passive_skills.id LIKE "%keystone%" AND
 (passive_skills.id LIKE "%kalguur%" 
  OR passive_skills.id LIKE "%abyss%") AND
  passive_skills.is_atlas_passive = false AND
passive_skills.stat_text LIKE "%chain%"
|stat_text=1
|large=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Fixed a bug where projectiles that cannot chain, such as Lightning arrow, were chaning off of terrain.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{navbox Skills}}
{{sister|poewiki}}
