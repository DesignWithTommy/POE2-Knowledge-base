# Soul Eater
source: https://www.poe2wiki.net/wiki/Soul_Eater
last_edit: 2026-06-26T19:49:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Buffs

{{Keyword infobox|SoulEater}}
Soul Eater is a buff that causes affected characters and monsters to Eat a Soul when an enemy dies in their presence, gaining an Eaten Soul. Souls are capped at 50 stacks. Each Eaten Soul grants 1% increased skill speed. Monsters also gain 1% less damage taken per soul. A soul is lost every 0.5 seconds if a soul has not been gained within the past 4 seconds.

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%soul eater%" OR items.stat_text LIKE "%eat%soul%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Soul Eater%" OR items.stat_text LIKE "%Eat%a%Soul%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.4|
* (Hotfix 3) Fixed a bug where some instances of Soul Eater were providing 5% increased skill speed per stack. Now correctly always gives 1% skill speed per stack.
}}
{{Version history table row|0.3.0|
* Fixed a bug where monsters with Soul Eater were getting more Skill Speed and Damage Reduction than was specified on the Keyword.
}}
{{Version history table row|0.2.0|
* Soul Eater on Monsters now grants 1% Skill Speed and 1% less Damage taken per stack (previously 5% and 2%). Now stacks to a maximum of 50 (previously 45).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
