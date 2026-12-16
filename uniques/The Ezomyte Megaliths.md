# The Ezomyte Megaliths
source: https://www.poe2wiki.net/wiki/The_Ezomyte_Megaliths
last_edit: 2026-09-22T21:08:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Areas, Articles with missing files, Map areas, Unique Map areas

{{Query area infoboxes
|where=areas.id="MapUniqueMegalith"
|cats=yes
}}
The Ezomyte Megaliths is a unique map. It appears within the forest and grass biomes.

## Layout
The map has a large diamond-shaped layout with a central boss arena. The player must activate six Runed Monoliths around the perimeter to activate the boss gauntlet.

It is similar to the Stones of Serle interlude area.

## Mechanics
After the Runed Monoliths are activated, 8 waves of random map bosses will spawn, followed by a final double boss wave.

After each boss is defeated, an "Empowered Rune" chest will unlock near the arena, each of which has a near-guaranteed chance to drop a rune.

The Empowered Runes can drop exclusive runes, and defeating the final map boss of the gauntlet will always drop an additional exclusive rune.

{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.metadata_id LIKE "%RuneSpecial%"
  AND items.is_drop_restricted = True
|large=1
|augment_stats=1
|augment_limit=1
}}

## Videos
{{#ev:youtube|v9NmCbNOYoA|500}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Renamed from "The Phaaryl Megalith" to "The Ezomyte Megaliths". {{Undocumented}}
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Endgame}}
