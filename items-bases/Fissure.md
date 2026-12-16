# Fissure
source: https://www.poe2wiki.net/wiki/Fissure
last_edit: 2026-12-10T14:51:28Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results

{{keyword infobox|MoltenFissure}}
Fissures are effects which travel along the ground dealing damage. They are created by some skills, and other skills can interact with them.

Molten Fissures are a type of fissure that creates aftershocks in its path when hit with a slam skill. These aftershocks can overlap with different fissures; branching fissures count as the same fissure. This effect has an internal cooldown of 0.2 seconds and the aftershocks deal 70% less damage.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%fissure%" OR skill_gems.gem_description LIKE "%fissure%")
  AND items.name != "Earthshatter"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%fissure%" OR skill_gems.gem_description LIKE "%fissure%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%fissure%" OR skill_gems.gem_description LIKE "%fissure%")
}}

## Related passive skills
The following passive skills are related to fissure:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%fissure%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to fissure:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%fissure%"
}}

## Version History
{{Version history table header}}
{{Version history table row|1.0.0|
* Aftershocks of Molten Fissures (from skills such as Volcanic Fissure or Forge Hammer) can now hit the same target multiple times if multiple fissures aftershock underneath them at the same time. Branching fissures are part of the same fissure for this purpose.
* The minimum time between Molten Fissure aftershocks is now 0.5 seconds (previously 0.2 seconds), and all skills which create Molten Fissures now deal 70% less damage with Aftershocks.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
