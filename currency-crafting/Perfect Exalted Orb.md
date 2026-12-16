# Perfect Exalted Orb
source: https://www.poe2wiki.net/wiki/Perfect_Exalted_Orb
last_edit: 2025-12-25T07:56:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Currency items

{{Item
|rarity_id                               = normal
|name                                    = Perfect Exalted Orb
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 79
|tags                                    = currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyAddModToRare3
|stack_size                              = 20
|description                             = Augments a Rare item with a new random modifier
|help_text                               = Right click this item then left click a rare item to apply it. Rare items can have up to six random modifiers.
|stack_size_currency_tab                 = 5000
|crafting_mod_level_min                  = 50
|inventory_icon                          = Exalted Orb
|release_version                         = 0.3.0
}}

Perfect Exalted Orb is a currency item that can be used to add another modifier with minimum modifier level of 50 to a rare item.

## Mechanics
Minimum Modifier Level: Added random modifiers are at least this level or higher, except if a specific modifier type would be excluded entirely from being able to roll.
* In other words, at least one tier of each mod will always be eligible to roll, respecting item level. For example, if all tiers of a type of a modifier would be excluded, and the highest modifier tier is below Level 50 (e.g. Light Radius), the highest tier of Light Radius (requiring Level 30) would still be able to roll.

When combined with Omen of Greater Exaltation, both added modifiers are affected by this effect.

## Related omens
These omens can be used alongside a Perfect Exalted Orb:
{{Drop enabled base item table
|where = items.class_id = "omen" AND items.description LIKE "%Exalted Orb%"
|large=1
|description=1
}}

* Omen of Homogenising Exaltation (legacy)

{{Item acquisition}}

## See also
* Exalted Orb
* Greater Exalted Orb

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
