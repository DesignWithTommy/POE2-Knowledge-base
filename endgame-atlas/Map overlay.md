# Map overlay
source: https://www.poe2wiki.net/wiki/Map_overlay
last_edit: 2026-12-08T19:32:32Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Interface

The Map overlay is an element of the interface which overlays the game with a map of the current area. The map will gradually be revealed as the area is explored, with any unexplored areas being marked with a blue line.

The Map overlay has markers for:
*Area exits
*Waypoints
*NPCs
*Stash
*Forgemaster's Bench
* The Well
*Checkpoints
*Many Points of interest

Most of these locations only appear on the map once found. The Light radius stat can affect how close you have to go to a location for it to appear on the map.

In endgame maps, Rare and boss monsters are shown on the overlay once the area has less than 200 monsters remaining.

Pressing the map key will toggle the map on or off, which also toggles the Corner map, a smaller version of the overlay in the top right corner.

The options menu has the following options in the Interface tab:
{| class="wikitable"
|+ Map
|-
! Header text !! Header text !! Header text
|-
| Show Corner Map || {{tick}} || Show the Corner map in the top right corner when the map overlay is toggled off.
|-
| Auto-Center Map|| {{tick}} || 
|-
| Landscape Transparency || Slider|| Adjusts the visibility of shaded terrain.
|-
| Map Transparency || Slider|| Adjusts the visibility of the walkable border of the area.
|-
| Map Zoom || Slider || 
|-
| Show Ally Names || {{tick}}  || This toggles names of Party members being visible on the Map overlay. It doesn't show names of other allies such as minions.
|-
| Show Point of Interest Names || {{tick}} || This toggles names above marked locations on both the Map overlay and Corner map. It also affects the names of NPCs and Waypoints.
|-
| Hide Map Overlay Mods || {{tick}} || This toggles whether modifiers for the current map are listed in the top right corner. They are only visible when the Map overlay is toggled on.
|}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Added an objective icon for activating all checkpoints. When a player activates all checkpoints and completes the map, all map content minimap icons will be revealed.
}}
{{Version history table row|0.2.0e|
* During endgame a common issue is missing a Rare Monster in the corner of the map that you didn't happen to explore. In order to mitigate this issue, we have changed rares to show up on the minimap at all times.
}}
{{Version history table row|0.1.1c|
* Added Minimap Icons for Strongboxes.
* Minimap Icons for League mechanics now remain visible regardless of how far away you travel from them, making it easier to return to them later.
}}
{{Version history table row|0.1.0c|
* Rare Monsters in Map areas are now revealed on the minimap when there are 200 Monsters remaining (previously 50).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
