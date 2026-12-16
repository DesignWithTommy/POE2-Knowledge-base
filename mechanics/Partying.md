# Partying
source: https://www.poe2wiki.net/wiki/Partying
last_edit: 2026-12-08T22:33:57Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Allies, Articles with missing files, Articles with unconfirmed statements, Game mechanics

Parties allow up to six people to play together. Players can create or join public parties by pressing J to open the Social Screen window. Players can also invite someone to a party by selecting a player's name in chat, clicking on them in town, or typing /invite playername in the chat. 

You can leave or disband a party the same way, or by typing /leave_party.

Alternatively, up to two players can play "couch co-op" using the same player account and device on all platforms.

__TOC__

## Overview
The follow party bonuses are visible when using a controller:{{confirm|lacking sources}}

{| class="wikitable"
|+ Party item drop/monster life scaling
|-
! # of players
in area !! 1 !! 2 !! 3 !! 4 !! 5 !! 6
|-
| Currency Items || {{n/a}} || +11% || +22% || +32% || +42% || +51%
|-
| Other Items || {{n/a}} || +11% || +22% || +32% || +42% || +51%
|-
| Increased Item Rarity || {{n/a}} || +0% || +0% || +0% || +0% || +0%
|-
| Normal Monster Life || {{n/a}} || +50% || +100% || +150% || +200% || +250%
|-
| Magic Monster Life || {{n/a}} || +60% || +120% || +180% || +240% || +300%
|-
| Rare Monster Life || {{n/a}} || +80% || +160% || +240% || +320% || +400%
|-
| Unique Monster Life || {{n/a}} || +100% || +200% || +300% || +400% || +500%
|}

## Effect on monsters
Monsters gain more life for each additional player in the party.

However, the monster's default life value is used to determine the length of stuns and status ailments - this means monsters will not be harder to stun/freeze/etc when fighting in a party.

## Effect on item drops
Items dropped from monsters are increased based on the number of players nearby when the monster is killed. Currency has a higher additional drop rate per player in the party compared to equipment.

* ~100% more currency drops per party member.
* ~100% more ring/amulet drops per party member.
* ~28% more item drops in total per party member, with skewed distributions of item classes towards more generically useful item types.{{confirm|Cited from Jonathan during a pre-EA inteview.}}

Modifiers to item rarity from item modifiers only apply from the player who lands a killing blow. 

### Item allocation
The leader of a party can designate a specific loot allocation type, which affects how most dropped items are allocated to each player. 

* Free for All - Items can be picked up by any player.
* Short Allocation - Most item drops are allocated to a random nearby party member for a short duration. After this duration, any player can pick up the item.
* Permanent Allocation - Most item drops are allocated to a random nearby party member, and cannot be picked up by another player unless the player picks it up and drops it again.

Item allocation is removed when the player the item is allocated to leaves the area. Certain items are allocated to specific players regardless of the chosen allocation type.

Regardless of the allocation choice, Gold is always specific to each party member, and when it drops, the same amount is assigned to each player.

#### Waystones
The chance of a waystone dropping is not affected by party size. Waystones are always allocated to the creator of the map.

## Effect on experience
## Effect on flasks
All nearby players will earn charges for flasks and charms when a monster is killed.

## Effects on skills and item modifiers
Skills and item modifiers that affect allies such as auras affect other players who are within range of the aura's source. If multiple copies of the same aura are present, the highest effect or level version of that aura will be used.

Additionally, various synergistic skill interactions can be utilized by multiple players together, such as detonating another player's gas clouds with an ignite.

Slow effects have 10% less effect on all monsters for each player in the area beyond the first, up to 50% with a party of six.

## Character death
Killed characters can be revived by other players in a party sharing an instance during the campaign. The revive action requires a player to channel for a few seconds near the dead character, and the reviving player can be interrupted by taking damage. The exact amount of time required to revive a dead character is 2.5 seconds + 1.5 seconds per previous death of the character in that instance. To channel the revive action, left-click and hold on a killed player's body where there is an hourglass icon and the text "Revive". If all party members are dead, the party must respawn and restart the fight.

In the endgame, each player has an independent number of respawn attempts. In maps, players can respawn independently. When facing a map boss or pinnacle boss, however, only the map owner can respawn the full party simultaneously, using up a respawn attempt from each player.

