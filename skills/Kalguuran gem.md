# Kalguuran gem
source: https://www.poe2wiki.net/wiki/Kalguuran_gem
last_edit: 2026-09-20T06:14:23Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Expedition, Gems, Kalguuran gems, Skills

Kalguuran gems are a sub-group of skill, persistent buff, and support gems that are exclusively acquired from specific runeshape combinations from Verisium Remnants, including within Expedition encounters.

## Mechanics
Kalguuran gems are white and are not associated with any attribute. Accordingly, Kalguuran skills do not have any attribute requirements, and Kalguuran supports do not add attribute requirements to supported skills or count towards the total support limits per attribute.

All Kalguuran gems interact with Runic Ward in some way, such as by spending it as the skill's cost or having stats that scale with or consume Runic Ward to grant other effects.

Kalguuran skill gems cannot be levelled up using uncut gems; instead, their levels can be upgraded using a Thaumaturgic Flux. 

Otherwise, they are functionally identical with regular gems in terms of quality or corruption.

## List of Kalguuran skill gems
### Skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent") AND items.tags HOLDS "Runeforged"

}}
### Persistent buffs
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent") AND items.tags HOLDS "Runeforged"
}}

## List of Kalguuran support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem") AND items.tags HOLDS "Runeforged"
AND skill_gems.gem_tags HOLDS NOT "lineage"
}}

{{Navbox Skills}}
{{Navbox Runes of Aldur}}
{{Navbox Expedition}}
