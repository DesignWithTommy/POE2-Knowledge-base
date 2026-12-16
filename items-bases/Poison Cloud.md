# Poison Cloud
source: https://www.poe2wiki.net/wiki/Poison_Cloud
last_edit: 2026-12-09T21:56:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results

Poison Clouds (or Gas Clouds) are created by some skills. They will apply necrotic poison to enemies within the cloud, and can be detonated by a detonator skill. Poisons from multiple gas clouds cannot stack.

## Mechanics
A target cannot be affected by multiple poisons from Gas Clouds at once.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%cloud%" AND skill_gems.gem_description LIKE "%poison%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%cloud%" AND skill_gems.gem_description LIKE "%poison%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%cloud%" AND skill_gems.gem_description LIKE "%poison%")
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Gas Clouds now always inflict a single Necrotic Poison that remains on the target for as long as they're in the cloud. They no longer repeatedly inflict new poisons while targets stay in the cloud. A target cannot be affected by multiple poisons from Gas Clouds at once.
* Poison clouds no longer detonate when they are touching an ignited enemy.
}}
{{Version history table row|0.1.1|
* Fixed a bug where Gas Clouds could spawn in unwalkable terrain.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
