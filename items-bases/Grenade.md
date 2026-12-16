# Grenade
source: https://www.poe2wiki.net/wiki/Grenade
last_edit: 2026-12-09T17:09:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags, Item tables without results

{{Keyword infobox|Grenade}}
Grenade is a gem tag on some Crossbow skills. Grenades have a cooldown and a fuse duration, rather than the reload mechanics of ammunition skills. Most grenades can be made to explode early by hitting them with a Detonator skill.

Grenades have a trajectory that is strongly influenced by terrain. Grenade skills have a small amount of random variation in travel distance when firing multiple grenades at once.

## Related skills
The following skills have the Grenade gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Grenade")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Grenade")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Grenade")
}}

## Related items
### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey", "Idol")
  AND items.rarity_id = "normal" AND items.stat_text LIKE "%grenade%"
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%grenade%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to grenades:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%grenade%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Grenades now consume 1 cooldown per grenade that is fired from the crossbow, and additional grenades are now fired as a quick barrage of grenades instead alongside each other. This change should be taken in combination with the fact that there are new ways to invest in cooldowns and a new reservation skill to recover grenade cooldowns as well.
}}
{{Version history table row|0.2.0|
* Grenade skills now have a small amount of random variation in travel distance when firing multiple grenades at once.
* The spread of Grenade Skills with more than one projectile (such as when using the Scattershot Support) has been reduced by 40%, except for Cluster Grenade.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
