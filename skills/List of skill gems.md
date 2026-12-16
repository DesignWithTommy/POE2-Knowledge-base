# List of skill gems
source: https://www.poe2wiki.net/wiki/List_of_skill_gems
last_edit: 2025-08-23T13:09:12Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Item lists, Skill gems

This is a list of skill gems that can be engraved from an page=Uncut Skill Gem.

## Skill gems
There are {{Item count|tables = skill_gems|join = items._pageName = skill_gems._pageName|where = items.drop_enabled = true AND items.class_id LIKE "Active Skill Gem" AND (skill_gems.gem_tags HOLDS NOT "Buff" AND skill_gems.gem_tags HOLDS NOT "Persistent") AND skill_gems.gem_tier > 0}} skill gems.

{{Drop enabled gem table
|where = items.class_id="Active Skill Gem" AND (skill_gems.gem_tags HOLDS NOT "Buff" AND skill_gems.gem_tags HOLDS NOT "Persistent") AND skill_gems.gem_tier > 0
|orderBy = skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Added over 25 new Skills, primarily Spear Skills.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* List of support gems
* List of lineage support gems
* List of spirit gems

{{Navbox Skills}}
{{sister|poewiki}}
