# Hobble
source: https://www.poe2wiki.net/wiki/Hobble
last_edit: 2025-10-10T13:39:22Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs

{{Keyword infobox|Hobble}}
Hobble is a debuff that reduces Evasion by a specified amount. When the target's Evasion is reduced to 0 by this effect, they will be Fully Hobbled. There are currently no methods for players to inflict Hobble.

## Mechanics
Hobble lasts for 12 seconds, after which the debuff is removed. If the target's evasion value reaches 0 from this, the debuff is replaced with "Fully Hobbled" which lasts 12 seconds. Reapplying Hobble on a target will refresh the duration of the debuff, but any further Hobble will not be applied while the target is Fully Hobbled.

Hobble amount is tripled against {{c|normal|Normal}} monsters and doubled against {{c|magic|Magic}} monsters.

## Related gems
{{Drop enabled base item table
|where= items.class_id LIKE "%Gem%"
  AND items.stat_text LIKE "%hobble%"
|large=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Armour Break
