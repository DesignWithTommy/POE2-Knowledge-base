# Map Device
source: https://www.poe2wiki.net/wiki/Map_Device
last_edit: 2025-10-01T03:52:15Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with unconfirmed statements, Base items, Game mechanics, Hideout decorations

{{Item
|rarity_id                               = normal
|name                                    = Ziggurat Map Device
|class_id                                = HideoutDoodad
|size_x                                  = 2
|size_y                                  = 2
|tags                                    = default
|metadata_id                             = Metadata/MapDevices/ZigguratMapDevice
|stack_size                              = 1
|description                             = Creates an object in your hideout
|release_version                         = 0.1.0
}}

The Map Device is a world object that allows the player to access certain areas by interacting with it to open the Atlas.

__TOC__

## Accessing the Map Device
After completing the campaign and reaching the Epilogue, players gain access to a map device located in The Ziggurat Refuge. Players will also receive a personal Ziggurat Map Device hideout decoration which can be placed in their hideout and used instead.

## Mechanics
{{main|Atlas}}
Using the map device opens the Atlas user interface. Selecting a node opens an interface which has a 2x2 grid where you place a waystone into, as well as slots for precursor tablets if applicable. 

Clicking the "Traverse" button will activates the map, opening a number of portals that lead to the map area. You can freely enter and exit out of portals without consuming them as long as you have respawn attempts remaining.  Dying in a map will use up a respawn attempt and remove a portal. While partying, each player has an independent number of respawn attempts as they would normally have, visible as a portal icon next to a user's character name in the party UI interface. When all respawn attempts are used up, the map instance is closed and no longer becomes accessible.

{| class="wikitable"
|+ Respawn attempts
|-
! # of Map
Modifiers !! Number of
Portals !! Number of
Respawn Attempts !! Max Number of
Tablets
|-
| 0 || 6 || 5 || 1
|-
| 1 || 6 || 5 || 1
|-
| 2 || 5 || 4 || 1
|-
| 3 || 4 || 3 || 2
|-
| 4 || 3 || 2 || 2
|-
| 5 || 2 || 1 || 2
|-
| 6+ || 1 || 0 || 3
|}

Failed maps can be reattempted by placing another waystone into the receptacle, but any encounters and Powerful Map Bosses the map had will be removed{{confirm}}, and you cannot use tablets on these reattempts.

## Version history
{{Version history table header}}
{{Version history table row|0.3.1|
* You no longer need Towers to use Precursor Tablets, instead, Tablets can now be placed into the Map Device to add their bonuses directly to your Map.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Endgame}}
{{sister|poewiki}}
