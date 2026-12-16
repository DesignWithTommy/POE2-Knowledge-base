# Greater Regal Orb
source: https://www.poe2wiki.net/wiki/Greater_Regal_Orb
last_edit: 2025-09-12T04:09:29Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Currency items

{{Item
|rarity_id                               = normal
|name                                    = Greater Regal Orb
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 72
|tags                                    = currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyUpgradeMagicToRare2
|stack_size                              = 20
|description                             = Upgrades a Magic item to a Rare item, adding 1 modifier
|help_text                               = Right click this item then left click a magic item to apply it. Current modifiers are retained and a new one is added.
|stack_size_currency_tab                 = 5000
|crafting_mod_level_min                  = 35
|inventory_icon                          = Regal Orb
|release_version                         = 0.3.0
}}

Greater Regal Orb is a currency item that can be used to upgrade a {{c|magic|magic}} item to {{c|rare|rare}}, adding a modifier with minimum modifier level of 35 in the process.

## Mechanics
Minimum Modifier Level: Added random modifiers are at least this level or higher, except if a specific modifier type would be excluded entirely from being able to roll.
* In other words, at least one tier of each mod will always be eligible to roll, respecting item level. For example, if all tiers of a type of a modifier would be excluded, and the highest modifier tier is below Level 35 (e.g. Light Radius), the highest tier of Light Radius (requiring Level 30) would still be able to roll.

{{Item acquisition}}

## Related omens
These omens can be used alongside a Greater Regal Orb:
{{Drop enabled base item table
|where = items.class_id = "omen" AND items.description LIKE "%Regal Orb%"
|large=1
|description=1
}}

## See also
* Regal Orb
* Perfect Regal Orb

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
