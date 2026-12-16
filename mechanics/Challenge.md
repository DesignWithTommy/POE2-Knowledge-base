# Challenge
source: https://www.poe2wiki.net/wiki/Challenge
last_edit: 2026-12-07T15:48:55Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Challenges

Challenges are side objectives available in challenge leagues. They present in-game tasks for the players to complete and can only be completed during the current challenge league. It is also possible to complete challenges in events that are parented to the current challenge league. Challenge progression is shared between all characters.

Each league comes with 8 challenges that players can complete to unlock an exclusive cosmetic microtransaction with every challenge milestone they complete. In addition, a symbol indicating the number of challenges the player has completed in the most recent challenge league will appear next to the player's name in chat and the game website.

## Current challenges‎
{{#vardefine:challenge|
    {{#cargo_query:
        |tables = events
        |fields = CONCAT('List of ', events.name, ' challenges')
        |where = events.type = "Challenge league" 
        |limit=1
        |order by = events.release_date DESC
        |more results text=
        |no html
    }}
}}
{{Main|{{#var:challenge}}}}

## Previous challenges
{{#cargo_query:
tables = events
|fields = CONCAT(, events.name, )
|where = events.type = "Challenge league" AND events.name NOT IN ('Dawn of the Hunt league', 'Rise of the Abyssal league', 'Fate of the Vaal league')
|format=ul
|limit=
|offset=1
|order by = events.release_date DESC
|more results text=
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.5|
* The number of challenges you have completed is now displayed next to your name when sending a chat message.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
