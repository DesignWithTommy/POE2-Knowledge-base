# Faridun City
source: https://www.poe2wiki.net/wiki/Faridun_City
last_edit: 2026-06-05T04:17:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Biomes, Stubs

{{stub}}
Faridun City is a biome in the Atlas. It is found surrounding The Copper Citadel.

## List of maps
List of maps that can spawn on Faridun City biome.
{{#cargo_query:
|tables = areas
|where = areas.biomes HOLDS "Faridun City"
|fields = IF(areas.main_page IS NULL, CONCAT(, areas.name, ), CONCAT(, areas.main_page, '{{!}}', areas.name, )) = Map,
  areas.biomes = Biomes,
  areas.adjacent_biomes = Adjacent biomes,
  IF(areas.main_page IS NULL, CONCAT(, areas._PageName, ), ) = Area page
|format = table
|limit = 100
}}

## Related atlas passive skills
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND (passive_skill_stats.id LIKE "%faridun%")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.1|
* Maps now display their Biome when hovered in the Atlas UI.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Endgame}}
