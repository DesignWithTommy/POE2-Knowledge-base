# Reload
source: https://www.poe2wiki.net/wiki/Reload
last_edit: 2025-12-20T20:35:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics

Reloading is a unique property of Ammunition skills that are exclusive to Crossbows. 

## Mechanics
Each Ammunition skill has Bolts loaded per reload and Reload time. After all bolts are fired the player automatically reloads the crossbow, adding the Reload time between shots. The player can manually reload by activating the same Ammunition skill again or by switching to a different one. The cost of an Ammunition skill is paid on reload, not on firing.

### Reload time
Each type of crossbow has its own base reload time. It can be further modified by:
* #% increased Skill Speed
* #% increased Attack Speed
* #% increased Crossbow Reload Speed

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%reload%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Passive skills
There are passive skills that grant crossbow bonuses.
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%reload%"
}}

## Version history
{{Version history table header }}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
