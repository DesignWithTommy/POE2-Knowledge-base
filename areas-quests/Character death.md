# Character death
source: https://www.poe2wiki.net/wiki/Character_death
last_edit: 2026-12-01T13:16:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics

{{about|death for player characters|death for monsters|kill}}

Death occurs when the life of a character reaches 0, regardless of other resources. This can occur through damage, life loss, or instant kill mechanics (e.g. Drowning).

__TOC__

## Mechanics
### Softcore
In Softcore leagues, during the campaign, there is no penalty for death. However, the area will be reset, respawning most monsters and destroying any items on the ground except certain guaranteed drops from bosses, usually uncut gems. A player can choose to respawn in their last visited town or at their last activated checkpoint or waypoint (or at the beginning of their current area if no checkpoint/waypoint is activated). If playing in a party, dead characters can be revived by a nearby party member.

In most endgame areas (area level 65+) death incurs a loss of experience equal to 10% of the total experience bar required to reach the next level. If the player's current experience bar is less than 10%, the experience bar will return to 0%. It is not possible to go down a level, however. Deaths in most pinnacle boss content do not incur an experience loss.

Additionally, respawning after dying in a map or other endgame area requiring portals will consume one portal, matching the number of respawn attempts remaining. The number of portals and therefore respawn attempts available depends on the number of modifiers on the waystone or the Difficulty of the boss. Portals are only consumed on death; they are not consumed by manually exiting a map (e.g. to store items). Upon re-entering an area after death, you will return at the last activated checkpoint.

In parties, each player has an independent number of respawn attempts as they would normally have, visible as a portal icon next to a user's character name in the party UI interface. When fighting a map boss or pinnacle boss, only the map owner can respawn the full party simultaneously, if they have respawn attempts remaining. Doing so will restart the boss encounter from full life.

If a player rushes to a map boss, dies, and respawns, all monsters other than the map boss and all other encounters in the area will be removed.

{| class="wikitable"
|+ Respawn attempts
|-
! Number of
Portals !! Number of
Respawn Attempts !! # of Map
Modifiers !! Boss
Difficulty
|-
| 6 || 5 || 0 || 0
|-
| 5 || 4 || 1~2 || 1
|-
| 4 || 3 || 3~4 || 2
|-
| 3 || 2 || 5 || 3
|-
| 2 || 1 || 6 || 4
|}

Consuming all portals/respawn attempts this way will prevent re-entry into the area and are considered failed. Failed maps on the Atlas can be reattempted by using a new waystone, but will remove any existing modifiers on the map, such as from Precursor Tablets or map encounter icons.

### Hardcore
In Hardcore leagues, the character (and their inventory) will be transferred permanently into the Softcore equivalent league. Certain hardcore leagues such as events may cause the character to be sent to Void League instead as a form of permadeath.

## Revive
Killed characters can be revived by other players in a party sharing an instance during the campaign. The revive action requires a player to channel for a few seconds near the dead character, and the reviving player can be interrupted by taking damage. The exact amount of time required to revive a dead character is 2.5 seconds + 1.5 seconds per previous death of the character in that instance. This only is possible in act areas; reviving is not permitted in other areas such as maps.

To channel the revive action, left-click and hold on a killed player's body where there is an hourglass icon and the text "Revive".

## Safety nets
* Pause: If you lag (client does not respond for >100ms), the server gets paused, regardless of if you get disconnected or not.. If the lag doesn't resolve in 6 seconds, you will be disconnected from the game. The game can also be paused manually by pressing {{key press|ESC}}.
* Logout/disconnect: Logging out will also pause the game. When the player logs back in, they will appear at the previously activated checkpoint or nearest waypoint.
* Respawn at checkpoint: Players can choose to teleport to the nearest checkpoint from the ESC menu. Doing so will forfeit the current boss fight, if applicable.
* The mod #% chance to Avoid Death from Hits (from The Barrow Dweller and Corruption Endures) will cause hits that would normally kill your character to reduce your character's life to 1 instead. Note that this does not provide any protection against damage over time or instant death mechanics.
* Hinekora's Sight grants the Future-Past reservation skill. While you have Foresight from the skill, dodge rolling doesn't avoid hits, but getting hit will restore your life to full and briefly grant you immunity to death.
* Omen of Amelioration will not prevent death, but should death occur, it will reduce experience loss from 10% to 2.5% of the experience bar.

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* The party member revive UI now displays whether you're too far away to revive a dead party member.
}}
{{Version history table row|0.2.0d|
* (Hotfix 2) During party play in campaign areas, "Respawn at Checkpoint" now automatically respawns all players together into the new Instance of the area.
* (Hotfix 2) During party play in campaign areas, "Respawn at Checkpoint" is now only allowed if either the game is paused or all other players are dead.
* (Hotfix 2) The game now automatically pauses while a respawn is in progress.
* (Hotfix 2) Being dead no longer prevents party members from pausing.
}}
{{Version history table row|0.2.0|
* You can now respawn and return to a Map if you die. Upon first entering the Endgame, you get up to 6 total attempts per Map. As you add more Modifiers to a Waystone, the number of respawns goes down.
* In parties, everyone gets to respawn that number of times.
* You will be able to enter and exit your Maps as much as you like as long as you haven't died. The number of portals is representative of the number of revives you have during the Map.
* Once you start a Boss fight, the respawning system will change to require the map owner to collectively respawn the entire party. This is so that you must still kill the boss from full life.
* If you decide to rush to the Map Boss without interacting with any of the other Map content and then die, you will respawn at the Boss checkpoint and only the Map Boss will be present. All of the other monsters and content will be removed. This is to prevent cases where players would be able to farm multiple copies of the same rewards by dying on purpose.
}}
{{Version history table row|0.1.1|
* Reduced the initial player revive time to 2.5 seconds (previously 3 seconds).
* Reduced the player revive time penalty to 1.5 seconds per death (previously 2 seconds).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
