# The Viridian Wildwood (unique map)
source: https://www.poe2wiki.net/wiki/The_Viridian_Wildwood_%28unique_map%29
last_edit: 2026-09-04T09:46:48Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Areas, Articles with missing files, Historical game content, Map areas, Unique Map areas

{{Historical content}}
{{Query area infoboxes
|where=areas.id="MapUniqueWildwood"
|cats=yes
}}
{{about|the unique map|the encounter type|Viridian Wildwood}}
The Viridian Wildwood is a unique map. It appears within the forest and swamp biomes.

## Layout
The map is an extremely large forest densely packed with trees. The entire map is shrouded in darkness by swarms of locusts that is cleansed as you walk through it, consuming a hidden meter of Sacred Wisp illumination based on distance travelled into the darkness. Interacting with white clusters of wisps in the area will illuminate a larger area and recharge your illumination. The area is inhabited by various Nameless and Treant monsters, many of which are also found in Ritual encounters.

## Mechanics
The map is completed when the player runs out of Sacred Wisp illumination. Doing so will cause a whitish-blue pulse around the character, and the darkness can no longer be explored further. Stepping into the darkness after this point will inflict a debuff that slows the player and stacks to 10 before kicking the player out into a small empty room similar to the start of The Grim Tangle. At this point the player can no longer return to the main area.

The area contains "Omen Altar" chests that drop either a random Ritual omen, or one of four exclusive Wildwood omens.

{{Drop enabled base item table
|where = items.class_id = "Omen" AND (items.description NOT LIKE "%your next%")
AND items.drop_text LIKE "%Wildwood%"
|large=1
|drop_level=1
|description=1
}}

## Videos
{{#ev:youtube|lUNYD0sMEx8|500}}

## Trivia
The Viridian Wildwood map and its mechanics are directly inspired by its Path of Exile counterpart, but lacks many of the special encounters found within it including empowering wisps (not to be confused with POE2's Azmerian wisps).

## Version history
{{Version history table header}}
{{Version history table row|0.5.5|
* The Viridian Wildwood Unique Map has been disabled, existing Viridian Wildwood Maps on your Atlas will be rerolled into another Unique Map where possible.
}}
{{Version history table row|0.3.0|
* Monsters in the Viridian Wildwood Unique Map now have a lower aggro range while in the Darkness.
}}
{{Version history table row|0.2.1|
* The Viridian Wildwood unique map now contains more enemies and more rewarding encounters.
* Added visual indicators to Omen Altars inside the Viridian Wildwood Unique Map, these visuals can also be seen behind the darkness.
* Adjusted the frequency of Omen Altars inside the Viridian Wildwood to reduce variance and increase the average per map.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Endgame}}
{{sister|poewiki}}
