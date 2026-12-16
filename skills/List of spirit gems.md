# List of spirit gems
source: https://www.poe2wiki.net/wiki/List_of_spirit_gems
last_edit: 2025-08-23T13:09:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Item lists, Spirit gems

This is a list of persistent buff skill gems that can be engraved from an Uncut Spirit Gem.

## Spirit gems
There are {{Item count|tables = skill_gems|join = items._pageName=skill_gems._pageName|where = items.drop_enabled=true AND items.class_id="Active Skill Gem" AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent") AND skill_gems.gem_tier > 0}} spirit gems.

{{Drop enabled gem table
|where = items.class_id="Active Skill Gem" AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
|orderBy = skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* List of skill gems
* List of support gems
* List of lineage support gems

{{Navbox Skills}}
