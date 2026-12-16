# Repeatable
source: https://www.poe2wiki.net/wiki/Repeatable
last_edit: 2026-06-01T11:25:35Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles that appear to use guesswork, Gem tags, Item tables without results

{{Keyword infobox|Repeat}}
Repeatable is a gem tag.

## Gems
A list of gems with the Repeatable gem tag:

### Skill gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Repeatable"
   AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Spirit gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Repeatable"
   AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (items.class_id LIKE "Active Skill Gem" OR items.class_id LIKE "Meta Skill Gem")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Support gems
{{Drop enabled gem table
|where=skill_gems.gem_tags HOLDS "Repeatable"
   AND items.class_id LIKE "Support Skill Gem"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%repeatable%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Renamed to Repeatable. {{Guesswork|reason=I cant find it mentioned in any patchnotes}}
}}
{{Version history table row|0.3.0|
* Introduced to the game as Barrageable.
}}
{{Version history table end}}

{{Navbox Skills}}
