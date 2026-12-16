# Ignited ground
source: https://www.poe2wiki.net/wiki/Ignited_ground
last_edit: 2025-12-16T14:51:01Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Ground effects, Item tables without results

{{Keyword infobox|IgnitedGround}}
Ignited ground is a ground effect that inflicts the ignite ailment on enemies while they are on it. It is also referred to as "burning ground".

## Mechanics
Ignited ground ignites enemies while they are within its area. By default, ignited ground lasts for 4 seconds and has a radius of 2 metres unless otherwise specified.

Damage from ignited ground scales the same way as regular ignite as if it were inflicted by a hit.

Because the damage ignites deal is not modified by player damage, and instead only modified by ignite magnitude and enemy resistances, ignited ground mostly depends upon the source which created the ignited ground to determine the ignite's damage output.

## Related skills
The following skills have effects related to ignited ground:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%ignited ground%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%ignited ground%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%ignited ground%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Ignited Ground%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to ignited ground:
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%ignited ground%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Igniting aura effects, including Ignited Ground, no longer apply infinite ignites. Instead they apply regular ignites with standard duration, and will reapply them after they expire the next time the aura applies flammability to that target (the same as if Ignite had been removed from the target).
}}
{{Version history table row|0.3.0|
* Effects which don't Hit but Ignite targets as though they did (such as from Incinerate or Ignited Ground) also inflict Flammability, but are not able to ignite targets until the target has 50% Flammability.
}}
{{Version history table row|0.1.1|
* Burning Ground can no longer spawn underneath interactables, such as levers.
}}
{{Version history table row|0.1.0e|
* The Waystone Modifier that adds Burning Ground to your Maps no longer increases in coverage or area with higher Tier Waystones.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki=Burning ground}}
