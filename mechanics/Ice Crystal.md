# Ice Crystal
source: https://www.poe2wiki.net/wiki/Ice_Crystal
last_edit: 2025-12-15T20:03:22Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics

{{keyword infobox|IceCrystals}}
Ice Crystals are objects created by some skills which explode when destroyed, dealing cold damage in an area around them.

## Mechanics
Ice crystals are stationary objects that block movement of smaller enemies, but larger enemies can walk through them and destroy them. Ice crystals can be damaged and destroyed by the user and their allies or enemies. Skills which consume freeze will instantly destroy ice crystals.

When an ice crystal is destroyed, it explodes and deals cold area of effect damage around it. The explosion deals 80% less damage if it was destroyed less than 0.5 seconds since the ice crystal was created.

## Related skills
The following skills are related to ice crystals:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%ice crystal%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%ice crystal%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%ice crystal%")
}}

## Related passive skills
The following passive skills are related to ice crystals:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%crystal%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Ice Crystals will now instantly shatter from hits that could Consume Freeze. As this is now default behaviour, Glacial Cascade and Fragmentation Rounds no longer specifically call out this behaviour.
* Updated the Ice Crystal Keyword to clarify that it blocks movement of smaller monsters, while larger monsters will destroy any crystals in their path.
* Ice Crystal now deals 80% less damage in the first 0.5 seconds of its duration.
}}
{{Version history table row|0.2.0|
* Ice Crystals created by Glacial Bolt and Frost Wall now have lowered life scaling past gem level 20. Their scaling up until this point is unchanged.
}}
{{Version history table row|0.1.1c|
* Hitting inanimate objects, such as Ice Crystals, Tempest Bell or Vine Arrow plants, can no longer cause your trigger skills to generate energy.
}}
{{Version history table row|0.1.1|
* Fixed a bug where Siege Cascade was targeting Vine Arrow plants and Frostwall Ice Crystals.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
