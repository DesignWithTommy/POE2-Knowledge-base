# Regal Orb
source: https://www.poe2wiki.net/wiki/Regal_Orb
last_edit: 2025-09-12T04:09:19Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Currency items, Pages with script errors

{{Item
|rarity_id                               = normal
|name                                    = Regal Orb
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 5
|tags                                    = currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyUpgradeMagicToRare
|stack_size                              = 20
|description                             = Upgrades a Magic item to a Rare item, adding 1 modifier
|help_text                               = Right click this item then left click a magic item to apply it. Current modifiers are retained and a new one is added.
|stack_size_currency_tab                 = 5000
|release_version                         = 0.1.0
|recipe1_part1_item_name                 = Regal Shard
|recipe1_part1_amount                    = 10
}}

Regal Orb is a currency item that can be used to upgrade a {{c|magic|magic}} item to {{c|rare|rare}}, adding a modifier in the process.

{{Item acquisition}}

## Related omens
These omens can be used alongside a Regal Orb:
{{Drop enabled base item table
|where = items.class_id = "omen" AND items.description LIKE "%Regal Orb%"
|large=1
|description=1
}}

## See also
* Greater Regal Orb
* Perfect Regal Orb

## Version history
{{Version history table header}}
{{Version history table row|0.1.0c|
* Increased the drop rate of Regal Orbs. (Around 40%)
* Lowered the drop rate of Chaos Orb and distributed it amongst the other more valued Currency Items (Like Regal Orbs, Exalted Orb).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{Navbox Items}}
{{Sister|poewiki}}
