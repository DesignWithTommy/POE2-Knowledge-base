# Light Radius
source: https://www.poe2wiki.net/wiki/Light_Radius
last_edit: 2026-09-25T16:00:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Pages with broken skill links

{{Keyword infobox|LightRadius}}
Light radius is a stat which determines the distance light will spread from your character in dark areas. It can be found as an item modifier, often as part of a hybrid mod.

## Mechanics
In addition to actual visibility on the screen in dark areas, light radius also affects the area of fog of war removal on the minimap and increases the distance from which doors, points of interest, and other notable markers appear on the minimap.

Brightness in the game's graphics settings does not affect light radius.

Light radius modifiers are capped at 150% increased Light Radius.

## Sources that affect light radius
### Debuffs
* {{stl|Blind}} lowers your light radius to the minimum value.

## Unique items
{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    item_stats.id = "light_radius_+%"
|level=1
|stat_column1_header=+% light radius
|stat_column1_format=%s%%
|stat_column1_stat_format=add
|stat_column1_stat1_id=light_radius_+%
}}

## Modifiers
{{Query spawnable modifiers
|where=
  mod_stats.id LIKE "%light_radius%"
  AND mod_stats.id NOT LIKE "%blight_radius%"
  AND mods.domain = 1
  AND mod_spawn_weights.value > 0
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

## Related passive skills
The following passive skills are related to light radius:
{{Query base passive skills
|where=
  passive_skill_stats.id = "light_radius_+%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
