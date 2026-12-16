# Divine Orb
source: https://www.poe2wiki.net/wiki/Divine_Orb
last_edit: 2026-12-14T05:10:36Z
categories: Base items, Currency items

{{Item
|rarity_id                               = normal
|name                                    = Divine Orb
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 35
|tags                                    = currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyModValues
|stack_size                              = 10
|description                             = Randomises the numeric values of modifiers on an item
|help_text                               = Right click this item then left click an item to apply it.
|stack_size_currency_tab                 = 5000
|release_version                         = 0.1.0
}}

Divine Orb is a currency item that randomises the numeric values of modifiers on an item.

## Mechanics
Divine Orbs reroll the values within the range of all implicit and explicit modifiers on an item. It cannot be used on a Corrupted item. It has no effect on fractured modifiers.

## Related omens
These omens can be used alongside a Divine Orb:
{{Drop enabled base item table
|where = items.class_id = "omen" AND items.description LIKE "%Divine Orb%"
|large=1
|description=1
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
*Divine Orbs are now more common.
}}
{{Version history table row|0.2.0e|
*Fixed a bug where Divine Orbs were affecting Fractured Modifiers.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* poewiki:Blessed Orb

{{Navbox Items}}
{{Sister|poewiki}}