## Benefits of partying
Parties allow players to spread out a variety of buffs and debuffs between players, allowing players to further scale their damage and survivability than would normally be possible solo. Certain playstyles such as an "aurabot" or a "cursebot" are purely support-focused playstyles which only work in a party, specializing in stacking several auras or curses for a DPS carry. Additionally, it is possible to employ strategies such as a "MF culler", a player who specializes in stacking item rarity modifiers and will almost always claim the kills of monsters through the culling strike effect despite not dealing any notable damage themselves.

## Downsides of partying
However, there are still several factors that may discourage players from engaging in party play for extended periods, and can negatively impact their gameplay experience especially in a casual setting.

* Curses and marks - Curses and marks have a limit of how many can be applied at once, and will overwrite each other based on curse priority rules. This means that if multiple players attempt to inflict a curse or mark, they may be competing against each other as certain curses or marks may provide no benefit to other players with non-synergistic builds.
* Pace - party play encourages players to move and fight together. This can be detrimental to players who prefer to explore or take their time playing, and supports who are left behind may die as a result of losing their carry.
* Lag and screen clutter - when more players are using skills simultaneously or players are playing from across the globe, they may experience "lag" in the form of input delays or temporary freezes. This can also put an increased strain on their device and affect the fluidity of the game. Additionally, it may be more difficult to identify hazards due to excessive numbers of skills and projectiles happening simultaneously on the screen. Microtransactions can also add to visual clutter and lag in certain cases.
* Item allocation - especially in public parties, players who lose out on valuable drops due to item allocation may experience some negative emotions.

## Version history
{{Version history table header}}
{{Version history table row|0.5.5|
* Party members can now gain Ritual Tribute from completing Ritual encounters. They will have their own limited selection of rewards that they can spend Tribute on to obtain, or offer up their Tribute to the King in the Mists. The rewards offered to Party members cannot be rerolled.
* In party play, all players within the area will need to hear Aoife's introduction in order for the Ritual encounter to be started.
}}
{{Version history table row|0.5.0|
* Modifiers that applies to Allies in your Presence, such as those on Sceptres and the Grip of Kulemak Unique Ring, no longer stack in a party if multiple party members have Modifiers of the same type. This change does not affect the "Allies in your Presence deal 50% increased Damage" Modifier from the Leer Cast Unique Helmet.
* Completion of fixed locations on the Atlas is now shared with party members.
}}
{{Version history table row|0.4.0|
* The Vaults of Kamasa Unique Map chests are no longer affected by party bonuses.
}}
{{Version history table row|0.3.0c|
* Improved how the Vessel of Kulemak's cold beams function in party play.
}}
{{Version history table row|0.3.0|
* Party members can no longer fruitlessly attempt to open Expedition portals.
* The party member revive UI now displays whether you're too far away to revive a dead party member.
}}
{{Version history table row|0.2.1|
* The bonus to the number of uniques that you got while playing in a party was significantly higher than we intended and has been lowered significantly. With the other changes to unique rarity, you will still be getting a significant buff to the number of Rare and Mythic uniques you are finding, but the overall number of uniques in party play will be lower due to finding less Commons and Uncommons. This should fix the significant advantage that party play had over solo play for wealth acquisition.
}}
{{Version history table row|0.2.0h|
* Breach Splinters that drop during an encounter are now automatically collected and dropped at your location when the Breach concludes. If you're in a party it will drop multiple stacks that are randomly allocated. You can see a small notification above your character whenever a Breach Splinter is collected, similar to Gold.
}}
{{Version history table row|0.2.0d|
* (Hotfix 2) During party play in campaign areas, "Respawn at Checkpoint" now automatically respawns all players together into the new Instance of the area.
* (Hotfix 2) During party play in campaign areas, "Respawn at Checkpoint" is now only allowed if either the game is paused or all other players are dead.
* (Hotfix 2) Being dead no longer prevents party members from pausing.
}}
{{Version history table row|0.2.0|
* In parties, everyone gets to respawn that number of times.
* Once you start a Boss fight, the respawning system will change to require the map owner to collectively respawn the entire party. This is so that you must still kill the boss from full life.
}}
{{Version history table row|0.1.0e|
* Magnetic Salvo can now only use your stuck Lightning Arrows as opposed to those created by your Party Members.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{sister|poewiki}}
