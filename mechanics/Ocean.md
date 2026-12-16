# Ocean
source: https://www.poe2wiki.net/wiki/Ocean
last_edit: 2026-07-12T06:48:29Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Biomes, Stubs

{{stub}}
Ocean is a biome in the Atlas. It is associated specifically with the Expedition mechanic and applies to all Expedition Logbook areas.

## List of maps
List of maps that can spawn on Ocean biome.
{{#cargo_query:
|tables = areas
|where = areas.biomes HOLDS "Ocean"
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
  AND (passive_skill_stats.id LIKE "%ocean%")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Endgame}}
