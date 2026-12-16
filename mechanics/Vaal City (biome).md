# Vaal City (biome)
source: https://www.poe2wiki.net/wiki/Vaal_City_%28biome%29
last_edit: 2026-06-18T18:06:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Biomes, Stubs

{{stub}}
{{about|the biome|the map|Vaal City}}
Vaal City is a biome in the Atlas. It is found surrounding The Stone Citadel.

Most of the area near Vaal Ruins are Vaal City maps which grant Atlas passive skill points for the Atziri's Temple tree. Some of these maps can only be accessed after defeating Xipocado, Royal Architect or Atziri, the Red Queen.

## List of maps
List of maps that can spawn on Vaal City biome.
{{#cargo_query:
|tables = areas
|where = areas.biomes HOLDS "Vaal City"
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
  AND (passive_skill_stats.id LIKE "%vaal%" AND passive_skill_stats.id LIKE "%city%")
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
