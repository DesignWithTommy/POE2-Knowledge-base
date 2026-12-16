# Invocation
source: https://www.poe2wiki.net/wiki/Invocation
last_edit: 2025-12-16T21:53:09Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags, Item tables without results

{{keyword infobox|Invocation}}
{{keyword infobox|Invoke}}
Invocation is a gem tag.

Invocation meta skills work differently from other trigger meta skills. Instead of triggering the socketed skills whenever it reaches full energy, it is stored until the Invocation skill is used, triggering the socketed skills a number of times based on the total amount of energy stored.

There is a 0.2 second cooldown period between each skill trigger from an Invocation. Ritual Cadence causes Invocations to trigger a skill once every 2 seconds instead.

## Gems
A list of gems with the Invocation gem tag:

### Skill gems
{{Skill table
|where=skill_gems.gem_tags HOLDS "Invocation"
   AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Spirit gems
{{Skill table
|where=skill_gems.gem_tags HOLDS "Invocation"
   AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Support gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Invocation"
   AND items.class_id LIKE "Support Skill Gem"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%invocation%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to invocations:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%invocation%"
}}

### Keystones
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%invocation%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Invocation skills now have 0.2 second cooldowns.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
